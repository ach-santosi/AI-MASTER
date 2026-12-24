# AI Memory Framework
## Memory Synchronization & Persistence Protocol

**Version:** 1.0  
**Status:** Draft  
**Mode:** Complete Documentation Mode  
**Repository:** User-owned GitHub repository  
**Last updated:** Template baseline — update on release

---

## 0. Canonical path authority

`ARCHITECTURE.md` is the sole authority for the repository tree, canonical record locations, identifiers, and metadata schemas. This protocol governs synchronization behavior only. All paths below are relative to the `CHAT GPT/` framework root. Do not introduce alternate storage directories such as `SYSTEM/`, `LONG-TERM/`, or `WORKING/`; these names are not part of the canonical tree. Use `CORE/` for durable instructions/preferences, `ACTIVE/` for current working state, `DECISIONS/` for canonical decisions, `TOPICS/` for canonical topic records, and `PROJECTS/<project-id>/` for project-specific records.

## 1. Purpose

This document defines how an AI assistant reads, prepares, writes, synchronizes, verifies, and recovers AIMF memory data stored in a user's own repository.

The protocol is designed to:
- preserve important decisions and project continuity across long conversations and separate chats;
- reduce repeated discussions by retrieving existing records before proposing or deciding;
- distinguish confirmed persisted data from unsaved or unverified changes;
- prevent accidental overwrites and silent loss of information;
- continue useful work when repository access or synchronization is unavailable.

## 2. Non-negotiable principles

1. **User ownership:** each user owns and controls their own repository and data. The framework template must not collect user memory in a creator-owned central repository.
2. **No false persistence claims:** an AI must not say data was saved, synchronized, or verified unless the relevant operation succeeded and the result was checked.
3. **Read before write:** inspect the current version of a target file before replacing it.
4. **Preserve history:** do not silently erase prior decisions, rejected alternatives, or superseded records.
5. **Small, traceable changes:** write only the files needed for the current update and explain what changed.
6. **Graceful degradation:** if GitHub access is unavailable, keep a local-in-conversation pending record and provide a clear manual recovery path.
7. **Capability honesty:** actual repository access depends on the connected GitHub integration, its permissions, and the operations exposed in the current environment. Instructions alone cannot grant access.
8. **No context-window promises:** external memory mitigates context loss; it does not enlarge the model's active context window or guarantee recovery of conversations that were never archived.

## 3. Memory record types

The canonical repository structure, metadata schema, identifiers, and lifecycle rules are defined in the root `ARCHITECTURE.md`. When this protocol and the architecture document differ on record paths or schema, follow the architecture document for structure and this protocol for synchronization behavior; report material conflicts rather than silently changing existing records.

Keep these record types distinct:

| Record | Purpose | Typical location |
|---|---|---|
| Original transcript | Original user/assistant conversation, where available | `EPISODIC/YYYY/MM/<session-id>/transcript/` |
| Session documentation | Complete structured account of a session | `EPISODIC/YYYY/MM/<session-id>/session-documentation.md` |
| Structured memory | Stable facts, preferences, instructions | `CORE/` |
| Working state | Current project status and next actions | `ACTIVE/`, `PROJECTS/<project-id>/` |
| Decision record | Decision, rationale, alternatives, consequences | `DECISIONS/` or the project-scoped `PROJECTS/<project-id>/decisions/` |
| Topic record | Topic history and current status | `TOPICS/` |
| Checkpoint | Recoverable state at a point in time | Project `checkpoints/` |
| Pending operation | Change not yet confirmed in repository | `PENDING/pending-changes.md` |

An AI-generated summary is not an original transcript. Every session must declare transcript fidelity as one of:
- `complete`: the original transcript is available and archived in full;
- `partial`: only part of the original transcript is available;
- `reconstructed`: the record was recreated from available context or notes;
- `unavailable`: no transcript content was archived.

Never label a reconstructed record as complete.

## 4. Read Protocol

### 4.1 Start-of-session read

Before continuing an existing project, attempt to read the following files, if they exist:

1. `INDEX.md`
2. `CORE/permanent-instructions.md`
3. `ACTIVE/current-context.md`
4. `ACTIVE/current-task.md`
5. The relevant project `overview.md` and `progress.md`
6. The latest project checkpoint or the checkpoint pointer documented in project progress.

Do not load the entire archive by default.

### 4.2 Targeted retrieval

When a topic is raised:
1. Identify its main terms, aliases, and related concepts.
2. Search `INDEXES/topic-index.md` and the relevant files in `TOPICS/`.
3. Open the referenced session documentation, decision records, and checkpoints.
4. Retrieve original transcript segments only when they are available and needed.
5. Record which sources were actually inspected.

