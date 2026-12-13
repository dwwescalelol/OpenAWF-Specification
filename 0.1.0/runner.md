# OpenAWF Runner 0.1.0

Status: draft. Breaking changes are expected before 1.0.

The key words MUST, MUST NOT, SHOULD and MAY are to be read as described in BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in all capitals.

This document defines what a conformant runner does when it executes a workflow written against OpenAWF 0.1.0, and what a conformant harness does when it runs one attempt for a runner. Section references of the form "spec section N" point at `spec.md`.

## 1. Terms

- **Run.** One execution of a workflow, from its first task to its end.
- **Run id.** An identifier the runner assigns to one run. It is the `<run>` of an artifact tag (spec section 4.6).
- **Attempt.** One execution of one task within a run, from its prompt to its result or its failure.
- **Harness.** A program that runs the agent of one attempt. It calls the model, runs the agent's tool calls, and returns the attempt's result. Claude Code and a loop that calls a provider's API directly are harnesses.
- **Session.** The conversation of one task's agent: its messages and tool calls. A harness identifies a session by a session id.
- **Event.** A record the runner emits about the run as it happens.

## 2. Scope

A runner executes a sealed workflow. It MUST NOT execute a draft. It MUST validate the workflow (spec section 6) before it starts a run, and MUST NOT start a run of a workflow with an error.

A runner owns the run. It walks the workflow, starts and ends each attempt, checks each result, keeps each task's session id, and emits events. It hands each attempt to a harness. A runner MUST use only conformant harnesses (section 14).

A harness owns the agent of one attempt. It does not choose the next task and does not check a result against the document.

Where `spec.md` requires a runner to act on an agent, its tools or their servers, such as exposing tools, obtaining a result or performing OAuth authorization (spec section 5.2), the runner meets the requirement through its harness.

## 3. Preflight

A runner checks that it can execute the whole workflow before it starts the first task. It MUST NOT start a run that fails a check, and MUST report every check that fails.

### 3.1 Models

A task's model chain is the task's `model`, or the workflow's `model` when the task has none. A model is runnable when the runner has a harness that serves the model's provider and the credentials that harness needs.

For each task reachable from `start`, the runner resolves the first runnable model in the task's chain and the harness that serves it. That model and harness run every attempt of the task. A task whose chain has no runnable model fails the check. A task with no model chain uses a model the runner chooses, and fails the check when the runner has none.

### 3.2 Servers

For each server named by a task reachable from `start`, the runner MUST resolve every credential placeholder (spec section 5.4). A placeholder whose variable has no value fails the check and is reported by the variable's name.

A server that the task's harness cannot connect to fails the check. An `oauth` server on a harness that does not perform OAuth authorization is one such server.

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

An attempt fails for any cause spec section 4.5 gives: its result names no declared outcome, its result does not satisfy its schema, or it reaches a limit. An attempt also fails when its harness fails, such as on a provider error the harness does not recover from.

A failed attempt counts against the `retries` of the edge into the task. The `start` task has no edge into it and gets one attempt. While retries remain, the runner starts a new attempt of the same task with the same input. When the retries are spent, the run fails.

Failure is an exit of every task that no edge declares. A run that fails ends at the failed task. It does not follow any transition.

## 6. Limits

A limit belongs to one scope. Each scope bounds what happens inside it:

| Scope | Limit | Bounds | Enforced by |
| --- | --- | --- | --- |
| Task | `max-turns` | One attempt (spec section 4.4). | Harness |
| Task | `timeout` | One attempt (spec section 4.4). | Runner |
| Edge | `retries` | The attempts of the task the edge leads to (spec section 3.3). | Runner |
| Server | `timeout` | One call to one of the server's tools (spec section 5.1). | Harness |

Every limit the document sets MUST be enforced by the party the table names. The runner enforces a task's `timeout` by ending the attempt. A tool call that reaches its server's `timeout` returns an error to the agent. It does not fail the attempt on its own.

A runner MAY enforce limits of its own, such as a cap on a run's total time, tokens or cost. A runner limit is a runner setting and never part of the document. A run that reaches a runner limit fails.

## 7. Tools

