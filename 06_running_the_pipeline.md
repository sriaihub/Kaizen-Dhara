# 06 — Running the Pipeline

Three ways to actually use these prompts, from least to most automated.

---

## Option A — Manual, in Claude.ai (no code)

1. Open a new Claude chat. Paste the **entire contents** of the code block
   inside `01_initialization_agent.md` as your first message, followed by
   your real project idea, like:

   ```
   [paste the whole system prompt block from 01_initialization_agent.md]

   ---
   Project idea: Build an online library management system.
   ```

2. Claude responds with a JSON object. Copy it.

3. Open a **new** chat (or continue — doesn't matter, but a new chat keeps
   it clean). Paste the contents of `02_requirement_agent.md`, then paste
   the JSON from step 2 as the input.

4. Copy the JSON you get back.

5. New chat again. Paste `03_design_agent.md`'s contents, then paste:
   ```json
   { "initialization": <paste Schema A JSON>, "requirements": <paste Schema B JSON> }
   ```

6. You now have all three JSON blobs. Paste all three plus the contents of
   `04_output_templates.md` into a final chat and ask Claude to render the
   five Markdown files per the templates.

This works fine for one-off projects. It's tedious for iteration — use
Option B if you'll be regenerating specs often.

---

## Option B — One Claude session as the Orchestrator (semi-manual)

Paste the contents of `00_orchestrator_agent.md` as the system prompt /
first message, then give it your project idea. Claude will internally
role-play all three agent stages in sequence inside one conversation,
validate each stage itself, and hand you the five finished files directly.

This sacrifices some rigor (one model instance is doing all three jobs in
character rather than three genuinely separate calls/contexts) in exchange
for convenience. Good for quick drafts; use Option C for anything you want
to mechanically trust or re-run unattended.

---

## Option C — Scripted, with the Anthropic API (Python)

This is the "real" multi-agent version: four separate API calls, JSON
piped mechanically between them, no copy-paste, no risk of the model
blending agent roles together.

```python
import json
import anthropic

client = anthropic.Anthropic()  # reads ANTHROPIC_API_KEY from env
MODEL = "claude-sonnet-4-6"

def load_system_prompt(path: str) -> str:
    """Extract the ``` fenced block from one of the agent .md files."""
    text = open(path, encoding="utf-8").read()
    start = text.index("```") + 3
    end = text.index("```", start)
    return text[start:end].strip()

def call_agent(system_prompt: str, user_input: str) -> dict:
    resp = client.messages.create(
        model=MODEL,
        max_tokens=8000,
        system=system_prompt,
        messages=[{"role": "user", "content": user_input}],
    )
    raw = "".join(block.text for block in resp.content if block.type == "text")
    return json.loads(raw)  # raises if the agent didn't return clean JSON

def run_pipeline(project_idea: str) -> dict:
    init_prompt = load_system_prompt("01_initialization_agent.md")
    req_prompt  = load_system_prompt("02_requirement_agent.md")
    design_prompt = load_system_prompt("03_design_agent.md")

    schema_a = call_agent(init_prompt, project_idea)
    schema_b = call_agent(req_prompt, json.dumps(schema_a))
    schema_c = call_agent(design_prompt, json.dumps({
        "initialization": schema_a,
        "requirements": schema_b,
    }))

    return {"initialization": schema_a, "requirements": schema_b, "design": schema_c}

if __name__ == "__main__":
    result = run_pipeline("Build an online library management system.")
    with open("spec_output.json", "w", encoding="utf-8") as f:
        json.dump(result, f, indent=2)
    print("Pipeline complete. Combined JSON written to spec_output.json")
    print(f"Modules: {len(result['initialization']['modules'])}")
    print(f"Functional requirements: {len(result['requirements']['functional_requirements'])}")
    print(f"API endpoints: {len(result['design']['api_design'])}")
```

**Notes on this script:**

- `load_system_prompt` is a simple convenience — it assumes the first fenced
  code block in each `.md` file IS the system prompt, which is how every
  agent file in this package is structured.
- `call_agent` will raise `json.JSONDecodeError` if an agent ever returns
  prose alongside JSON. In production, wrap this in a retry that re-sends
  the same input with an added `"feedback": "Your last response was not
  valid JSON: <error>. Resend as JSON only."` field, per the Orchestrator's
  retry policy in `00_orchestrator_agent.md`.
- After `run_pipeline` returns, write a fourth small script (or extend this
  one) that walks `04_output_templates.md`'s structure and renders the five
  `.md` files from `result["initialization"]`, `result["requirements"]`,
  and `result["design"]`. That part is plain string templating — no LLM
  call needed, which is the point of having struck a strict JSON contract
  in the first place.
- Swap `MODEL` to whichever Claude model you have API access to; nothing
  about these prompts is version-pinned.

---

## Which option should you pick?

- **Just exploring / one project:** Option A or B.
- **Regenerating specs repeatedly, or wiring this into a larger tool:**
  Option C.
- **Want both rigor and convenience:** Option C for the JSON-generation
  stages, then ask Claude (any session) to do the final Markdown rendering
  pass from the resulting JSON — rendering is cheap to redo and doesn't
  need agent role separation.
