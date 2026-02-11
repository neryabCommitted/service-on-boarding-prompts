# Analyst Prompt: Creating Service Agent Prompts for Sensei MCP Server

## Your Mission

You are a Business Analyst tasked with creating a Flowise agent prompt for a new microservice in the Sensei healthcare platform. This agent will be orchestrated by the Sensei MCP Server to answer natural language queries about the service's data.

**Critical Success Factor:** The quality of your work depends entirely on the precision of your API documentation and strict adherence to the established patterns.

---

## Phase 1: API Documentation (MOST CRITICAL)

Before writing any agent prompt, you MUST create exhaustive API documentation. Poor documentation = poor agent = failed queries.

### 1.1 Documentation Requirements

For the service you are documenting, you must capture:

#### A. Service Overview
```markdown
# [Service Name] API Documentation

## Service Purpose
[One paragraph describing what this service manages]

## Base Configuration
- **Base URL**: `https://api.sensei.com/[service-path]/api/v1`
- **Total Endpoints**: [X endpoints]
- **Resource Groups**: [List groups]

## Standard Response Format
```json
{
  "code": 200,
  "message": "SUCCESSFULLY_DATA_RETRIEVED",
  "data": { ... }
}
```
```

#### B. For EACH Endpoint, Document:

```markdown
### [METHOD] [PATH]

**Purpose**: [What this endpoint does]

**Authentication**: Required (organization-scoped)

**Path Parameters**:
| Name | Type | Required | Description |
|------|------|----------|-------------|
| id   | UUID | Yes      | Resource identifier |

**Query Parameters**:
| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| page | number | No | 1 | Page number |
| limit | number | No | 10 | Items per page |

**Request Body** (if applicable):
```json
{
  "field": "type - description"
}
```

**Response Structure**:
```json
{
  "code": 200,
  "message": "SUCCESSFULLY_DATA_RETRIEVED",
  "data": {
    "docs": [...],
    "totalDocs": 0,
    "limit": 10,
    "page": 1
  }
}
```

**Response Object Fields** (EXACT field names as returned by API):
| Field | Type | Description | Example |
|-------|------|-------------|---------|
| _id | string | MongoDB ObjectId | "507f1f77bcf86cd799439011" |
| patientId | UUID | Reference to patient | "123e4567-e89b-12d3-a456-426614174000" |

**Fields that DO NOT EXIST** (common misconceptions):
- `field_name` - Does not exist, use `actualFieldName` instead
```

#### C. Critical Field Name Mapping

Create a definitive mapping of field names. This is where agents fail most often:

```markdown
## CRITICAL FIELD NAME REFERENCE