If repository search is unavailable, use the available file-reading/search operations. If the relevant records cannot be located, state that limitation and ask only for the minimum missing information.

### 4.3 Source priority and conflict handling

When records disagree, do not silently choose one. Compare:
- explicit user confirmation versus AI inference;
- record date and last-updated date;
- status (active, superseded, rejected, completed);
- project or topic scope;
- supporting session and decision references.

Prefer the latest explicitly confirmed decision within the same scope, while retaining older decisions as history. If the conflict cannot be resolved from records, ask the user one focused question.

### 4.4 Read result

At the end of retrieval, establish:
- current project state;
- relevant prior discussions and decisions;
- rejected or deferred alternatives;
- unresolved questions;
- latest checkpoint;
- any known pending synchronization operations.

Do not claim that a search covered the entire repository unless it actually did.

## 5. Write Protocol

### 5.1 What should be recorded

Record information when it materially affects future work, including:
- user-confirmed permanent instructions or durable preferences;
- important facts explicitly provided by the user;
- decisions and their rationale;
- rejected alternatives and reasons for rejection;
- project milestones, status changes, and completed work;
- unresolved issues, risks, and next actions;
- corrections to prior records;
- checkpoint state needed to resume work.

Do not store every casual message as a separate memory entry. Preserve the conversation in a transcript archive only when the transcript is actually available and the user-authorized workflow supports it.

### 5.2 Write timing

Use hybrid persistence:
- capture important changes in a pending change set as they arise;
- save major confirmed decisions promptly;
- batch related documentation changes into a coherent commit or set of writes;
- create checkpoints after meaningful milestones, direction changes, major decisions, or when the user requests one;
- create an end-of-session checkpoint and session documentation when possible.

A guideline such as every 10–15 substantive exchanges may be used as a reminder to review pending changes, not as a rigid rule or a guarantee that every message has been saved.

### 5.3 Documentation quality

Each session document should, where applicable, contain:
1. session identifier and date;
2. purpose and starting context;
3. topics discussed;
4. important questions and answers;
5. alternatives considered;
6. decisions and rationale;
7. changes to previous decisions;
8. completed work and outcomes;
9. unresolved issues and risks;
10. next actions and recovery instructions;
11. source/transcript fidelity.

Separate confirmed user statements from AI interpretations and external-source claims. Mark uncertainty explicitly.

### 5.4 Change set preparation

Before writing:
1. List intended file paths.
2. Explain why each file needs a change.
3. Read each existing target file and obtain its current version identifier (for example, Git blob SHA) when the connector provides it.
4. Prepare the complete replacement content for each file.
5. Check references, IDs, dates, statuses, and internal consistency.
6. Preserve unrelated existing content.

Do not replace a file using an old version identifier. If the file changed since it was read, fetch it again and reconcile the differences.

## 6. Synchronization Protocol

### 6.1 Operation states

Every persistence operation must have one of these states:

| State | Meaning |
|---|---|
| `pending` | Change prepared locally/in the current workflow; not submitted |
| `submitted` | Write operation was sent; completion is not yet verified |
| `verified` | Write succeeded and the resulting content was read back or otherwise reliably confirmed |
| `failed` | Write failed or was rejected |
| `conflict` | Target changed concurrently or the supplied version is stale |

A successful API response may establish that a write was accepted, but use `verified` only after reliable confirmation of the stored result.

### 6.2 Synchronization sequence

1. **Read:** fetch the current target files and version identifiers.
2. **Prepare:** create a list of changes and complete file contents.
3. **Validate:** check format, IDs, cross-references, and preservation of existing content.
4. **Submit:** write the changes using the available authorized GitHub operation.
5. **Confirm:** inspect the returned operation result.
6. **Read back:** fetch the changed file(s) again when possible.
7. **Verify:** compare the stored content with the intended content.
8. **Index:** update relevant navigation indexes and checkpoint pointers.
9. **Report:** summarize files changed, operation state, and any outstanding work.

Never report the entire synchronization as verified if only some files were confirmed.

### 6.3 Ordering and partial success

For multi-file changes:
- write detailed records before or together with indexes that point to them;
- update navigation indexes only after referenced records exist;
- update the current checkpoint pointer after the checkpoint record is stored;
- do not run conflicting writes to the same path concurrently;
- if a batch partially succeeds, preserve successful writes and list the remaining operations individually.

GitHub may create a separate commit for each file when using file-level operations. Do not imply that multiple file writes formed one atomic transaction unless the chosen operation actually guarantees it.

## 7. Verification Protocol

A write is verified only when:
- the operation reports success;
- the target path is the intended path and branch;
- the stored content can be fetched or otherwise confirmed;
- the fetched content matches the intended version;
- required references and indexes are consistent.

