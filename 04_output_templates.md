# 04 — Output Templates

These are the Markdown templates the Orchestrator fills in from agent JSON
to produce the five files of the Specification Repository. `{{ }}` marks a
substitution point; `{{#each x}}...{{/each}}` marks a repeated block over an
array — pseudocode for "loop and render this block per item," not a specific
templating engine.

---

## PRD.md

```markdown
# Product Requirements Document — {{project_name}}

**Type:** {{project_type}}
**Summary:** {{one_line_summary}}

## 1. Stakeholders
{{#each stakeholders}}
- **{{role}}** — {{description}}
{{/each}}

## 2. User Personas
{{#each user_personas}}
- **{{name}}** — {{description}}
{{/each}}

## 3. Scope

### In Scope
{{#each scope.in_scope}}
- {{this}}
{{/each}}

### Out of Scope
{{#each scope.out_of_scope}}
- {{this}}
{{/each}}

## 4. Modules
{{#each modules}}
- **{{id}} — {{name}}**: {{description}}
{{/each}}

## 5. Technology Stack
- **Frontend:** {{technology_stack.frontend joined by ", "}}
- **Backend:** {{technology_stack.backend joined by ", "}}
- **Database:** {{technology_stack.database joined by ", "}}
- **Infrastructure:** {{technology_stack.infrastructure joined by ", "}}

## 6. Constraints
{{#each constraints}}
- **{{id}}** ({{type}}): {{description}}
{{/each}}

## 7. Functional Requirements
{{#each functional_requirements}}
- **{{id}}** [{{priority}}] ({{related_module}}): {{title}} — {{description}}
{{/each}}

## 8. Non-Functional Requirements
{{#each non_functional_requirements}}
- **{{id}}** ({{category}}): {{description}} — *Target: {{metric}}*
{{/each}}

## 9. User Stories & Acceptance Criteria
{{#each user_stories}}
### {{id}} ({{related_fr}})
{{story}}

Acceptance Criteria:
{{#each acceptance_criteria}}
- **{{id}}**: {{criterion}}
{{/each}}
{{/each}}

## 10. Use Cases
{{#each use_cases}}
### {{id}} — {{title}}
- **Actor:** {{actor}}
- **Related FRs:** {{related_fr joined}}
- **Preconditions:** {{preconditions joined}}
- **Main Flow:**
  {{#each main_flow}}
  1. {{this}}
  {{/each}}
- **Alternate Flows:** {{alternate_flows joined}}
- **Postconditions:** {{postconditions joined}}
{{/each}}

## 11. Assumptions Log
{{#each combined_deduplicated_assumptions sorted by id}}
- **{{id}}**: {{description}} — *{{reason}}*
{{/each}}
```

---

## HLD.md

```markdown
# High-Level Design — {{project_name}}

## 1. Architecture Overview
**Style:** {{architecture.style}}
**Rationale:** {{architecture.rationale}}

### Components
{{#each architecture.components}}
- **{{name}}** — {{responsibility}} (talks to: {{communicates_with joined}})
{{/each}}

### Architecture Diagram
\`\`\`mermaid
{{architecture.architecture_diagram_mermaid}}
\`\`\`

## 2. Database Overview
**Engine:** {{database_design.engine}}

{{#each database_design.entities}}
- **{{name}}** — relationships: {{relationships, render as "to {{to_entity}} ({{type}}): {{description}}"}}
{{/each}}

### Schema Diagram
\`\`\`mermaid
{{database_design.schema_diagram_mermaid}}
\`\`\`

## 3. API Surface (Summary)
{{#each api_design}}
- `{{endpoint}}` — {{description}} ({{related_fr}})
{{/each}}

(Full request/response contracts are in LLD.md.)

## 4. Deployment Overview
\`\`\`mermaid
{{deployment_diagram_mermaid}}
\`\`\`
```

---

## LLD.md

```markdown
# Low-Level Design — {{project_name}}

## 1. Database Schema (Full)
{{#each database_design.entities}}
### {{name}}
| Field | Type | Constraints |
|---|---|---|
{{#each fields}}
| {{name}} | {{type}} | {{constraints}} |
{{/each}}

Relationships:
{{#each relationships}}
- {{type}} → **{{to_entity}}**: {{description}}
{{/each}}
{{/each}}

## 2. API Design (Full)
{{#each api_design}}
### `{{endpoint}}`
- **Description:** {{description}}
- **Implements:** {{related_fr}}
- **Auth required:** {{auth_required}}
- **Request body:**
\`\`\`json
{{request_body, pretty-printed, or "(none)"}}
\`\`\`
- **Response body:**
\`\`\`json
{{response_body, pretty-printed}}
\`\`\`
- **Status codes:** {{#each status_codes}}{{code}} = {{meaning}}; {{/each}}
{{/each}}

## 3. Class Diagram
\`\`\`mermaid
{{class_diagram_mermaid}}
\`\`\`

## 4. Sequence Diagrams
{{#each sequence_diagrams}}
### {{name}} ({{related_fr}})
\`\`\`mermaid
{{mermaid}}
\`\`\`
{{/each}}

## 5. Low-Level Module Design
{{#each low_level_design}}
### {{module}}
{{#each components}}
- **{{name}}** (`{{type}}`) — {{description}}
  - Key methods: {{key_methods joined}}
{{/each}}
{{/each}}

## 6. Folder Structure
\`\`\`
{{folder_structure}}
\`\`\`
```

---

## issues.md

```markdown
# Issues — {{project_name}}

Generated from functional requirements. Grouped by module.

{{#each modules}}
## {{id}} — {{name}}

{{#each functional_requirements where related_module == this module's id}}
### [{{id}}] {{title}}  `priority: {{priority}}`

{{description}}

**Implements:**
{{#each api_design where related_fr == this FR's id}}
- `{{endpoint}}`
{{/each}}

**Covered by user stories:**
{{#each user_stories where related_fr == this FR's id}}
- {{id}}: {{story}}
  {{#each acceptance_criteria}}
  - [ ] {{criterion}}
  {{/each}}
{{/each}}

---
{{/each}}
{{/each}}
```

---

## plan.md

```markdown
# Delivery Plan — {{project_name}}

## Phase 0 — Foundations
- Set up repository using the folder structure in LLD.md
- Provision infrastructure per the deployment diagram in HLD.md
- Stack: {{technology_stack summary}}

{{#each modules, ordered: modules containing only must-have FRs first}}
## Phase {{n}} — {{name}}
**Closes:** {{functional_requirements for this module, listed by id}}

- Implement database entities: {{entities related to this module}}
- Implement endpoints: {{api_design endpoints related to this module's FRs}}
- Implement and verify acceptance criteria for: {{user_stories for this module}}
{{/each}}

## Final Phase — Non-Functional Hardening
**Addresses:** {{non_functional_requirements listed by id}}

{{#each non_functional_requirements}}
- {{id}} ({{category}}): {{description}} — verify against target: {{metric}}
{{/each}}
```

---

## Rendering notes for the Orchestrator

- "joined" means comma-separate the array's items into one string.
- Where a field says "pretty-printed," indent the JSON object 2 spaces for
  readability; if `request_body` is `null`, render `(none)` instead of the
  literal word null.
- Modules with zero functional requirements should never occur if the
  Requirement Agent followed its rules — but if one slips through, the
  Orchestrator should render that module's `issues.md` section with a single
  flagged line: `> ⚠ No functional requirements were generated for this
  module — re-run the Requirement Agent.` rather than silently omitting it.
- Every `{{n}}` phase number in plan.md increments sequentially starting
  from 1, after Phase 0.