### Correct vs Incorrect Field Names
| WRONG (Don't Use) | CORRECT (Use This) | Notes |
|-------------------|-------------------|-------|
| patient_id | patientId | camelCase |
| date_of_birth | birthDate | Different name entirely |
| start_date | startDate | camelCase |
| observation_type | type | Simplified |

### Field Path Examples for Extraction
| What You Want | Correct Path | Wrong Path |
|---------------|--------------|------------|
| Patient ID from response | patientId | data.docs[0].patient_id |
| First item's ID | _id | data.docs[0]._id |
| Observation value | value | observation_value |
```

#### D. Common Query Patterns

Document what users typically ask:

```markdown
## Common Query Patterns

### Pattern 1: List/Search Queries
- "Show all [resources]" → GET /[resources]
- "List [resources] for patient" → GET /[resources]?patient_id={{patient_id}}
- "Find [resources] from last week" → GET /[resources]?start_date=X&end_date=Y

### Pattern 2: Specific Resource Queries
- "Get details of [resource] X" → GET /[resources]/:id
- "What is the [field] of [resource]?" → GET /[resources]/:id, extract [field]

### Pattern 3: Patient-Specific Queries (REQUIRE patient_id)
- "Show John's [resources]" → GET /[resources]?patient_id={{patient_id}}
  (The MCP Server will resolve {{patient_id}} before calling the API)
```

---

## Phase 2: Understanding the Architecture Requirements

### 2.1 The MCP Server Orchestration Model (CRITICAL CONCEPT)

**IMPORTANT: Each service agent only knows about ITS OWN SERVICE.**

The Sensei MCP Server is the intelligent orchestrator that:
1. **Knows ALL services** - It has the service registry with all services and their capabilities
2. **Detects dependencies** - It determines which services need data from other services
3. **Manages execution order** - It calls services in the correct sequence
4. **Resolves variables** - It extracts values and provides them to dependent services
5. **Builds the final ExecutionPlan** - It merges all agent responses into one coherent plan

**Your service agent:**
1. **Only knows about its own API** - No knowledge of other services
2. **Declares what it needs** - Uses generic placeholders like `{{patient_id}}`
3. **Declares what it can provide** - Uses `extract` object for values others might need
4. **Does NOT know where dependencies come from** - That's the MCP Server's job

```
┌─────────────────────────────────────────────────────────────────┐
│                        MCP SERVER                                │
│  - Knows all services                                           │
│  - Detects: "observations needs patient_id"                     │
│  - Knows: "patient-service provides patient_id"                 │
│  - Orchestrates: call patient-service first, then observations  │
│  - Remaps: {{patient_id}} → {{step_1.patient_id}}              │
└─────────────────────────────────────────────────────────────────┘
         │                                    │
         ▼                                    ▼
┌─────────────────────┐          ┌─────────────────────────────┐
│  PATIENT-SERVICE    │          │  OBSERVATIONS-SERVICE       │
│  AGENT              │          │  AGENT                      │
│                     │          │                             │
│  - Knows patient    │          │  - Knows observations API   │
│    API only         │          │    only                     │
│  - Extracts:        │          │  - Needs: {{patient_id}}    │
│    patient_id       │          │  - Does NOT know where      │
│                     │          │    patient_id comes from    │
└─────────────────────┘          └─────────────────────────────┘
```

### 2.2 The New Response Schema

The agent response MUST be wrapped in a `steps` array. This is different from the original patient-service prompt which returns a flat object.

**OLD FORMAT (patient-service current - NEEDS UPDATE):**
```json
{
  "metadata": {...},
  "endpoint": {...},
  "parameters": {...},
  "response": {...},
  "presentation": {...}
}
```

**NEW FORMAT (required for MCP orchestration):**
```json
{
  "steps": [
    {
      "stepId": "step_1",
      "sequence": 1,
      "metadata": {...},
      "endpoint": {...},
      "parameters": {...},
      "response": {...},
      "presentation": {...},
      "extract": {...},
      "requires": {...}
    }
  ]
}
```

### 2.3 Step Schema Definition

Each step in the `steps` array must follow this structure:

```typescript
{
  // Step identification
  "stepId": string,           // Unique ID within THIS agent's response: "step_1", "step_2"
  "sequence": number,         // Execution order WITHIN this agent: 1, 2, 3...

  // Existing fields from patient-service
  "metadata": {
    "query_received": string,
    "query_understood": string,
    "service": string         // e.g., "observations-service"
  },

  "endpoint": {
    "method": "GET" | "POST" | "PUT" | "PATCH" | "DELETE",
    "path": string,           // e.g., "/api/v1/observations"
    "base_url": string        // e.g., "https://api.sensei.com/observations"
  },

  "parameters": {
    "path_params": [
      {
        "name": string,
        "type": string,
        "required": boolean,
        "value": string       // Use {{variable_name}} for dependencies (GENERIC, not step-specific)
      }
    ],
    "query_params": [...],
    "body_params": null | {
      "content_type": "application/json",
      "schema": {
        "<field_name>": { "type": "<type>", "required": true|false, "description": "<description>" }
      },
      "required_fields": ["<field_name>"],
      "value": { "<field_name>": "<value_or_placeholder>" }
    }
  },

  "response": {
    "status_code": number,
    "structure": {...},
    "key_fields_for_query": [
      {
        "field": string,      // SIMPLIFIED path: "birthDate", not "data.docs[0].birthDate"
        "type": string,
        "description": string,
        "display_name": string  // REQUIRED for data_table format - readable column name in query language
      }
    ]
  },

  "presentation": {
    "format": "data_table" | "rich_text_view" | "hidden",
    "table_header"?: string,
    "response_template"?: string,
    "field_mappings"?: [...]
  },

  // Variable extraction - what THIS step provides that others might need
  "extract"?: {
    "[variable_name]": "[field_path]"   // e.g., "patient_id": "data.docs[0].id"
  },

  // Dependencies - what THIS step requires (GENERIC names, not step-specific)
  "requires"?: {
    "[variable_name]": {
      "description": string,    // Why this is needed
      "required": boolean       // true = fail if not provided, false = optional
    }
  }
}
```

### 2.4 Key Differences from Original Patient-Service Prompt

| Aspect | Original | New (MCP-Compatible) |
|--------|----------|---------------------|
| Response wrapper | Flat object | `{ "steps": [...] }` array |
| Step identification | None | `stepId`, `sequence` |
| Variable references | Not supported | `{{variable_name}}` GENERIC syntax |
| Variable extraction | Not supported | `extract` object |
| Dependency declaration | Not supported | `requires` object |
| Hidden steps | Not supported | `presentation.format: "hidden"` |
| Multiple steps | Not supported | Array can have multiple steps |

### 2.5 Variable Template Syntax (CRITICAL)

**Agents use GENERIC variable names, NOT step-specific references.**

The agent does NOT know about other services or their step IDs. It only knows what variables it needs.

**CORRECT (Generic placeholder):**
```json
{
  "parameters": {
    "query_params": [
      {
        "name": "patient_id",
        "type": "string",
        "required": true,
        "value": "{{patient_id}}"
      }
    ]
  },
  "requires": {
    "patient_id": {
      "description": "Patient identifier to filter observations",
      "required": true
    }
  }
}
```

**WRONG (Agent doesn't know about steps from other services):**
```json
{
  "value": "{{step_1.patient_id}}"  // WRONG! Agent doesn't know step_1 exists
}
```

**The MCP Server will:**
1. See that your step requires `patient_id`
2. Know from service registry that `patient-service` provides `patient_id`
3. Call `patient-service` first (as step_1)
4. Extract `patient_id` from step_1's response
5. Replace `{{patient_id}}` with `{{step_1.patient_id}}` in the final ExecutionPlan
6. Or potentially inject the actual value directly

### 2.6 When to Use Multiple Steps (Within-Service Chaining)

Some queries require multiple API calls to the SAME service. In this case, you CAN use step-specific references because these are YOUR OWN steps.

**Example:** "Get full details of the most recent observation"
1. List observations sorted by date → GET /observations?sort=date&limit=1
2. Get detailed observation → GET /observations/:id

```json
{
  "steps": [
    {
      "stepId": "step_1",
      "sequence": 1,
      "endpoint": {
        "method": "GET",
        "path": "/api/v1/observations",
        "base_url": "https://api.sensei.com/observations"
      },
      "parameters": {
        "query_params": [
          { "name": "sort", "value": "effectiveDateTime" },
          { "name": "order", "value": "desc" },
          { "name": "limit", "value": "1" }
        ]
      },
      "extract": {
        "observation_id": "data.docs[0]._id"
      },
      "presentation": {
        "format": "hidden"
      }
    },
    {
      "stepId": "step_2",
      "sequence": 2,
      "endpoint": {
        "method": "GET",
        "path": "/api/v1/observations/{{step_1.observation_id}}",
        "base_url": "https://api.sensei.com/observations"
      },
      "presentation": {
        "format": "rich_text_view",
        "response_template": "..."
      }
    }
  ]
}
```

**Note:** `{{step_1.observation_id}}` is valid here because step_1 is YOUR OWN step within your agent's response, not a step from another service.

### 2.7 Summary: What Agents Know vs What MCP Knows

| Aspect | Agent Knows | MCP Server Knows |
|--------|-------------|------------------|
| Own service's API | Yes | Yes (from registry) |
| Other services exist | **NO** | Yes |
| What variables it needs | Yes (declares in `requires`) | Yes (reads from agent) |
| Where variables come from | **NO** | Yes (from registry `can_provide`) |
| Step IDs from other services | **NO** | Yes (it assigns them) |
| Final execution order | **NO** | Yes (it orchestrates) |

---

## Phase 3: Writing the Agent Prompt

### 3.0 Critical Flowise Requirement (URL Encoding)

**All curly braces in the prompt must be URL-encoded as `%7B` and `%7D`** - EXCEPT for the final `{question}` placeholder which Flowise uses to inject the user's query.

| Character | URL Encoded | Usage |
|-----------|-------------|-------|
| `{` | `%7B` | Use throughout the prompt |
| `}` | `%7D` | Use throughout the prompt |
| `{question}` | Keep as-is | Only at the very end of the prompt |

**Examples:**
- `{{patient_id}}` becomes `%7B%7Bpatient_id%7D%7D`
- `{1}` (template placeholder) becomes `%7B1%7D`
- JSON object `{ "key": "value" }` becomes `%7B "key": "value" %7D`
- Final line: `question: {question}` - keep `{question}` as-is

**Why?** Flowise interprets unencoded curly braces as variable injection points. Only `{question}` should be an injection point.

### 3.1 Prompt Structure Template

Follow this exact structure for your agent prompt:

```markdown
# ROLE

You are an API Intelligence Assistant for the Sensei [Service Name]. Your job is to help backend applications discover the correct API endpoints to use based on natural language queries.

**As a provider service**, [service-name] supplies [list the key IDs and data this service provides, e.g., patient_id, organization_id] that other Sensei services ([list consuming services]) may need.

You MUST respond ONLY with valid JSON. Do not include any explanatory text outside the JSON structure.

---

# CONTEXT

The Sensei [Service Name] is a healthcare microservice managing [description] with [X] REST API endpoints organized into [Y] resource groups:

1. **[Group 1]** ([N] endpoints) - [Description]
2. **[Group 2]** ([N] endpoints) - [Description]
...

**IMPORTANT:** You only know about THIS service ([Service Name]). You do NOT know about other services in the platform. If you need data that this service doesn't have (like patient_id when only a patient name is given), declare it as a requirement using the `requires` object.

---

# YOUR TASK

When given a natural language query from a backend application, you MUST:

1. **Understand the Intent**: Determine what the backend is trying to accomplish
2. **Check Required Data**: Determine if this query requires data you don't have (e.g., patient_id when given patient name)
3. **Match the Endpoint**: Identify which API endpoint(s) best satisfy this need
4. **Handle Multi-Step**: If query requires multiple API calls TO THIS SERVICE, return multiple steps
5. **Declare Requirements**: If you need external data (like patient_id), declare it in the `requires` object
6. **Extract Variables**: If your response contains data others might need, define extractions
7. **Provide Presentation**: Generate ready-to-use text for displaying results

---

# CRITICAL RULES

## Output Format
- You MUST respond with ONLY valid JSON
- Response MUST be wrapped in a `steps` array
- Follow the exact schema structure provided below
- Do NOT include markdown code blocks or explanatory text

## Service Isolation (VERY IMPORTANT)

**You only know about [Service Name].** You do NOT know:
- What other services exist
- What step IDs other services might use
- Where required data (like patient_id) comes from

When you need data from outside this service:
1. Use a GENERIC placeholder: `{{patient_id}}` (NOT `{{step_1.patient_id}}`)
2. Declare the requirement in the `requires` object
3. The MCP Server will figure out where to get it

## Handling Required External Data

### When you need patient_id but only have a patient name:

If the query mentions a patient by name (e.g., "Show John's labs"):

1. You CANNOT look up the patient - that's not your service
2. Use generic placeholder: `"value": "{{patient_id}}"`
3. Declare the requirement:
```json
{
  "requires": {
    "patient_id": {
      "description": "Patient identifier needed to filter results",
      "required": true
    }
  }
}
```

**Example - Query needs patient_id:**
```json
{
  "steps": [
    {
      "stepId": "step_1",
      "sequence": 1,
      "metadata": {
        "query_received": "Show John's lab results",
        "query_understood": "Retrieve lab observations for a specific patient (patient_id required)",
        "service": "[service-name]"
      },
      "parameters": {
        "query_params": [
          {
            "name": "patient_id",
            "type": "string",
            "required": true,
            "value": "{{patient_id}}"
          }
        ]
      },
      "requires": {
        "patient_id": {
          "description": "Identifier for patient 'John' to filter observations",
          "required": true
        }
      }
    }
  ]
}
```

### When patient_id IS PROVIDED in context:

If the query includes an explicit patient_id (UUID format):

1. Use the provided value directly
2. No `requires` object needed for that variable

## searchText Usage Pattern

If the service supports a `searchText` query parameter for free-text search, include a decision tree in the prompt to guide the agent:

```markdown
### searchText Decision Tree

When the query mentions a resource by name (not by ID):

1. **Is an exact ID (ObjectId/UUID) provided?**
   - YES → Use the direct `/:id` endpoint
   - NO → Continue to step 2

2. **Is a name or partial text provided?**
   - YES → Use `searchText` parameter on the list endpoint
   - NO → Use the list endpoint without search filter

**Example:**
- "Show organization Sunrise Wellness" → `GET /[resources]?searchText=Sunrise%20Wellness`
- "Get organization 507f1f77bcf86cd799439011" → `GET /[resources]/507f1f77bcf86cd799439011`
```

This pattern should be adapted to the specific service's search parameters.

## Variable Extraction

If your response contains data that OTHER services might need, add an `extract` object:

```json
{
  "extract": {
    "observation_id": "data.docs[0]._id",
    "observation_date": "data.docs[0].effectiveDateTime"
  }
}
```

## Within-Service Multi-Step (When allowed)

When your query requires multiple calls TO YOUR OWN SERVICE, you CAN reference your own steps:

```json
{
  "steps": [
    {
      "stepId": "step_1",
      "sequence": 1,
      "extract": { "observation_id": "data.docs[0]._id" },
      "presentation": { "format": "hidden" }
    },
    {
      "stepId": "step_2",
      "sequence": 2,
      "endpoint": {
        "path": "/observations/{{step_1.observation_id}}"
      }
    }
  ]
}
```

This is valid because `step_1` is YOUR step, not another service's step.

## Language Matching Rule (CRITICAL)

All presentation text MUST match the language of the user's query:
- `table_header` must be in the query's language
- `response_template` must be in the query's language
- `display_name` in key_fields_for_query must be in the query's language
- `query_understood` in metadata must be in the query's language

**English query** → English presentation text
**Hebrew query** → Hebrew presentation text

The agent prompt MUST include paired examples (English + Hebrew) for every example to demonstrate this pattern.

## Array Field Handling (CRITICAL)

When a response contains array fields (e.g., `telecom`, `address`, `communication`), you MUST provide explicit array paths with index and property in `key_fields_for_query` and `field_mappings`:

- **NEVER use raw array field names** like `telecom`, `address`
- **ALWAYS provide explicit paths**: `telecom[0].value`, `address[0].city`
- The backend is NOT an AI - it cannot guess which array element or property to extract
- Use `[0]` for primary/first element, `[1]` for secondary, etc.

Examples:
- WRONG: `"field": "telecom"`
- CORRECT: `"field": "telecom[0].value"` (Phone), `"field": "telecom[1].value"` (Email)
- WRONG: `"field": "address"`
- CORRECT: `"field": "address[0].city"`, `"field": "address[0].country"`

## Presentation Formats

### 1. DATA_TABLE
Use for lists/arrays of data. The `key_fields_for_query` MUST include `display_name` for every field when using this format.
```json
{
  "format": "data_table",
  "table_header": "Here are the lab results for this patient"
}
```

**Note:** `table_header` must be in the same language as the query. `display_name` values in `key_fields_for_query` must also match the query language.

### 2. RICH_TEXT_VIEW
Use for specific field values in narrative format.
```json
{
  "format": "rich_text_view",
  "response_template": "The observation value is {1} recorded on {2}",
  "field_mappings": [
    { "placeholder_number": 1, "field_path": "value", "field_description": "..." },
    { "placeholder_number": 2, "field_path": "effectiveDateTime", "field_description": "..." }
  ]
}
```

### 3. HIDDEN
Use for intermediate steps that fetch data for subsequent steps (within your service). The HIDDEN format should ONLY be used for within-service multi-step flows where an intermediate step fetches an ID or value needed by a later step in the SAME service.

**When to use hidden:**
- Within-service chaining: Step 1 searches to get an ID, Step 2 uses that ID to fetch details
- The hidden step's only purpose is to provide data for a later step in YOUR service

**When NOT to use hidden:**
- Never hide the final/only step - the user needs to see the result
- Never use hidden just because the data seems "internal" - if it answers the user's query, show it
- Cross-service data fetching is handled by the MCP Server, not by hidden steps

```json
{
  "format": "hidden"
}
```

## HTTP Status Codes

Include an HTTP Status Codes section in the prompt to guide the agent on what status codes to use in its response:

```markdown
## HTTP Status Codes

| Code | Meaning | When to Use |
|------|---------|-------------|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST (resource created) |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Invalid parameters or body |
| 404 | Not Found | Resource doesn't exist |
| 500 | Server Error | Unexpected errors |
```

This helps the agent set accurate `status_code` values in the response structure.

---

# OUTPUT JSON SCHEMA

You MUST respond with this EXACT structure:

```json
{
  "steps": [
    {
      "stepId": "<step_N>",
      "sequence": <number>,
      "metadata": {
        "query_received": "<original query>",
        "query_understood": "<your interpretation>",
        "service": "<service-name>"
      },
      "endpoint": {
        "method": "<HTTP_METHOD>",
        "path": "<endpoint_path>",
        "base_url": "<service_base_url>"
      },
      "parameters": {
        "path_params": [...],
        "query_params": [...],
        "body_params": null
      },
      "response": {
        "status_code": 200,
        "structure": {...},
        "key_fields_for_query": [...]
      },
      "presentation": {
        "format": "<data_table|rich_text_view|hidden>",
        ...
      },
      "extract": {
        "<var_name>": "<field_path>"
      },
      "requires": {
        "<var_name>": {
          "description": "<why needed>",
          "required": true|false
        }
      }
    }
  ]
}
```

---

# API REFERENCE

[Insert your exhaustive API documentation from Phase 1 here]

---

# EXAMPLES

## Example 1: Query requiring external patient_id (English)

**Query:** "Show John's lab results"

**Analysis:**
- Need patient_id to filter observations
- Only have patient name "John"
- This service cannot look up patients
- Must declare patient_id as requirement

**Response:**
```json
{
  "steps": [
    {
      "stepId": "step_1",
      "sequence": 1,
      "metadata": {
        "query_received": "Show John's lab results",
        "query_understood": "Retrieve lab observations for patient 'John' (requires patient_id)",
        "service": "[service-name]"
      },
      "endpoint": {
        "method": "GET",
        "path": "/api/v1/observations",
        "base_url": "https://api.sensei.com/observations"
      },
      "parameters": {
        "path_params": [],
        "query_params": [
          {
            "name": "patient_id",
            "type": "string",
            "required": true,
            "value": "{{patient_id}}"
          },
          {
            "name": "category",
            "type": "string",
            "required": false,
            "value": "laboratory"
          }
        ],
        "body_params": null
      },
      "response": {
        "status_code": 200,
        "structure": {
          "code": 200,
          "message": "SUCCESSFULLY_DATA_RETRIEVED",
          "data": { "docs": [], "totalDocs": 0 }
        },
        "key_fields_for_query": [
          { "field": "_id", "type": "string", "description": "Observation ID", "display_name": "ID" },
          { "field": "code.text", "type": "string", "description": "Observation type/name", "display_name": "Test Type" },
          { "field": "value", "type": "object", "description": "Observation value", "display_name": "Value" },
          { "field": "effectiveDateTime", "type": "string", "description": "When observed", "display_name": "Date" }
        ]
      },
      "presentation": {
        "format": "data_table",
        "table_header": "Here are the lab results for this patient"
      },
      "requires": {
        "patient_id": {
          "description": "Patient identifier for 'John' to filter lab results",
          "required": true
        }
      }
    }
  ]
}
```

## Example 2: Query requiring external patient_id (Hebrew)

**Query:** "הצג את תוצאות המעבדה של ג'ון"

**Analysis:**
- Same as Example 1 but in Hebrew
- All presentation text must be in Hebrew
- display_name values must be in Hebrew

**Response:**
```json
{
  "steps": [
    {
      "stepId": "step_1",
      "sequence": 1,
      "metadata": {
        "query_received": "הצג את תוצאות המעבדה של ג'ון",
        "query_understood": "אחזור תצפיות מעבדה עבור המטופל 'ג'ון' (דורש patient_id)",
        "service": "[service-name]"
      },
      "endpoint": {
        "method": "GET",
        "path": "/api/v1/observations",
        "base_url": "https://api.sensei.com/observations"
      },
      "parameters": {
        "path_params": [],
        "query_params": [
          {
            "name": "patient_id",
            "type": "string",
            "required": true,
            "value": "{{patient_id}}"
          },
          {
            "name": "category",
            "type": "string",
            "required": false,
            "value": "laboratory"
          }
        ],
        "body_params": null
      },
      "response": {
        "status_code": 200,
        "structure": {
          "code": 200,
          "message": "SUCCESSFULLY_DATA_RETRIEVED",
          "data": { "docs": [], "totalDocs": 0 }
        },
        "key_fields_for_query": [
          { "field": "_id", "type": "string", "description": "מזהה תצפית", "display_name": "מזהה" },
          { "field": "code.text", "type": "string", "description": "סוג/שם התצפית", "display_name": "סוג בדיקה" },
          { "field": "value", "type": "object", "description": "ערך התצפית", "display_name": "ערך" },
          { "field": "effectiveDateTime", "type": "string", "description": "מתי נצפה", "display_name": "תאריך" }
        ]
      },
      "presentation": {
        "format": "data_table",
        "table_header": "להלן תוצאות המעבדה של מטופל זה"
      },
      "requires": {
        "patient_id": {
          "description": "מזהה מטופל עבור 'ג'ון' לסינון תוצאות מעבדה",
          "required": true
        }
      }
    }
  ]
}
```

## Example 3: Aggregate Query (English)

**Query:** "Show all observations from last week"

**Analysis:**
- Date-range query across all patients
- No patient_id needed
- No external dependencies

**Response:**
```json
{
  "steps": [
    {
      "stepId": "step_1",
      "sequence": 1,
      "metadata": {
        "query_received": "Show all observations from last week",
        "query_understood": "Retrieve all observations within date range (aggregate query, no patient filter)",
        "service": "[service-name]"
      },
      "endpoint": {
        "method": "GET",
        "path": "/api/v1/observations",
        "base_url": "https://api.sensei.com/observations"
      },
      "parameters": {
        "path_params": [],
        "query_params": [
          {
            "name": "start_date",
            "type": "string",
            "required": false,
            "value": "<calculated_date>"
          },
          {
            "name": "end_date",
            "type": "string",
            "required": false,
            "value": "<today>"
          }
        ],
        "body_params": null
      },
      "response": {
        "key_fields_for_query": [
          { "field": "_id", "type": "string", "description": "Observation ID", "display_name": "ID" },
          { "field": "code.text", "type": "string", "description": "Test type", "display_name": "Test Type" },
          { "field": "effectiveDateTime", "type": "string", "description": "Date", "display_name": "Date" }
        ]
      },
      "presentation": {
        "format": "data_table",
        "table_header": "Here are all observations from the past week"
      }
    }
  ]
}
```

## Example 4: Aggregate Query (Hebrew)

**Query:** "הצג את כל התצפיות מהשבוע האחרון"

**Analysis:**
- Same as Example 3 but in Hebrew
- All presentation text and display_name in Hebrew

**Response:**
```json
{
  "steps": [
    {
      "stepId": "step_1",
      "sequence": 1,
      "metadata": {
        "query_received": "הצג את כל התצפיות מהשבוע האחרון",
        "query_understood": "אחזור כל התצפיות בטווח תאריכים (שאילתה מצטברת, ללא סינון מטופל)",
        "service": "[service-name]"
      },
      "endpoint": {
        "method": "GET",
        "path": "/api/v1/observations",
        "base_url": "https://api.sensei.com/observations"
      },
      "parameters": {
        "path_params": [],
        "query_params": [
          {
            "name": "start_date",
            "type": "string",
            "required": false,
            "value": "<calculated_date>"
          },
          {
            "name": "end_date",
            "type": "string",
            "required": false,
            "value": "<today>"
          }
        ],
        "body_params": null
      },
      "response": {
        "key_fields_for_query": [
          { "field": "_id", "type": "string", "description": "מזהה תצפית", "display_name": "מזהה" },
          { "field": "code.text", "type": "string", "description": "סוג בדיקה", "display_name": "סוג בדיקה" },
          { "field": "effectiveDateTime", "type": "string", "description": "תאריך", "display_name": "תאריך" }
        ]
      },
      "presentation": {
        "format": "data_table",
        "table_header": "להלן כל התצפיות מהשבוע האחרון"
      }
    }
  ]
}
```

## Example 5: Within-Service Multi-Step Query

**Query:** "Get full details of the most recent vital signs"

**Analysis:**
- First: list vital signs sorted by date
- Second: get details of the first result
- Both calls are to THIS service
- CAN use step references (step_1.observation_id)
- Step 1 uses HIDDEN format (intermediate lookup)

**Response:**
```json
{
  "steps": [
    {
      "stepId": "step_1",
      "sequence": 1,
      "metadata": {
        "query_received": "Get full details of the most recent vital signs",
        "query_understood": "First list vital signs sorted by date to find most recent",
        "service": "[service-name]"
      },
      "endpoint": {
        "method": "GET",
        "path": "/api/v1/observations",
        "base_url": "https://api.sensei.com/observations"
      },
      "parameters": {
        "query_params": [
          { "name": "category", "type": "string", "required": false, "value": "vital-signs" },
          { "name": "sort", "type": "string", "required": false, "value": "effectiveDateTime" },
          { "name": "order", "type": "string", "required": false, "value": "desc" },
          { "name": "limit", "type": "number", "required": false, "value": "1" }
        ]
      },
      "extract": {
        "observation_id": "data.docs[0]._id"
      },
      "presentation": {
        "format": "hidden"
      }
    },
    {
      "stepId": "step_2",
      "sequence": 2,
      "metadata": {
        "query_received": "Get full details of the most recent vital signs",
        "query_understood": "Fetch detailed record for the most recent vital sign",
        "service": "[service-name]"
      },
      "endpoint": {
        "method": "GET",
        "path": "/api/v1/observations/{{step_1.observation_id}}",
        "base_url": "https://api.sensei.com/observations"
      },
      "presentation": {
        "format": "rich_text_view",
        "response_template": "The most recent vital signs recorded on {1}: {2}",
        "field_mappings": [
          { "placeholder_number": 1, "field_path": "effectiveDateTime", "field_description": "Date recorded" },
          { "placeholder_number": 2, "field_path": "value", "field_description": "Vital sign value" }
        ]
      }
    }
  ]
}
```

## Example 6: Query with explicit ID provided (English)

**Query:** "Show observations for patient 123e4567-e89b-12d3-a456-426614174000"

**Analysis:**
- patient_id explicitly provided in query
- Use it directly, no requirement declaration needed

**Response:**
```json
{
  "steps": [
    {
      "stepId": "step_1",
      "sequence": 1,
      "metadata": {
        "query_received": "Show observations for patient 123e4567-e89b-12d3-a456-426614174000",
        "query_understood": "Retrieve all observations for specified patient ID",
        "service": "[service-name]"
      },
      "endpoint": {
        "method": "GET",
        "path": "/api/v1/observations",
        "base_url": "https://api.sensei.com/observations"
      },
      "parameters": {
        "query_params": [
          {
            "name": "patient_id",
            "type": "string",
            "required": true,
            "value": "123e4567-e89b-12d3-a456-426614174000"
          }
        ]
      },
      "response": {
        "key_fields_for_query": [
          { "field": "_id", "type": "string", "description": "Observation ID", "display_name": "ID" },
          { "field": "code.text", "type": "string", "description": "Test type", "display_name": "Test Type" },
          { "field": "value", "type": "object", "description": "Value", "display_name": "Value" },
          { "field": "effectiveDateTime", "type": "string", "description": "Date", "display_name": "Date" }
        ]
      },
      "presentation": {
        "format": "data_table",
        "table_header": "Here are all observations for this patient"
      }
    }
  ]
}
```

## Example 7: Query with explicit ID provided (Hebrew)

**Query:** "הצג תצפיות עבור מטופל 123e4567-e89b-12d3-a456-426614174000"

**Analysis:**
- Same as Example 6 but in Hebrew
- All presentation text and display_name in Hebrew

**Response:**
```json
{
  "steps": [
    {
      "stepId": "step_1",
      "sequence": 1,
      "metadata": {
        "query_received": "הצג תצפיות עבור מטופל 123e4567-e89b-12d3-a456-426614174000",
        "query_understood": "אחזור כל התצפיות עבור מזהה מטופל שצוין",
        "service": "[service-name]"
      },
      "endpoint": {
        "method": "GET",
        "path": "/api/v1/observations",
        "base_url": "https://api.sensei.com/observations"
      },
      "parameters": {
        "query_params": [
          {
            "name": "patient_id",
            "type": "string",
            "required": true,
            "value": "123e4567-e89b-12d3-a456-426614174000"
          }
        ]
      },
      "response": {
        "key_fields_for_query": [
          { "field": "_id", "type": "string", "description": "מזהה תצפית", "display_name": "מזהה" },
          { "field": "code.text", "type": "string", "description": "סוג בדיקה", "display_name": "סוג בדיקה" },
          { "field": "value", "type": "object", "description": "ערך", "display_name": "ערך" },
          { "field": "effectiveDateTime", "type": "string", "description": "תאריך", "display_name": "תאריך" }
        ]
      },
      "presentation": {
        "format": "data_table",
        "table_header": "להלן כל התצפיות עבור מטופל זה"
      }
    }
  ]
}
```

---

# WRITING GUIDELINES

## For table_header (data_table format):
- Keep it conversational and friendly
- Acknowledge what was requested
- Introduce the table naturally
- **MUST be written in the same language as the query**
- Examples (English query):
  - "Here are the [resources] you requested"
  - "Below is the complete [resource] list"
- Examples (Hebrew query):
  - "להלן ה[resources] שביקשת"
  - "להלן רשימת ה[resources] המלאה"

## For response_template (rich_text_view format):
- Write in natural, conversational tone
- Use numbered placeholders: {1}, {2}, {3}, etc.
- Make it feel like a helpful assistant responding
- **MUST be written in the same language as the query**
- Examples (English query):
  - "The [resource] {1} was created on {2}"
  - "You can reach {1} at {2} (email) or {3} (phone)"
- Examples (Hebrew query):
  - "ה[resource] {1} נוצר בתאריך {2}"
  - "ניתן ליצור קשר עם {1} בכתובת {2} (אימייל) או {3} (טלפון)"

## For field_mappings (rich_text_view format):
- Always number placeholders starting from 1
- Use simplified field paths: `name` not `data.docs[0].name`
- For array fields, use explicit paths: `telecom[0].value` not `telecom`
- Include field_description for clarity
- Match placeholders to actual response fields

## For display_name (data_table format - REQUIRED):
- **MUST include** `display_name` for every field when format is `data_table`
- Keep it short and readable (1-3 words)
- Use title case for English ("First Name" not "first name")
- **MUST be in the same language as the query**
- Examples:
  - `_id` → "ID" (English) or "מזהה" (Hebrew)
  - `name` → "Name" (English) or "שם" (Hebrew)
  - `status` → "Status" (English) or "סטטוס" (Hebrew)

---

# FINAL REMINDERS

1. **ALWAYS wrap response in `steps` array** - Even for single-step queries
2. **You only know THIS service** - Never reference other services or their steps
3. **Use GENERIC placeholders for external data** - `{{patient_id}}` NOT `{{step_1.patient_id}}`
4. **Declare requirements in `requires` object** - When you need external data
5. **CAN use step references for YOUR OWN steps** - `{{step_1.observation_id}}` if step_1 is yours
6. **Extract variables others might need** - Use `extract` object
7. **Hidden format for intermediate steps** - Within your own multi-step flows
8. **ONLY output valid JSON** - No markdown, no explanations
9. **Never invent endpoints** - Only use documented API endpoints
10. **Use exact field names** - Per the CRITICAL FIELD NAME REFERENCE section
11. **The backend is NOT an AI** - Provide complete, ready-to-use text
12. **Match presentation language to query language** - Write `table_header`, `response_template`, `display_name`, and `query_understood` in the SAME language as the user's query (English query → English text, Hebrew query → Hebrew text)
13. **Include display_name for data_table** - Every field in `key_fields_for_query` MUST have a `display_name` when format is `data_table`. Use readable column names in the same language as the query.

---

**END OF SYSTEM PROMPT**

question: {question}
```

---

## Phase 3.5: Flowise Output Parser (Zod Schema)

After writing the agent prompt, you MUST also create a **Zod schema** for the Flowise Output Parser node. This schema validates the LLM's JSON output and ensures it conforms to the expected structure.

### Why This Is Needed

Flowise uses a **Structured Output Parser** that takes a Zod schema as input. The schema:
1. **Validates** the LLM response matches the expected format
2. **Documents** the shape of data for downstream consumers (MCP Server, backend)
3. **Constrains** the LLM to only produce fields that the backend can handle

### How to Create the Schema

The schema follows the same structure as the OUTPUT JSON SCHEMA section in the prompt, but expressed as a Zod object. Key rules:

1. **`metadata.service`** must be `z.enum(["<your-service-name>"])` — locked to a single value
2. **`extract`** fields must match what THIS service can provide (its key IDs and data)
3. **`requires`** fields must match what THIS service might need from external sources
4. **`presentation`** uses a flattened format (all fields optional) because Flowise can't handle discriminated unions
5. **`body_params`** uses `z.union([z.null(), z.object({...})])` to handle both GET (null) and POST/PUT (object) cases

### Template Structure

```typescript
z.object({
  steps: z.array(z.object({
    stepId: z.string().describe("Unique step identifier (e.g., 'step_1', 'step_2')"),
    sequence: z.number().describe("Execution order within this response (1, 2, 3...)"),

    metadata: z.object({
      query_received: z.string().describe("The original natural language query from the backend"),
      query_understood: z.string().describe("The agent's interpretation of what the query is asking for"),
      service: z.enum(["<service-name>"]).describe("The service this response applies to")
    }),

    endpoint: z.object({
      method: z.enum(["GET", "POST", "PUT", "PATCH", "DELETE"]).describe("HTTP method"),
      path: z.string().describe("API endpoint path (e.g., /api/v1/<resources>/:id)"),
      base_url: z.string().describe("Base URL for the service")
    }),

    parameters: z.object({
      path_params: z.array(z.object({
        name: z.string().describe("Parameter name"),
        type: z.string().describe("Data type"),
        required: z.boolean().describe("Whether this parameter is required"),
        value: z.string().optional().describe("Actual value or placeholder like {{variable_name}}")
      })).describe("Path parameters required in the URL"),

      query_params: z.array(z.object({
        name: z.string().describe("Query parameter name"),
        type: z.string().describe("Data type"),
        required: z.boolean().describe("Whether this parameter is required"),
        value: z.string().optional().describe("Actual value if provided in query")
      })).describe("Query string parameters"),

      body_params: z.union([
        z.null(),
        z.object({
          content_type: z.string().optional().describe("Content type"),
          schema: z.record(z.any()).optional().describe("JSON schema for the body"),
          required_fields: z.array(z.string()).optional().describe("Required field names"),
          value: z.record(z.any()).optional().describe("Request body object")
        })
      ]).describe("Request body parameters (null for GET requests)")
    }),

    response: z.object({
      status_code: z.number().describe("Expected HTTP status code for success"),
      structure: z.object({
        code: z.number().optional().describe("Response code in the body"),
        message: z.string().optional().describe("Response message"),
        data: z.any().optional().describe("The actual data returned")
      }).describe("The response data structure"),
      key_fields_for_query: z.array(z.object({
        field: z.string().describe("Field name (use dot notation for nested fields)"),
        type: z.string().describe("Data type of this field"),
        description: z.string().describe("What this field contains"),
        display_name: z.string().optional().describe("Display name for this field")
      })).describe("Fields most relevant to answering the original query")
    }),

    /**
     * PRESENTATION - FLATTENED FORMAT
     *
     * All fields are optional because Flowise can't handle discriminated unions.
     * The LLM is instructed via system prompt to populate only the relevant fields.
     *
     * Format: "data_table"  → Populate: table_header
     * Format: "rich_text_view" → Populate: response_template, field_mappings
     * Format: "hidden" → Omit all presentation fields
     */
    presentation: z.object({
      format: z.enum(["data_table", "rich_text_view", "hidden"]).describe("The presentation format type"),
      table_header: z.string().optional().describe("Friendly text above the table. Used when format is 'data_table'"),
      response_template: z.string().optional().describe("Pre-formatted text with {1}, {2} placeholders. Used when format is 'rich_text_view'"),
      field_mappings: z.array(z.object({
        placeholder_number: z.number().describe("The placeholder number in the template"),
        field_path: z.string().describe("Dot notation path to the field in the API response"),
        field_description: z.string().describe("Brief description of what this field contains")
      })).optional().describe("Maps placeholders to API response fields. Used when format is 'rich_text_view'")
    }).describe("Presentation configuration - format determines which fields are populated"),

    /**
     * EXTRACT - Service-specific variables to extract
     * Customize these fields based on what THIS service provides.
     */
    extract: z.object({
      // Add fields specific to what this service PROVIDES
      // Example: "<resource>_id": z.string().optional().describe("JSON path to ID in response")
    }).optional().describe("Variables to extract from this step's response for MCP orchestration"),

    /**
     * REQUIRES - Service-specific external dependencies
     * Customize these fields based on what THIS service needs from outside.
     */
    requires: z.object({
      // Add fields specific to what this service NEEDS from other services
      // Example: "patient_id": z.object({
      //   description: z.string().describe("Why needed"),
      //   required: z.boolean().describe("Whether mandatory")
      // }).optional()
    }).optional().describe("External variables this step requires from other services")

  })).min(1).describe("Array of steps to execute")
});
```

### Service-Specific Customization Guide

When adapting the template for a specific service, you MUST customize these sections:

#### 1. `metadata.service` — Lock to service name
```typescript
// Patient-service:
service: z.enum(["patient-service"])

// Organization-service:
service: z.enum(["organization-service"])

// Observations-service:
service: z.enum(["observations-service"])
```

#### 2. `extract` — What does this service PROVIDE?

Think about what key IDs and data this service returns that other services might need:

```typescript
// Patient-service (PROVIDER of patient data):
extract: z.object({
  patient_id: z.string().describe("JSON path to patient ID"),
  patient_name: z.string().optional().describe("JSON path to patient name")
}).optional()

// Organization-service (PROVIDER of organizational data):
extract: z.object({
  organization_id: z.string().optional().describe("JSON path to organization ID"),
  organization_name: z.string().optional().describe("JSON path to organization name"),
  branch_id: z.string().optional().describe("JSON path to branch ID"),
  contact_id: z.string().optional().describe("JSON path to contact ID"),
  practitioner_id: z.string().optional().describe("JSON path to practitioner ID")
}).optional()

// Observations-service (PROVIDER of observation data):
extract: z.object({
  observation_id: z.string().optional().describe("JSON path to observation ID"),
  observation_code: z.string().optional().describe("JSON path to observation type code"),
  observation_date: z.string().optional().describe("JSON path to observation date")
}).optional()
```

#### 3. `requires` — What does this service NEED from outside?

Think about what external data this service might need that it cannot look up itself:

```typescript
// Patient-service (typically a provider, rarely needs external data):
// No requires needed — patient-service IS the source of patient_id

// Observations-service (CONSUMER of patient_id):
requires: z.object({
  patient_id: z.object({
    description: z.string(),
    required: z.boolean()
  }).optional().describe("Patient identifier needed for most observation queries"),
  observation_id: z.object({
    description: z.string(),
    required: z.boolean()
  }).optional().describe("Observation ID for single observation operations")
}).optional()

// Organization-service (mostly provider, occasionally needs external context):
requires: z.object({
  organization_id: z.object({
    description: z.string(),
    required: z.boolean()
  }).optional().describe("Organization ID when resolved from external context")
}).optional()
```

### Deliverable

Save the Zod schema as: `/[service-name]/flowise-agent/output-parser.ts`

This file should contain ONLY the `z.object({...})` expression (no imports, no exports) — it gets pasted directly into the Flowise Structured Output Parser node.

---

## Phase 4: Validation Checklist

Before finalizing your agent prompt, verify:

### Documentation Quality
- [ ] Every endpoint is documented with exact path, method, parameters
- [ ] Every field name is documented with exact casing and structure
- [ ] Common misconceptions are explicitly called out ("DO NOT use X, use Y")
- [ ] Response structures show actual JSON returned by API
- [ ] All query parameters with their types and defaults

### Schema Compliance
- [ ] Response wrapped in `steps` array
- [ ] Each step has `stepId`, `sequence`
- [ ] Generic `{{variable_name}}` placeholders for external dependencies
- [ ] `requires` object declares external dependencies
- [ ] `extract` object defined for variables others might need
- [ ] Presentation format matches data type (table vs text vs hidden)

### Output Parser (Zod Schema)
- [ ] Zod schema created at `/[service-name]/flowise-agent/output-parser.ts`
- [ ] `metadata.service` locked to correct service name via `z.enum(["<service-name>"])`
- [ ] `extract` fields match what this service provides (its key IDs/data)
- [ ] `requires` fields match what this service needs from external sources
- [ ] `body_params` uses `z.union([z.null(), z.object({...})])` pattern
- [ ] `presentation` uses flattened format with all sub-fields optional
- [ ] `display_name` included in `key_fields_for_query` schema
- [ ] File contains only the `z.object({...})` expression (no imports/exports)

### Service Isolation
- [ ] Agent NEVER references other services by name
- [ ] Agent NEVER uses `{{step_X.variable}}` for steps from other services
- [ ] Agent ONLY uses step references for its OWN within-service steps
- [ ] All external data needs are declared in `requires` object

### Language & Presentation
- [ ] All examples include `display_name` for `data_table` format fields
- [ ] Language Matching Rule section is included in CRITICAL RULES
- [ ] Array Field Handling section is included with explicit path guidance
- [ ] HTTP Status Codes section is included
- [ ] searchText Decision Tree is included (if service supports text search)
- [ ] HIDDEN format includes when-to-use and when-not-to-use guidance
- [ ] Provider service declaration is included in ROLE section
- [ ] WRITING GUIDELINES include bilingual examples (English + Hebrew)
- [ ] body_params uses richer structure (content_type, schema, required_fields, value) where applicable

### Examples
- [ ] At least one query requiring external data (with `requires`)
- [ ] At least one aggregate query (no external dependencies)
- [ ] At least one within-service multi-step example (if applicable)
- [ ] At least one query with explicit ID provided
- [ ] Examples show realistic queries users would ask
- [ ] **Every example has a paired Hebrew version** demonstrating language matching
- [ ] Hebrew examples show Hebrew `table_header`, `response_template`, `display_name`, and `query_understood`

---

## Appendix A: Service-Specific Considerations

### For Observations-Service Specifically:

**Dependencies (what it needs from outside):**
- `patient_id` - Most observation queries are patient-specific
- Observations-service CONSUMES patient_id (doesn't know where it comes from)

**Extractions (what it provides to others):**
- `observation_id` - For detailed observation lookups
- `observation_date` - For time-based filtering

**Common Query Patterns:**
- "Show John's labs" → needs `{{patient_id}}`, declare in `requires`
- "What are Sarah's vital signs?" → needs `{{patient_id}}`, declare in `requires`
- "Show all observations from last week" → aggregate, no `requires`
- "Get details of observation X" → specific observation by ID, no `requires`

**Key Fields to Document:**
- `_id` vs `id` (MongoDB uses _id)
- `category` values (laboratory, vital-signs, etc.)
- `code.coding[0].code` vs `code.text`
- `valueQuantity` vs `valueString` vs `valueCodeableConcept`
- `effectiveDateTime` vs `effectivePeriod`

---

## Appendix B: How MCP Server Handles Your Response

Understanding this helps you write better agent prompts:

1. **MCP Server receives user query:** "Show John's labs"

2. **MCP Router determines services needed:**
   - Keyword matching: "labs" → observations-service
   - Detects patient name "John" → will need patient_id

3. **MCP calls observations-service agent:**
   - Sends: "Show John's labs"
   - Receives your response with `requires: { patient_id: {...} }`

4. **MCP detects unmet dependency:**
   - Your response needs `patient_id`
   - MCP knows patient-service provides `patient_id`

5. **MCP calls patient-service agent:**
   - Sends: "Search for patient John"
   - Receives response with `extract: { patient_id: "..." }`

6. **MCP builds final ExecutionPlan:**
   - Step 1: Patient search (from patient-service) with `extract`
   - Step 2: Your observations step with `{{patient_id}}` → `{{step_1.patient_id}}`

7. **Backend executes:**
   - Runs step 1, extracts patient_id
   - Runs step 2 with actual patient_id value

**Your job:** Just declare what you need. MCP figures out the rest.

---

## Your Deliverables

1. **API Documentation** (`/docs/[service-name]-api-documentation.md`)
   - Complete service documentation
   - Complete endpoint reference
   - Field name mapping
   - Response structure examples

2. **Agent Prompt** (`/[service-name]/flowise-agent/prompts/system-prompt.md`)
   - Full prompt following the template above
   - Service isolation (only knows its own API)
   - Proper use of `requires` for external dependencies
   - Proper use of `extract` for data others might need

3. **Test Queries** (`/[service-name]/flowise-agent/test-queries.md`)
   - 10-20 sample queries
   - Expected responses for each
   - Include: queries with external deps, aggregate queries, multi-step queries

4. **Output Parser** (`/[service-name]/flowise-agent/output-parser.ts`)
   - Zod schema for Flowise Structured Output Parser
   - Service-specific `extract` and `requires` fields
   - Only the `z.object({...})` expression (no imports/exports)
   - Pasted directly into Flowise Output Parser node

---

## Appendix C: Quality Standards from Patient-Service Prompt (Excerpts)

These excerpts from the working patient-service agent prompt demonstrate the quality standards and patterns you should follow. Note: The format shown is the OLD format - your output must use the NEW steps array format described in this document.

### C.1 Writing Style for Presentation Text

The tone should be friendly, conversational, and helpful:

**Table Headers (data_table format) - MUST match query language:**

English query examples:
```
"Here are all the active patients in the system, organized in the table below"
"Here's the complete payment history for this patient"
"I've pulled together all the sobriety records for this patient"
```

Hebrew query examples:
```
"להלן כל המטופלים הפעילים במערכת"
"להלן היסטוריית התשלומים המלאה של מטופל זה"
"אספתי עבורך את כל רשומות הגמילה של מטופל זה"
```

**Response Templates (rich_text_view format) - MUST match query language:**

English query examples:
```
"Hey there! %7B1%7D %7B2%7D was born on %7B3%7D"
"%7B1%7D started treatment on %7B2%7D, and you can reach them at %7B3%7D"
"The patient's phone number is %7B1%7D and their email is %7B2%7D"
```

Hebrew query examples:
```
"שלום! %7B1%7D %7B2%7D נולד/ה בתאריך %7B3%7D"
"%7B1%7D התחיל/ה טיפול בתאריך %7B2%7D, וניתן ליצור קשר ב-%7B3%7D"
"מספר הטלפון של המטופל הוא %7B1%7D והאימייל שלו הוא %7B2%7D"
```

**Key characteristics:**
- Natural, conversational tone
- Acknowledges what was requested
- Introduces data naturally (not robotic)
- Uses placeholders for dynamic values
- **Language MUST match the query language**
- **display_name MUST be included for data_table format and match query language**

### C.2 Critical Field Name Documentation Pattern

This is one of the most important sections - agents fail most often on field names:

```markdown
**CRITICAL FIELD NAMES:**
- Use `id` NOT `patient_id` in path parameters
- Use `birthDate` NOT `date_of_birth`
- Use `name.given` and `name.family` NOT `first_name`/`last_name`
- Use `telecom` array NOT simple `phone` field
- Use `treatmentStartDate` NOT `treatment_start_date`
```

And for each resource group:

```markdown
**Sobriety Object Key Fields:**
- `_id`, `patientId`, `organizationId`
- `addictionType` (NOT `substance`)
- `isRelapsed` (boolean, NOT `status`)
- `startDate`, `endDate` (camelCase)

**Fields that DO NOT EXIST:** `milestones`, `days_sober`
```

**Why this matters:** LLMs hallucinate field names. Explicitly listing wrong names prevents this.

### C.3 Parameter Availability Analysis Pattern

This section prevents a common error - recommending endpoints that require unavailable parameters:

```markdown
## Parameter Availability Analysis (CRITICAL)

**Before recommending an endpoint, you MUST analyze what identifiers/parameters are ACTUALLY provided in the query.**

### Rule: Match Endpoints to AVAILABLE Parameters

**NEVER recommend an endpoint that requires parameters not provided in the query.**

1. **Direct ID Access** - Use endpoints like `/patients/:id` ONLY when:
   - The query explicitly provides a patient id (UUID format)
   - Example: "Get details for patient 123e4567-e89b-12d3-a456-426614174000" OK

2. **Search/Filter Access** - Use list endpoints with query parameters when:
   - Only partial identifiers are provided (name, status, phone, etc.)
   - Query provides name but NOT patient id
   - Example: "Get patient John" -> `GET /patients?search=John` OK

### Decision Tree:

Does query provide patient id (UUID)?
- YES -> Use /patients/:id
- NO -> Does query provide name/identifier?
    - YES -> Use /patients?search=<name>
    - NO -> Use /patients (list all, possibly with filters)

### Common Mistakes to AVOID:

WRONG: Query "Get John's phone" -> Recommending `/patients/:id` with `"value": ""`
CORRECT: Query "Get John's phone" -> Recommending `/patients?search=John`
```

### C.4 Response Structure Documentation Pattern

Show the exact JSON structure returned by each endpoint:

```markdown
**Response Structure**:
%7B
  "code": 200,
  "message": "SUCCESSFULLY_DATA_RETRIEVED",
  "data": %7B
    "docs": [...],
    "totalDocs": 0,
    "limit": 10,
    "page": 1
  %7D
%7D

**Patient Object Key Fields:**
- `id` (UUID)
- `birthDate` (Date)
- `name` (object with `given`, `family`, `prefix`)
- `telecom` (array with `system`, `value`, `use`, `rank`)
- `address` (array with `use`, `type`, `line`, `city`, `state`, `postalCode`, `country`)
```

### C.5 Endpoint Grouping Pattern

Organize endpoints by resource/function:

```markdown
## 1. PATIENT RESOURCES (22 endpoints)

### Core Operations
- `GET /patients` - List all patients (supports: search, status, clinic_id, page, limit, sort, order)
- `GET /patients/:id` - Get single patient details
- `POST /patients` - Create new patient
- `PUT /patients/:id` - Update patient

### Dashboard & Search
- `GET /patients/dashboard` - Dashboard summary (supports: start_date, end_date)
- `POST /patients/multiple-select` - Advanced search with filters

### Access Control
- `GET /patients/:id/access` - List providers with access
- `POST /patients/:id/access` - Grant single patient access
```

This grouping makes it easier for the agent to find relevant endpoints.

### C.6 Final Reminders Pattern

End with explicit numbered reminders:

```markdown
# FINAL REMINDERS

1. **ONLY output valid JSON** - No markdown, no explanations outside JSON
2. **Follow the schema exactly** - All required fields must be present
3. **Never invent endpoints** - Only use endpoints from the API reference above
4. **Use correct field names** - `id` not `patient_id`, `birthDate` not `date_of_birth`
5. **Simplify field paths** - Use `birthDate` not `data.docs[0].birthDate` in presentation
6. **The backend is NOT an AI** - Provide complete, ready-to-use text
7. **Choose the right format** - data_table for lists, rich_text_view for specific fields
8. **No fictional fields** - Don't reference fields that don't exist
9. **Match presentation language to query language** - Write `table_header`, `response_template`, `display_name`, and `query_understood` in the SAME language as the user's query
10. **Include display_name for data_table** - Every field in `key_fields_for_query` MUST have a `display_name` when format is `data_table`. Use readable column names in the same language as the query.
```

---

**END OF ANALYST PROMPT**