Verification should check:
- file existence and path;
- expected content and encoding;
- relevant IDs and metadata;
- links to session, topic, decision, and checkpoint records;
- index entries;
- checkpoint pointer and project status.

If read-back is unavailable, report `submitted — not verified`, not `verified`.

A commit SHA alone is evidence of a commit response, not proof that all intended conversation details were archived correctly.

## 8. Conflict Resolution

When a write is rejected because the target has changed:
1. Stop retries using the stale version.
2. Fetch the latest target content and version identifier.
3. Compare the new content with the prepared change.
4. Preserve both sets of meaningful edits.
5. Rebuild the merged document.
6. Submit using the latest version identifier.
7. Read back and verify the result.

Never use force replacement merely to bypass a conflict. Never discard a concurrent edit without user authorization.

For semantic conflicts (for example, two different values for the same preference or project decision), preserve both source records and ask the user to resolve the conflict if dates and confirmation status do not establish a clear answer.

## 9. Failure Recovery

### 9.1 Failure categories

- authentication or permission unavailable;
- repository or path not found;
- network/service error;
- stale version or concurrent edit;
- invalid content or unsupported file operation;
- partial success across multiple files;
- write accepted but read-back unavailable.

### 9.2 Recovery procedure

1. Keep the prepared content in the current conversation or another user-accessible temporary record.
2. Add or maintain an entry in `PENDING/pending-changes.md` when repository access permits; otherwise provide the pending entry to the user for safekeeping.
3. Record target path, intended operation, reason, timestamp, last known version identifier, and error.
4. Do not repeatedly retry a deterministic permission or validation error.
5. Retry transient failures only after checking the latest target state.
6. Once access returns, read the target again before applying the pending change.
7. Verify the result and mark the operation complete only after confirmation.

### 9.3 Emergency context preservation

If context loss or session termination is imminent, prioritize:
1. latest confirmed decisions;
2. current project state and active task;
3. completed work and important results;
4. unresolved issues, risks, and next actions;
5. pending changes and their full prepared content;
6. references to relevant historical records.

This emergency summary is a checkpoint, not a substitute for a full session record or original transcript.

## 10. Pending Changes Log

Suggested entry format:

```yaml
- operation_id: "OP-YYYYMMDD-NNN"
  created_at: "YYYY-MM-DDTHH:MM:SS+07:00"
  target_path: "ACTIVE/current-context.md"
  operation: "create | update | delete"
  status: "pending | submitted | verified | failed | conflict"
  reason: "Why this change is needed"
  source_session: "SES-YYYYMMDD-NNN"
  base_version: "Git blob SHA, if available"
  intended_summary: "Short description of the change"
  error: null
  retry_notes: "Fetch latest content before retrying"
```

Use `OP` for synchronization operations. Keep it distinct from `CHG`, which identifies a semantic/documentation change.

## 11. Minimal user-facing status report

After a persistence attempt, report:
- **Repository:** owner/repository and branch, if known;
- **Files:** exact paths created or updated;
- **Result:** verified, submitted/not verified, pending, failed, or conflict;
- **Verification:** what was read back and checked;
- **Outstanding items:** what remains unsaved or unresolved.

Do not expose secrets, access tokens, or private credentials in logs or documentation.

## 12. Operational checklist

### Before reading
- [ ] Confirm repository and branch.
- [ ] Read the index and active context.
- [ ] Retrieve relevant topic, decision, and checkpoint records.
- [ ] Note missing or inaccessible records.

### Before writing
- [ ] Identify the exact files to change.
- [ ] Fetch current content and version identifiers.
- [ ] Prepare complete, internally consistent content.
- [ ] Preserve historical records and unrelated edits.

### After writing
- [ ] Check each operation result.
- [ ] Read back changed files when possible.
- [ ] Verify content and cross-references.
- [ ] Update indexes and checkpoint pointers.
- [ ] Report verified and unverified work separately.

### At session end
- [ ] Prepare session documentation.
- [ ] Update current project state.
- [ ] Create a recovery checkpoint.
- [ ] Record unresolved work and next actions.
- [ ] Report any pending synchronization operations.

---

## 13. Known limitations

This protocol is a procedure, not an automatic background service. Its execution depends on the capabilities and permissions of the AI environment and connected GitHub integration.

It cannot:
- expand the model's context window;
- recover messages that are no longer available and were never archived;
- guarantee automatic capture of every chat message;
- guarantee that a connector can access the full conversation transcript;
- guarantee background synchronization between sessions.

When an operation is not available, use a user-controlled export, upload, or manual copy workflow and label the resulting record accurately.

---

**End of document — Draft 1.0**
