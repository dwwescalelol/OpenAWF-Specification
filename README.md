# OpenAWF Specification

Agentic workflows are everywhere, but every tool represents them differently. Each harness and SDK defines its own: what a workflow is, how it is represented, how it is shared. Attempts at collaboration, like the Claude marketplace, stay bound to one tool. This absence of a standard holds back collaboration industry-wide, and within teams, where colleagues cannot readily share and collaborate easily on workflows they build.

The OpenAWF Specification (Open Agentic WorkFlow) defines a standard, tool-agnostic description for agentic workflows. A workflow is an FSM (finite-state machine) of tasks: the flow runs from a start task to a terminal one.

The standard defines an agentic workflow as a single, self-contained document, so anyone can share, render, version, and run it, independent of the tool that made it.

OpenAWF documents are represented in YAML or JSON.

## Releases

Each release is one folder, named after its version:

```
0.1.0/
  spec.md
  runner.md
  schemas/
    workflow.json
    task.json
  examples/
    workflows/
      pr-review.yaml
      feat-dev-small.yaml
    tasks/
      review.md
```

| File | Role | Authority |
| --- | --- | --- |
| `spec.md` | The specification, in prose. | Normative. Source of truth. |
| `runner.md` | What a conformant runner does when it executes a workflow, and what a conformant harness does when it runs an attempt. | Normative. |
| `schemas/workflow.json`, `schemas/task.json` | JSON Schema for each document kind. | Structural validation only. |
| `examples/` | Example documents. Workflow documents in `workflows/`, task documents in `tasks/`. | Illustrative. |

The Markdown is the source of truth. The JSON Schema validates structure; it cannot express every constraint in the specification. Where the two conflict, the specification wins.


## Design

OpenAWF defines every part of a workflow in one file. The tasks, their orchestration, and everything each task depends on are declared in the document itself.

Three principles follow from this:

- **Workflows are whole.** A workflow declares everything it needs; nothing is left to the environment.
- **Tasks are atomic, reusable units.** A task is defined once and usable across many workflows.
- **Tasks and workflows are versioned and signable.** Every task/workflow has an identity, so what an agent produced can be traced to the exact version that produced it.

## License

Apache 2.0. See [LICENSE](LICENSE).
