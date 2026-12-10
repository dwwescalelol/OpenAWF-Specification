# OpenAWF Specification 0.1.0

Status: draft. Breaking changes are expected before 1.0.

The key words MUST, MUST NOT, SHOULD and MAY are to be read as described in BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in all capitals.

This document is normative. The JSON Schema in `schemas/` validates structure only. Where the two conflict, this document wins.

## 1. Terms

- **Workflow.** A document describing an agentic process as a finite-state machine of tasks.
- **Finite-state machine.** A set of states and the transitions between them. Each state of a workflow is a task. The flow starts at one task and moves along transitions until it reaches a terminal task.
- **Task.** One unit of work for an agent: a prompt, the data it takes and returns, and the tools it may use.
- **Transition.** The rule for where the flow goes after a task finishes.
- **Outcome.** A named result a task reports when it finishes, such as `pass` or `fail`, with a JSON Schema for the data it returns. A task with outcomes branches on them.
- **Terminal task.** A task whose transition is `null`. The flow ends after it.
- **Draft.** A document whose `sha` is `null` or absent. A draft MAY change.
- **Sealed document.** A document whose `sha` holds the hash of its content. A sealed document MUST NOT change.
- **sha.** The content hash of a document, prefixed with its algorithm, such as `sha256-<hex>`.
- **Runner.** A program that executes a workflow.
- **Tool.** An operation an agent calls, provided by an MCP server.
- **Artifact.** External state a task creates or changes, such as a commit, a pull request comment, a ticket or a file.

## 2. Common rules

These rules hold for every document kind.

### 2.1 Keys

YAML documents and YAML frontmatter MUST be valid under the YAML 1.2 core schema. A tool MUST reject duplicate keys and MUST expand aliases before processing.

Every key this specification defines is lowercase. A key of more than one word joins its words with hyphens (kebab-case), such as `external-version`.

A document MUST NOT contain fields this specification does not define, except extension keys (section 2.2).

### 2.2 Extensions

An extension key is a member whose name starts with `x-`, of the workflow object, a task, an edge object or a server object in `mcp`. The workflow object, a task, an edge object and a server object in `mcp` MAY carry extension keys. An extension key SHOULD name the runner that reads it, such as `x-claude`, and hold an object of that runner's settings.

A runner MUST ignore extension keys it does not understand. A tool that bundles or seals a document MUST keep its extension keys. Extension keys are part of the hashed content (section 7.2).

### 2.3 Metadata

`metadata` is an object of free keys that describe a workflow or a task. Runners do not use it to execute. These keys have a defined meaning:

| Key | Type | Meaning |
| --- | --- | --- |
| `tags` | list of strings | Labels for search and grouping. |
| `authors` | list of strings | The people or organisations who wrote the document. |
| `icon` | string | A URL or relative path to an image that represents the document. |

Any other key is allowed. `metadata` is part of the hashed content (section 7.2).

### 2.4 Models

A model is written `provider/name`, such as `anthropic/claude-sonnet-5`. The provider is the text before the first `/`. The name is the rest and MAY contain `/`. A tool that converts a model MUST split it on the first `/` only.

`model` is one model, or a non-empty list of distinct models. A list is an ordered fallback chain: a runner uses the first model in the list it can run.

Endpoints, credentials and API settings belong to the runner and go in extension keys (section 2.2).

### 2.5 Effort

`effort` is how much reasoning a model spends on a task: `low`, `medium` or `high`. A task's `effort` overrides the workflow's. A runner maps each value to the nearest setting its provider offers. Provider-specific values, such as `minimal`, `xhigh` or `max`, go in extension keys (section 2.2).

## 3. Workflow documents

### 3.1 Format

A workflow document is a YAML or JSON object. `schemas/workflow.json` validates it.

### 3.2 Fields

