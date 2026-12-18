# Week 3 Writeup — Inside a Coding Agent

**Name:** TODO
**Gemini CLI version (`gemini --version`):** TODO
**OS / shell:** TODO (e.g. macOS + zsh, Windows + Git Bash)
**Model(s) seen in trace:** TODO
**Session commit:** `TODO-sha`

> Evidence tags: `[OBSERVED]` = cite a timeline line, call number, or diff hunk.
> `[INFERRED]` = say what you're reasoning from.

---

## Part I — Session

**Narrative (one paragraph):** TODO

| Metric | Value |
|---|---|
| User prompts | TODO |
| Model calls | TODO |
| Tool calls (failed) | TODO (TODO) |
| Final `pytest` result | TODO |
| Did you step in? When / what? | TODO |

---

## Part II — System prompt annotation

### Outline
1. TODO — label
2. TODO — label
3. …

### Annotations (≥6)
#### Section: TODO (tone and verbosity)
> quote
- **Behavior it produces:** TODO
- **Failure it prevents:** TODO

#### Section: TODO (when not to act / confirm)
> quote
- **Behavior it produces:** TODO
- **Failure it prevents:** TODO

#### Section: TODO (workflow)
> quote
- **Behavior it produces:** TODO
- **Failure it prevents:** TODO

#### Section: TODO (tool usage)
> quote
- **Behavior it produces:** TODO
- **Failure it prevents:** TODO

#### Section: TODO
> quote
- **Behavior it produces:** TODO
- **Failure it prevents:** TODO

#### Section: TODO
> quote
- **Behavior it produces:** TODO
- **Failure it prevents:** TODO

### Context injection (`GEMINI.md`)
TODO — where it enters, with evidence.

---

## Part III — Tool design

### Inventory
| Category | Tools | Used in session (count) |
|---|---|---|
| File | TODO | TODO |
| Search | TODO | TODO |
| Shell | TODO | TODO |
| Web | TODO | TODO |
| Memory / other | TODO | TODO |

### File editing with `replace`

The pinned `replace` declaration requires the string fields `file_path`,
`instruction`, `old_string`, and `new_string`. The file path identifies
the target, the instruction explains the change's intent, the old string
anchors the edit to existing content, and the new string supplies the
replacement. Its optional Boolean `allow_multiple` changes the default
single-match behavior. The description's instruction to supply exact
replacement text prevents placeholders from being written into the file.
Exact matching checks that the surrounding code still matches the model's
view and limits the amount of file content a localized edit must rewrite.
[Gemini 3 tool declaration](https://github.com/google-gemini/gemini-cli/blob/v0.64.0/packages/core/src/tools/definitions/model-family-sets/gemini-3.ts#L356)
· [Edit implementation](https://github.com/google-gemini/gemini-cli/blob/v0.64.0/packages/core/src/tools/edit.ts)

The instruction “Do not use omission placeholders” stops a model from replacing existing code with a literal ellipsis. A text match also remains useful if earlier lines move. The edit operation leaves unrelated parts of the file alone.

### Command execution with `run_shell_command`

The shell declaration requires a string `command`. Optional `description`
shows the operator its intent, `dir_path` sets the working directory,
`is_background` requests a background process, and integer `delay_ms`
sets the startup wait for such a process. With tool sandboxing enabled,
the declaration adds `additional_permissions` for a scoped permission
request. The interactive shell description points callers to the explicit
background option to prevent waiting on a long-running command or losing
track of the subprocess. A successful shell call reports process output,
which the model must interpret before claiming the command had its intended
effect.
[Parameter names](https://github.com/google-gemini/gemini-cli/blob/v0.64.0/packages/core/src/tools/definitions/base-declarations.ts)
· [Shell declaration](https://github.com/google-gemini/gemini-cli/blob/v0.64.0/packages/core/src/tools/definitions/dynamic-declaration-helpers.ts#L85)

The guidance “Always disable terminal pagination” addresses the risk of waiting for input during an automated run. A background command can start successfully while the application is still getting ready. Checking its result requires a separate observation.

### Per-model tool descriptions

The legacy `replace` description explicitly asks for a read before editing,
gives a minimum context length, and supplies examples of useful
instructions. The Gemini 3 version keeps exact matching and meaningful
surrounding context while using fewer repeated instructions. One plausible
reason is to spend fewer prompt tokens on constraints the newer model can
follow from a shorter description. This explanation is an inference from
the source.
[Legacy tool declaration](https://github.com/google-gemini/gemini-cli/blob/v0.64.0/packages/core/src/tools/definitions/model-family-sets/default-legacy.ts#L349)


### Session evidence for edits

Pending the recorded session. Cite the call number of an edit or explain which other operation the session used.

## Part IV — Behavioral analysis

### 1. The loop
```
TODO: call#1 → tool → call#2 → …
```
What ended it: TODO

### 2. Context growth
TODO — chart or table, then explanation (growth and caching).

### 3. Planning
TODO

### 4. Error recovery
> quoted failure
TODO — what happened next and whether it was good.

### 5. The tests
TODO — any edits to existing tests, quoted diff, allowed by TASK.md?

### 6. Models
TODO
