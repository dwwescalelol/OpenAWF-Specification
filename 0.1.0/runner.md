# OpenAWF Runner 0.1.0

Status: draft. Breaking changes are expected before 1.0.

The key words MUST, MUST NOT, SHOULD and MAY are to be read as described in BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in all capitals.

This document defines what a conformant runner does when it executes a workflow written against OpenAWF 0.1.0. Section references of the form "spec section N" point at `spec.md`.

## 1. Terms

- **Run.** One execution of a workflow, from its first task to its end.
- **Run id.** An identifier the runner assigns to one run. It is the `<run>` of an artifact tag (spec section 4.6).
- **Attempt.** One execution of one task within a run, from its prompt to its result or its failure.
- **Backend.** The part of a runner that drives a model from one provider.
- **Event.** A record the runner emits about the run as it happens.

## 2. Scope

A runner executes a sealed workflow. It MUST NOT execute a draft. It MUST validate the workflow (spec section 6) before it starts a run, and MUST NOT start a run of a workflow with an error.

A runner owns the agent of every task. It starts the agent, gives it its prompt and tools, enforces its limits, and ends it.

## 3. Preflight

A runner checks that it can execute the whole workflow before it starts the first task. It MUST NOT start a run that fails a check, and MUST report every check that fails.

### 3.1 Models

A task's model chain is the task's `model`, or the workflow's `model` when the task has none. A model is runnable when the runner has a backend for its provider and the credentials that backend needs.

For each task reachable from `start`, the runner resolves the first runnable model in the task's chain. That model runs every attempt of the task. A task whose chain has no runnable model fails the check. A task with no model chain uses a model the runner chooses, and fails the check when the runner has none.

### 3.2 Servers

For each server named by a task reachable from `start`, the runner MUST resolve every credential placeholder (spec section 5.4). A placeholder whose variable has no value fails the check and is reported by the variable's name.

### 3.3 Input

The run's input is a JSON value. It MUST satisfy the `input` of the `start` task. An input that does not fails the check.

## 4. Traversal

A run starts at `start` with the run's input as that task's input.

After an attempt succeeds, the runner follows the transition of the task (spec section 3.3):

- `null`: the run completes.
- An edge: the edge's task runs next.
- A branch: the edge of the reported outcome is followed.

The result of the attempt, with its `outcome` member removed, is the input of the next task (spec section 4.5).

## 5. Attempts and failure

An attempt fails for any cause spec section 4.5 gives: its result names no declared outcome, its result does not satisfy its schema, or it reaches a limit. An attempt also fails when its backend fails, such as a provider error the backend does not recover from.

A failed attempt counts against the `retries` of the edge into the task. The `start` task has no edge into it and gets one attempt. While retries remain, the runner starts a new attempt of the same task with the same input. When the retries are spent, the run fails.

Failure is an exit of every task that no edge declares. A run that fails ends at the failed task. It does not follow any transition.

## 6. Limits

A limit belongs to one scope. Each scope bounds what happens inside it:

| Scope | Limit | Bounds |
| --- | --- | --- |
| Task | `max-turns`, `timeout` | One attempt (spec section 4.4). |
| Edge | `retries` | The attempts of the task the edge leads to (spec section 3.3). |
| Server | `timeout` | One call to one of the server's tools (spec section 5.1). |

A runner MUST enforce every limit the document sets. A tool call that reaches its server's `timeout` returns an error to the agent. It does not fail the attempt on its own.

A runner MAY enforce limits of its own, such as a cap on a run's total time, tokens or cost. A runner limit is a runner setting and never part of the document. A run that reaches a runner limit fails.

## 7. Tools

A runner MUST expose to each task exactly the tools its `uses` grants (spec section 5.3), and no other MCP tools. A runner MAY rename a tool to fit a provider's rules for tool names. It maps each call back to the qualified name before it checks the call.

A runner MUST check every tool call before it sends the call to the server. A call to a tool the task's `uses` does not grant, that the server's `allow` leaves out, or that its `deny` lists, is refused and returns an error to the agent.

The runner's own operations, such as a shell or a file editor, follow spec section 5.3.

## 8. Prompts

A runner builds the agent's prompt from the task:

1. Replace the prompt parameters of `system` and `body` (spec section 4.3).
2. Pass `system` as the system prompt and `body` as the first user message.
3. Give the agent the task's input data.
4. Give the agent the task's artifact instructions (section 10).
5. Obtain the result (section 9).

## 9. Results

A runner chooses how it obtains a result (spec section 4.5). Whatever it chooses, it MUST check the result itself against the task's outcomes or `output` before it follows a transition. A backend's own schema check does not replace the runner's.

A runner that uses a structured-output feature MAY wrap the result schema in a form the provider accepts, such as an object with one member per outcome. It MUST convert the wrapped result back to the result form of spec section 4.5 before it checks it.

## 10. Artifacts

For a task with artifacts (spec section 4.6), a runner MUST give the agent the task's tag and the placement of each of its artifacts as instructions in the prompt. The tag carries the run id.

The agent writes the tag. A runner does not verify that an artifact carries it.

## 11. Sessions

An edge with `session: fresh`, or no `session`, starts the target task in a new agent session. An edge with `session: resume` continues the target task's own previous session in this run, with the new input as the next user message. On the task's first attempt in the run, `resume` starts a new session.

A retry starts a new session unless the edge into the task has `session: resume`.

## 12. Run states

A run is in one state at a time:

| State | Meaning |
| --- | --- |
| `running` | The run has started and has not ended. A run waiting on a model or a tool call is `running`. |
| `completed` | The run ended after a terminal task. |
| `failed` | The run ended before a terminal task: a task spent its retries, the run reached a runner limit, or the runner stopped it. |

A runner MUST use these three states. It MAY define more.

## 13. Events

A runner MUST emit events live, as each happens. It MUST emit:

- Each change of the run's state, with the run id.
- Each attempt's start, with the task and the attempt number.
- Each attempt's success, with the task, the outcome when the task has outcomes, and the result data.
- Each attempt's failure, with the task and the cause.

A runner SHOULD add to each attempt event its duration, and the token usage and cost its backend reports.

The serialization of events and where they go are runner settings. A runner MAY write them to a file, a stream or a store.

## 14. Not yet defined

- Workflows run as tasks of other workflows.
- Limits that a workflow declares at workflow scope.
- Provenance stamps on MCP tool calls.