| Field | Required | Type | Meaning |
| --- | --- | --- | --- |
| `openawf` | yes | string | The spec version the document is written against. MUST be `0.1.0`. |
| `name` | yes | string | The workflow's name. |
| `summary` | no | string | One line on what the workflow does. |
| `model` | no | string or list of strings | The model every task uses unless the task overrides it (section 2.4). |
| `effort` | no | string | The reasoning effort every task uses unless the task overrides it (section 2.5). |
| `metadata` | no | object | Free keys describing the workflow (section 2.3). |
| `license` | no | string | The workflow's license, as an SPDX license identifier such as `Apache-2.0`. |
| `version` | no | string | The workflow's version, `major.minor.patch`. Required to seal. |
| `sha` | no | string or null | The content hash. `null` in a draft. |
| `external-version` | no | string | A version identifier assigned by an external tool, such as an n8n `versionId`. |
| `source` | no | string | Where the workflow was fetched from. Omitted when it is authored in place. |
| `start` | yes | string | The name of the task the flow begins at. |
| `orchestration` | yes | object | Transitions, keyed by task name (section 3.3). |
| `tasks` | yes | object | Tasks, keyed by name (section 3.4). |
| `mcp` | no | object | MCP servers, keyed by name (section 5). |
| `artifacts` | no | object of strings | Artifacts tasks and tools may use, each with where its tag goes (section 4.6). |

### 3.3 Orchestration

Each key of `orchestration` names a task. Its value is the transition out of that task, in one of three forms:

- `null`: the task is terminal.
- An edge: an unconditional transition to one task.
- A branch: an object mapping each outcome to an edge.

An edge is a task name, or an object:

| Field | Required | Meaning |
| --- | --- | --- |
| `task` | yes | The task the edge leads to. |
| `retries` | no | Attempts after the first failure before the task fails hard. `null`, the default, retries without limit. `0` allows one attempt. |
| `session` | no | `fresh`, the default, starts the task in a new agent session. `resume` continues the target task's own previous session, with the new input as the next message. On the task's first run, `resume` starts a fresh session. |

A branch MUST NOT use `task` as an outcome name, because `task` marks an edge object.

### 3.4 Tasks and references

Each entry of `tasks` is an inline task or a reference. An inline task has the task fields (section 4.2) and no `openawf`.

A reference is a task entry of the form `{ "$ref": <string> }`. It points at a task document. Its string is one of:

- A path. A relative path resolves against the workflow's own directory.
- An id pinned to a version: `[<namespace>#]<id>@<version>`. This version does not define how a namespace resolves to a location. A tool that supports pinned ids defines its own resolution.

Bundling replaces each reference with the task it points at and records the reference in the task's `source`. Orchestration keys and edges name tasks by their key in `tasks`, never by reference.

A sealed workflow MUST NOT contain references.

## 4. Task documents

### 4.1 Format

A task document is a Markdown file. It opens with YAML frontmatter between `---` lines. The frontmatter holds every task field except `body`, plus `openawf` and any extension keys. The Markdown after the frontmatter is the body. The frontmatter MUST NOT contain `body`. `schemas/task.json` validates a task document, with its frontmatter and body as one object and the body under `body`.

### 4.2 Fields

| Field | Required | Meaning |
| --- | --- | --- |
| `body` | yes | The request for this step, in Markdown, written for any agent. |
| `system` | no | Standing instructions for the agent, in Markdown. |
| `summary` | no | One line on what the task does. |
| `input` | no | A JSON Schema the data passed to the task MUST satisfy (section 4.5). |
| `output` | no | The task's result: one JSON Schema, or the outcomes the task may report (section 4.5). |
| `artifacts` | no | The artifacts the task's session creates, each with where its tag goes or `true` (section 4.6). |
| `model` | no | Overrides the workflow's `model` (section 2.4). |
| `effort` | no | Overrides the workflow's `effort` (section 2.5). |
| `max-turns` | no | The most turns one attempt at the task may take (section 4.4). |
| `timeout` | no | The longest one attempt at the task may run, in milliseconds (section 4.4). |
| `metadata` | no | Free keys describing the task (section 2.3). |
| `license` | no | The task's license, as an SPDX license identifier such as `Apache-2.0`. |
| `uses` | no | The servers in `mcp` the task calls, and qualified tool names from them (section 5.3). |
| `version` | no | The task's version, `major.minor.patch`. |
| `sha` | no | The task's content hash. |
| `external-version` | no | A version identifier assigned by an external tool. |
| `source` | no | Where the task was fetched from. A bundled reference records itself here. |

`system` holds the instructions that hold for the whole task, such as the agent's role and rules. `body` holds what the task asks the agent to do. A runner SHOULD pass `system` as the system prompt and `body` as the first user message. A tool that converts a task to a format with a single prompt field MUST write `body` alone when `system` is absent. When `system` is present, it MUST write `system` with trailing line breaks removed, then two line breaks, then `body`.

### 4.3 Prompt parameters