A runner MUST give each attempt's harness exactly the tools its task's `uses` grants (spec section 5.3), and no other MCP tools. It gives each server with its placeholders resolved, and the tools of that server the task is granted, minus those the server's `allow` leaves out or its `deny` lists.

A harness MUST expose to the agent exactly the tools it is given. It MAY rename a tool to fit a provider's rules for tool names. It maps each call back to the qualified name before it checks the call.

A harness MUST check every tool call before it sends the call to the server. A call to a tool the harness was not given is refused and returns an error to the agent.

The harness calls MCP servers itself. The runner observes every tool call through the harness's reports (section 14.3) and emits each as an event (section 13).

A harness's own operations, such as a shell or a file editor, are the runner's own operations of spec section 5.3.

## 8. Prompts

A runner builds the agent's prompt from the task and gives it to the harness:

1. Replace the prompt parameters of `system` and `body` (spec section 4.3).
2. Pass `system` as the system prompt and `body` as the first user message.
3. Give the harness the task's input data.
4. Give the harness the task's artifact instructions (section 10).
5. Give the harness the task's outcomes, or its `output` when it has none (section 9).

A harness MAY add its own instructions to the prompt, such as how to report a result.

## 9. Results

A harness chooses how it obtains a result from the agent (spec section 4.5), such as a structured-output feature or a tool per outcome. It returns the result in the form spec section 4.5 defines. A harness that wraps the result in a form a provider accepts, such as an object with one member per outcome, MUST convert the wrapped result back before it returns it.

The runner MUST check each result itself against the task's outcomes or `output` before it follows a transition. A harness's own schema check does not replace the runner's.

## 10. Artifacts

For a task with artifacts (spec section 4.6), a runner MUST give the harness the task's tag and the placement of each of its artifacts as instructions in the prompt. The tag carries the run id.

The agent writes the tag. A runner does not verify that an artifact carries it.

## 11. Sessions

An edge with `session: fresh`, or no `session`, starts the target task in a new agent session. An edge with `session: resume` continues the target task's own previous session in this run, with the new input as the next user message. On the task's first attempt in the run, `resume` starts a new session.

A retry starts a new session unless the edge into the task has `session: resume`.

The harness returns a session id with each attempt. The runner keeps the last session id of each task. To resume a session, the runner gives that session id to the harness with the attempt.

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
- Each tool call the harness reports, with the task, the attempt number, the qualified tool name and how the call ended.
- Each attempt's success, with the task, the outcome when the task has outcomes, and the result data.
- Each attempt's failure, with the task and the cause.

A runner SHOULD add to each attempt event its duration, and the token usage and cost its harness reports.

The serialization of events and where they go are runner settings. A runner MAY write them to a file, a stream or a store.

## 14. Harnesses

A harness serves one or more providers. A conformant harness meets every requirement of this section.

### 14.1 Attempt

For each attempt, the runner gives the harness:

- The model (section 3.1) and the task's `effort` (spec section 2.5).
- The system prompt and the first user message (section 8).
- The task's outcomes and their schemas, or its `output` when it has none (section 9).
- The servers and tools the task is granted (section 7).
- The task's `max-turns`.
- The session id to resume, or none (section 11).

### 14.2 Duties

A harness MUST run the agent on the model it is given, and map `effort` to the nearest setting the provider offers (spec section 2.5).

A harness MUST expose and check tools as section 7 defines, and enforce `max-turns` and each server's `timeout` (section 6). An agent that reaches `max-turns` without reporting a result fails the attempt.

A harness MUST NOT wait for user input or approval. A call it would ask a user to approve is refused and returns an error to the agent.

A harness MUST stop the agent when the runner ends the attempt.

### 14.3 Reports

A harness MUST report each tool call to the runner as it ends. A report holds the qualified tool name, the arguments, and how the call ended: refused, failed, or returned with its content.

A harness MAY report each model turn and message.

### 14.4 Return

When an attempt ends, the harness returns to the runner:

- The result, in the form spec section 4.5 defines, or the cause of the failure.
- The session id.
- The number of turns, and the token usage and cost when the provider reports them.

## 15. Not yet defined

- Workflows run as tasks of other workflows.
- Limits that a workflow declares at workflow scope.
- Provenance stamps on MCP tool calls.
- How a harness obtains an OAuth token in an unattended run.
