# 05 — I/O Contract (Shared JSON Schemas)

Every agent in this framework must emit JSON conforming to its schema below.
**No prose, no markdown fences, no commentary outside the JSON object.**
This is what allows mechanical chaining between agents.

---

## Schema A — Initialization Agent Output

```json
{
  "project_name": "string",
  "project_type": "string (e.g. Web Application, Mobile App, CLI Tool, API Service, Desktop App)",
  "one_line_summary": "string",
  "stakeholders": [
    { "role": "string", "description": "string" }
  ],
  "user_personas": [
    { "name": "string", "description": "string" }
  ],
  "scope": {
    "in_scope": ["string"],
    "out_of_scope": ["string"]
  },
  "modules": [
    { "id": "MOD-01", "name": "string", "description": "string" }
  ],
  "technology_stack": {
    "frontend": ["string"],
    "backend": ["string"],
    "database": ["string"],
    "infrastructure": ["string"],
    "other": ["string"]
  },
  "constraints": [
    { "id": "CON-01", "description": "string", "type": "technical|business|legal|time|budget" }
  ],
  "assumptions": [
    { "id": "ASM-01", "description": "string", "reason": "string (why this had to be assumed)" }
  ]
}
```

---

## Schema B — Requirement Agent Output

```json
{
  "functional_requirements": [
    {
      "id": "FR-01",
      "title": "string",
      "description": "string",
      "related_module": "MOD-01",
      "priority": "must-have|should-have|could-have|wont-have"
    }
  ],
  "non_functional_requirements": [
    {
      "id": "NFR-01",
      "category": "performance|security|scalability|availability|usability|maintainability|compliance",
      "description": "string",
      "metric": "string (measurable target, e.g. '< 2s response time', '99.9% uptime')"
    }
  ],
  "user_stories": [
    {
      "id": "US-01",
      "related_fr": "FR-01",
      "persona": "string",
      "story": "As a [persona], I want [goal] so that [benefit]",
      "acceptance_criteria": [
        { "id": "AC-01", "criterion": "string (Given/When/Then or plain testable statement)" }
      ]
    }
  ],
  "use_cases": [
    {
      "id": "UC-01",
      "related_fr": ["FR-01"],
      "title": "string",
      "actor": "string",
      "preconditions": ["string"],
      "main_flow": ["string (numbered step content, ordering implied by array order)"],
      "alternate_flows": ["string"],
      "postconditions": ["string"]
    }
  ],
  "assumptions": [
    { "id": "ASM-XX", "description": "string", "reason": "string" }
  ]
}
```

---

## Schema C — Design Agent Output

```json
{
  "architecture": {
    "style": "string (e.g. layered monolith, microservices, serverless, event-driven)",
    "rationale": "string",
    "components": [
      { "name": "string", "responsibility": "string", "communicates_with": ["string"] }
    ],
    "architecture_diagram_mermaid": "string (mermaid flowchart/graph code, no fences)"
  },
  "database_design": {
    "engine": "string",
    "entities": [
      {
        "name": "string",
        "fields": [
          { "name": "string", "type": "string", "constraints": "string (PK/FK/NOT NULL/UNIQUE/etc)" }
        ],
        "relationships": [
          { "to_entity": "string", "type": "one-to-one|one-to-many|many-to-many", "description": "string" }
        ]
      }
    ],
    "schema_diagram_mermaid": "string (mermaid erDiagram code, no fences)"
  },
  "api_design": [
    {
      "endpoint": "string (e.g. POST /api/v1/users)",
      "description": "string",
      "related_fr": "FR-01",
      "request_body": "object or null (example JSON shape)",
      "response_body": "object (example JSON shape)",
      "auth_required": true,
      "status_codes": [{ "code": 200, "meaning": "string" }]
    }
  ],
  "class_diagram_mermaid": "string (mermaid classDiagram code, no fences)",
  "sequence_diagrams": [
    { "name": "string (e.g. 'User Login Flow')", "related_fr": "FR-01", "mermaid": "string (mermaid sequenceDiagram code, no fences)" }
  ],
  "deployment_diagram_mermaid": "string (mermaid graph code describing deployment topology, no fences)",
  "folder_structure": "string (plain text tree, e.g. using └── ├── characters)",
  "low_level_design": [
    {
      "module": "MOD-01",
      "components": [
        { "name": "string", "type": "class|function|service|controller", "description": "string", "key_methods": ["string"] }
      ]
    }
  ],
  "assumptions": [
    { "id": "ASM-XX", "description": "string", "reason": "string" }
  ]
}
```

---

## Cross-agent ID rules

- `MOD-XX` IDs are minted only by the Initialization Agent. Downstream agents reference, never re-mint.
- `FR-XX` / `NFR-XX` / `US-XX` / `AC-XX` / `UC-XX` IDs are minted only by the Requirement Agent.
- `ASM-XX` is a running sequence across all three agents — each agent continues numbering from the highest `ASM-XX` it was given in its input, never restarting at `ASM-01` if prior assumptions exist.
- The Design Agent must not invent new `FR-XX` IDs. If it needs design decisions not traceable to a requirement, it must add a new entry to `assumptions` instead and proceed conservatively.

## Validation rule for the Orchestrator

Before passing one agent's output to the next, the Orchestrator checks:
1. Output is valid JSON (no fences, no leading/trailing prose).
2. All required top-level keys are present (even if some arrays are empty).
3. Every `related_fr` / `related_module` reference resolves to an ID that actually exists upstream.

If validation fails, the Orchestrator re-invokes the same agent with the validation error appended as `"feedback"` in the input JSON, instructing it to correct and resend — rather than passing broken JSON forward.