A field is a key of the top-level `properties` of a task's `input`. A prompt parameter is a reference in `body` or `system` to a field. It is `{{`, zero or more spaces, the field's name, zero or more spaces, then `}}`, such as `{{issue}}` or `{{ issue }}`. A space is U+0020 only.

A tool reads `body` and `system` left to right in one pass, including inside code spans and fenced code blocks. Prompt parameters do not nest. In `{{{issue}}}`, the outer `{` and `}` are literal text and `{{issue}}` is the prompt parameter.

A runner MUST replace each prompt parameter with the field's value before it passes the text to the agent. A string value is inserted as written. Any other value is inserted as its JSON serialization. A field absent from the data is inserted as an empty string. Substitution is plain text, with no conditionals, loops or expressions. A runner MUST NOT substitute inside an inserted value.

`\{{` is a literal `{{` for every tool. `\\{{` is a literal `\` followed by `{{`, which starts a prompt parameter.

The order of the fields as written in `input` is the order of the task's arguments. A tool that converts a task to a format with positional arguments MUST use that order.

### 4.4 Limits

A turn is one model response, with the tool calls it makes. `max-turns` is a positive integer that caps the turns of one attempt at the task. `timeout` is a positive integer that caps the time of one attempt, in milliseconds. An attempt that reaches a limit fails. Each attempt starts with fresh limits. A task's `timeout` is separate from a server's `timeout` (section 5.1), which caps one tool call.

### 4.5 Results

`output` takes one of two forms. A JSON Schema declares a single result. An object with the one member `outcomes` declares the outcomes the task may report. `outcomes` maps each outcome name to the JSON Schema of the data that outcome returns. An `output` with an `outcomes` member MUST NOT have any other member. A task has outcomes when its `output` has the `outcomes` member. An absent `input` or `output` is the empty schema `{}`, which accepts any value.

A task's result is a JSON object. A task with outcomes reports exactly one of them. Its result has a member `outcome` that names the outcome, and the rest of the result MUST satisfy that outcome's schema. The result of a task without outcomes MUST satisfy `output`. An outcome's schema MUST NOT declare a property named `outcome`.

The result, with its `outcome` member removed when present, is the input data of the task the transition leads to.

The result schema of a transition is the schema of its outcome for a branch, and `output` for an edge. The result schema MUST list in its top-level `required` every property that the target task's `input` lists in its top-level `required`. When both schemas give such a property a `type` in their top-level `properties`, the types MUST be equal.

An attempt fails when its result names no declared outcome, when it does not satisfy its schema, or when it reaches a limit (section 4.4). Reporting a declared outcome is not a failure. Each failed attempt counts against the `retries` of the edge into the task.

A runner chooses how it obtains the result. It MAY append the outcomes and their schemas to the body as instructions, or use a structured-output feature of the agent.

### 4.6 Artifacts

An artifact is external state a task creates or changes, such as a commit, a pull request comment or a ticket. A tag is the text that names the workflow and task that created an artifact. A placement is Markdown that tells the agent where on the artifact to put the tag.

A workflow's `artifacts` declares artifacts, mapping each name to its placement. A declaration creates nothing on its own. A task or a tool uses it.

A task's `artifacts` declares what its session creates, through its tools or the runner's own operations. It maps each artifact's name to a placement, or to `true`. A placement declares the artifact for the task. `true` uses the workflow's artifact of that name, with the workflow's placement.

A server's `artifacts` declares what calls to its tools create. It maps a tool name, without the server prefix, to an object of the same form as a task's `artifacts`.

A task's artifacts are its own `artifacts` and the artifacts of every tool its `uses` grants. A server name in `uses` grants every tool the server allows. When two of these give the same artifact name, the task's placement applies over a tool's, and a tool's over the workflow's.

A tag is four lines:

```
Awf-Workflow: <workflow>@<version>
Awf-Workflow-Sha: <sha>
Awf-Task: <task>
Awf-Run: <run>
```

`<workflow>` is the workflow's `name`. `<version>` is its `version`. `<sha>` is its `sha`. `<task>` is the task's key in `tasks`. `<run>` is an identifier the runner assigns to one execution of the workflow. Each line is a valid git trailer.

A runner MUST give the agent of a task with artifacts the task's tag and the placement of each of its artifacts. It MAY append them to the body as instructions.

## 5. MCP servers

`mcp` declares every MCP server the workflow's tasks call, keyed by server name. A server name MUST NOT contain `/`. A workflow lists every server its tasks call, so a reader sees what the workflow needs to run before running it.

### 5.1 Server fields

| Field | Required | Type | Meaning |
| --- | --- | --- | --- |
| `type` | yes | string | `stdio`, `http` or `sse`. `http` is Streamable HTTP. MCP has deprecated `sse` in favour of Streamable HTTP. |
| `command` | for `stdio` without `package` | string | The executable that starts the server. |
| `package` | for `stdio` without `command` | object | A published package that provides the server (section 5.6). |
| `args` | no | list of strings | Arguments passed to the server. |
| `env` | no | object of strings | Environment variables added to the runner's environment for the server process. They override variables of the same name. |
| `url` | for `http` and `sse` | string | The server's endpoint. |
| `headers` | no | object of strings | HTTP headers sent with every request. |
| `oauth` | no | object | OAuth client settings (section 5.2). |
| `allow` | no | list of strings, or `"*"` | The tools the workflow may call. `"*"`, the default, allows every tool the server offers. |
| `deny` | no | list of strings | The tools the workflow MUST NOT call. Every other tool is allowed. |
| `timeout` | no | integer | The longest one tool call may run, in milliseconds. |
| `artifacts` | no | object | The artifacts calls to each tool create, keyed by tool name (section 4.6). |

A server MUST NOT have both `allow` and `deny`. `allow` MUST NOT be an empty list. An entry in `allow` or `deny` is a tool name without the server prefix. A `stdio` server MUST have exactly one of `command` and `package`, and MUST NOT have `url`, `headers` or `oauth`. An `http` or `sse` server MUST have `url` and MUST NOT have `command`, `package`, `args` or `env`.

A runner MUST NOT let a task call a tool that `allow` leaves out or `deny` lists.

### 5.2 OAuth

`oauth` configures the OAuth client a runner uses to authorize against an `http` or `sse` server. The runner performs the OAuth authorization and stores the tokens.

| Field | Type | Meaning |
| --- | --- | --- |
| `client-id` | string | The client ID registered with the authorization server. |
| `scopes` | list of strings | The scopes to request. |
| `callback-port` | integer | The local port of the redirect URI `http://localhost:<port>/callback`. |
| `metadata-url` | string | The authorization server's metadata URL. The runner uses it instead of discovering the metadata. |

`client-id` MAY be omitted when the authorization server supports dynamic client registration.

### 5.3 Qualified tool names

A tool is written `<server>/<tool>`, such as `github/get_pull_request`. The server is the text before the first `/`. The tool is the rest.

A task's `uses` lists server names and qualified tool names. A server name grants the task every tool the server allows. A qualified tool name grants that one tool. A runner SHOULD expose to each task only the tools its `uses` grants.

A runner's own operations, such as its shell or file editor, are not tools in the sense of section 1, and `uses` does not govern them. These operations and the runner's permission modes belong to the runner. A task that needs them names them in an extension key (section 2.2). A task that needs the same operation on every runner gets it as a tool from an MCP server in `uses`.

### 5.4 Credentials

A string in `args`, `env` or `headers` MAY contain a placeholder `${NAME}` for an environment variable of the runner, where `NAME` matches `[A-Za-z_][A-Za-z0-9_]*`. The runner MUST replace each placeholder with the variable's value before it starts or connects to the server. A runner that has no value for a placeholder's variable MUST NOT start or connect to the server and MUST report the variable's name.

A document MUST NOT contain a credential's value. Tokens and keys reach a server only through placeholders.

### 5.5 Runner settings

The working directory, startup and reconnect behaviour, tool loading, header-generating commands and on/off switches belong to the runner. They go in extension keys on the server object (section 2.2). Tool-contract pinning is not defined in this version.

### 5.6 Packages

`package` names a published package that provides a `stdio` server. Its fields follow a `packages` entry of the MCP Registry's `server.json`, with four of the registry's types. The runner installs the package and starts its server. `args` holds the arguments passed to the server. Arguments for the runtime that starts it, such as `docker` mount flags, go in extension keys (section 2.2).

| Field | Required | Type | Meaning |
| --- | --- | --- | --- |
| `registry-type` | yes | string | `npm`, `pypi`, `oci` or `mcpb`. |
| `identifier` | yes | string | The package name, the image name for `oci`, or the bundle's URL for `mcpb`. |
| `version` | yes | string | The package version, or the image tag for `oci`. |
| `file-sha256` | for `mcpb` | string | The SHA-256 of the bundle file, in lowercase hex. |

`version` MUST be an exact version and MUST NOT be a range or `latest`. `identifier` never carries the version. For `oci`, the image reference is `identifier`, then `:`, then `version`.

## 6. Validation

A conformant validator runs three passes in order: structure against the JSON Schema, then the graph, then the hash. It MUST report every error below and MUST NOT accept a document with an error.

### 6.1 Errors

- `start` does not name a task in `tasks`.
- An edge names a task not in `tasks`.
- A task has no orchestration key, or an orchestration key names no task.
- A task with outcomes has a plain edge or `null` instead of a branch.
- A branch names an outcome the task does not declare.
- A branch has no edge for one of the task's outcomes.
- A branch is given for a task with no outcomes.
- An `output` with an `outcomes` member has another member, or an outcome's schema declares a property named `outcome`.
- The result schema of a transition does not require a property that the target's `input` requires, or gives it a different `type` (section 4.5).
- No task is terminal.
- A task reachable from `start` has no path to a terminal task.
- A server name in `uses` is not in `mcp`, a qualified tool name in `uses` has a server part not in `mcp`, or a qualified tool name names a tool that its server's `allow` leaves out or its `deny` lists.
- A prompt parameter names a field that is not a key of the top-level `properties` of the task's `input`, or the task has no `input`.
- A server has both `allow` and `deny`.
- A `stdio` server has neither or both of `command` and `package`, or an `http` or `sse` server has no `url`.
- An `mcpb` package has no `file-sha256`, or a package `version` is `latest`.
- A server carries a field its `type` does not take (section 5.1).
- A task's or a server's `artifacts` maps a name to `true` and the workflow's `artifacts` has no such name.
- A key of a server's `artifacts` names a tool that the server's `allow` leaves out or its `deny` lists.
- A non-null `sha` does not match the document's content (section 7).
- A reference does not resolve, or its target does not validate.

### 6.2 Warnings

- A task is not reachable from `start`.
- An artifact in the workflow's `artifacts` is used by no task or tool.

A validator MAY offer a mode that treats warnings as errors.

## 7. Sealing

Sealing fixes a document's content and gives it an identity.

### 7.1 Procedure

To seal a workflow, a tool MUST:

1. Require a `version`.
2. Require every referenced task to be sealed.
3. Bundle the document (section 3.4).
4. Compute the sha (section 7.2) and write it to `sha`.

### 7.2 Hash

The sha is computed over a canonical form:

1. Take the bundled document as a JSON value.
2. Omit optional members this specification defines when they are null, empty strings, empty arrays or empty objects. The values of `input` and `output` are kept exactly as written. Values inside `metadata` and values of extension keys are kept exactly as written, including null and empty values. An empty `metadata` object is itself omitted.
3. Write an edge with no `retries`, no `session` and no extension keys as its task name string.
4. Remove the top-level `sha` and `version`. The `sha` and `version` of inline tasks stay in the hashed content.
5. Serialize with the JSON Canonicalization Scheme, RFC 8785.
6. Hash the bytes with SHA-256 and write `sha256-` followed by the lowercase hex digest.

Defaults are not filled in or removed. An edge with `session: fresh` and an edge with no `session` mean the same thing but hash differently, as do `allow: "*"` and an omitted `allow`. Authors who need equal shas write equal documents.

A task document hashes the same way, with its frontmatter and body as one object. An inline task's `sha` is the hash of that task as a task document carrying the workflow's `openawf`, with `source` removed when the task was bundled.

Validators MUST accept `sha256-`, `sha384-` and `sha512-` prefixes and MUST recompute the hash with the named algorithm.

### 7.3 Identity

The version is a label and is excluded from the hash. `external-version` records an identifier from another tool. It does not replace `version` or `sha`, and it is part of the hashed content. Two versions with identical content share a sha. A document with `sha: null` has no identity.

## 8. Versioning

Versions are `major.minor.patch`. A workflow pins each referenced task to an exact version. There are no version ranges. A sealed version never changes. A change is a new draft sealed at a newer version.

## 9. Execution

This version does not define execution. A runner that executes a 0.1.0 workflow SHOULD start at `start`, follow transitions as section 3.3 defines, and stop after a terminal task. The following are not yet specified and are planned for a later version:

- When a runner moves to the next model in a fallback list.
- How tools from `uses` are bound to the agent.

## 10. Conformance

- A conformant validator implements section 6.
- A conformant sealer implements section 7. Two conformant sealers MUST produce the same sha for the same document.
- Runner conformance is work in progress. A later draft of this version defines it.
