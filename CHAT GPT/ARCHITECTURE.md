# AI Memory Framework — Architecture & Data Schema

**Version:** 1.0  
**Status:** Draft — canonical design proposal  
**Effective branch:** `main`  
**Design mode:** Complete Documentation Mode  
**Timezone convention:** ISO 8601 timestamps with explicit Asia/Jakarta offset; project default is `+07:00` unless a record states otherwise.

> **Repository boundary:** All AIMF files and folders live inside `CHAT GPT/`. Treat that folder as the framework root. Every path in this document is relative to `CHAT GPT/`; do not create or maintain AIMF artifacts at repository root or elsewhere.

---

## 1. Purpose and design goals

This document defines the canonical repository architecture, record types, metadata, identifiers, lifecycle rules, and relationships for AI Memory Framework (AIMF).

The architecture must:

1. support continuity across long conversations and separate chats;
2. make prior discussions and decisions retrievable without loading the entire archive;
3. preserve detailed session history and decision rationale;
4. distinguish original transcripts from AI-generated documentation;
5. maintain one authoritative location for each kind of current state;
6. prevent duplicate or conflicting records from becoming competing sources of truth;
7. support user-owned storage and portable Markdown/YAML files;
8. remain usable when automation, connectors, or background services are unavailable.

AIMF is an external memory and documentation system. It does not expand a model's context window or guarantee access to unarchived ChatGPT conversations.

## 2. Architecture principles

### 2.1 Single canonical record

Every record type has one canonical storage location. Indexes point to canonical records; they do not replace or duplicate them.

### 2.2 Progressive retrieval

Load the root index and active state first. Retrieve topic, decision, session, and archive records only as needed.

### 2.3 Separate current state from history

- `ACTIVE/` describes what is true or being worked on now.
- `PROJECTS/` stores project-specific status and artifacts.
- `EPISODIC/` preserves chronological session documentation.
- `DECISIONS/` preserves decision history.
- `TOPICS/` preserves topic-level history and status.
- `ARCHIVE/` stores superseded or inactive records without silently deleting them.

### 2.4 Provenance and uncertainty

Each important assertion should be identifiable as user-confirmed, AI-inferred, externally sourced, or reconstructed. Never upgrade an inference into a confirmed user statement without confirmation.

### 2.5 Portable and human-readable

Use UTF-8 Markdown for narrative records and YAML front matter for structured metadata. Avoid dependencies on a proprietary database or application-specific format.

### 2.6 No silent deletion

Supersede, archive, or mark a record as withdrawn. Delete only when the user explicitly requests deletion and the applicable retention/security requirements are understood.

---

## 3. Canonical repository structure

The following is the target structure. Directories may be created as the relevant records are introduced; an empty directory is not required to exist in Git.

### 3.0 Git directory persistence rule

Git does not track empty directories. A directory appears in the repository only when it contains at least one tracked file.

Therefore:

1. Create a directory in GitHub only together with a meaningful file inside it.
2. For a directory whose purpose is established but which has no records yet, add a small README.md (or index.md where that is the established convention) explaining the directory's purpose and stating that no records exist yet.
3. A placeholder file is documentation, not a memory record. Do not assign it a record ID or pretend it contains historical data.
4. Do not create fake records merely to make the folder appear.
5. Directories that are not yet needed may remain absent from the repository. Add them incrementally when the first real record or directory README is ready.
6. A nested directory such as PROJECTS/<project-id>/decisions/ or checkpoints/ should likewise be created only when it contains a real record or a concise README explaining its intended use.

Example placeholder:

```markdown
# Decisions

Project-scoped decision records belong in this directory.

No project-scoped decision records have been created yet.
```

Do not use empty-directory conventions as evidence that a folder exists on GitHub. The tracked file list is the source of truth for repository structure.

```text
CHAT GPT/
├── README.md
├── INDEX.md
├── ARCHITECTURE.md
│
├── CORE/
│   ├── permanent-instructions.md
│   └── durable-preferences.md
│
├── ACTIVE/
│   ├── current-context.md
│   └── current-task.md
│
├── PROJECTS/
│   └── <project-id>/
│       ├── overview.md
│       ├── progress.md
│       ├── decisions/
│       └── checkpoints/
│
├── TOPICS/
│   └── <topic-id>.md
│
├── DECISIONS/
│   └── DEC-YYYYMMDD-NNN.md
│
├── EPISODIC/
│   └── YYYY/
│       └── MM/
│           └── SES-YYYYMMDD-NNN/
│               ├── session-documentation.md
│               └── transcript/
│
├── CHANGES/
│   └── YYYY/
│       └── MM/
│           └── CHG-YYYYMMDD-NNN.md
│
├── CHECKPOINTS/
│   └── CKP-YYYYMMDD-NNN.md
│
├── INDEXES/
│   ├── project-index.md
│   ├── topic-index.md
│   ├── decision-index.md
│   ├── session-index.md
│   ├── change-index.md
│   └── checkpoint-index.md
│
├── PENDING/
│   └── pending-changes.md
│
└── ARCHIVE/
    ├── README.md
    └── <record-type>/
```

### 3.1 Directory ownership and purpose

| Location | Canonical purpose | What belongs here |
|---|---|---|
| `CHAT GPT/INDEX.md` | Main navigation and quick-start | Links to core instructions, active state, project index, and retrieval guide |
| `CORE/` | Durable cross-project memory | Permanent instructions and stable, user-approved preferences |
| `ACTIVE/` | Current global working state | Current context and immediate task; not a full history |
| `PROJECTS/` | Project-specific state | Overview, progress, project decisions, and project checkpoints |
| `TOPICS/` | Topic history | One canonical topic record per stable topic ID |
| `DECISIONS/` | Cross-project decision history | Decision records with rationale and status |
| `EPISODIC/` | Chronological session records | Session documentation and, only when available, original transcript files |
| `CHANGES/` | Semantic change history | Meaningful changes to project direction, architecture, or documented decisions |
| `CHECKPOINTS/` | Recovery snapshots | Immutable point-in-time resume records |
| `INDEXES/` | Navigation only | Lists and links to canonical records; no competing copies of full records |
| `PENDING/` | Unsynchronized work | Prepared changes not yet verified in the repository |
| `ARCHIVE/` | Inactive/superseded records | Historical records retained for traceability |

### 3.2 Topic index versus topic records

- `INDEXES/topic-index.md` is a navigation table containing topic ID, title, status, last-updated date, and canonical path.
- `TOPICS/<topic-id>.md` is the canonical topic history, including related sessions, decisions, changes, and current status.

Do not store canonical topic records under `INDEXES/`.

### 3.3 Session journal versus change records

- Session documentation records what happened during a logical work session.
- A change record records a meaningful change and why it occurred.
- The session index and change index are navigation aids.

A session may produce zero, one, or several change records. A change may refer to one or more sessions.

### 3.4 Checkpoint authority

Each checkpoint is immutable after verification. The `CHAT GPT/INDEX.md` or the relevant project `progress.md` must identify the single authoritative latest verified checkpoint for that scope. Do not maintain multiple conflicting "latest" pointers.

Update a checkpoint pointer only after its target checkpoint has been stored and verified.

---

## 4. Record types and identifiers

IDs are stable, unique, and never reused. A record keeps its ID when its title or status changes.

| Record | ID format | Canonical location |
|---|---|---|
| Project | `PRJ-<slug>` | `PROJECTS/<project-id>/` |
| Topic | `TOP-<slug>` | `TOPICS/<topic-id>.md` |
| Decision | `DEC-YYYYMMDD-NNN` | `DECISIONS/` or linked project decision folder |
| Session | `SES-YYYYMMDD-NNN` | `EPISODIC/YYYY/MM/<session-id>/` |
| Semantic change | `CHG-YYYYMMDD-NNN` | `CHANGES/YYYY/MM/` |
| Checkpoint | `CKP-YYYYMMDD-NNN` | `CHECKPOINTS/` or project checkpoint folder |
| Persistence operation | `OP-YYYYMMDD-NNN` | `PENDING/` or synchronization log |

### 4.1 ID rules

1. Use the date on which the record is created, in the project's declared local timezone.
2. The three-digit sequence is unique within the ID prefix and date.
3. Never infer an unused sequence by guesswork; inspect the relevant index or existing records first.
4. A logical project session is not automatically identical to a ChatGPT chat. One session may span multiple chats, and one chat may contain more than one logical work session.
5. Use a stable lowercase slug for project and topic IDs. Do not encode mutable status or dates into the slug.
6. `CHG` identifies a semantic/documentation change; `OP` identifies an attempt to persist/synchronize data. They are not interchangeable.

---

## 5. Standard metadata schema

Narrative records should begin with YAML front matter delimited by `---`.

### 5.1 Required common fields

```yaml
---
record_type: topic
id: TOP-example-topic
title: Example topic
status: active
created_at: "2026-12-24T19:00:00+07:00"
updated_at: "2026-12-24T19:00:00+07:00"
timezone: "Asia/Jakarta"
source:
  type: user_confirmed
  reference: "SES-20261224-001"
---
```

Required common fields:

| Field | Meaning | Rule |
|---|---|---|
| `record_type` | Record category | Must match the record's schema |
| `id` | Stable unique identifier | Immutable after creation |
| `title` | Human-readable title | Update when needed; ID remains unchanged |
| `status` | Lifecycle state | Must use a permitted value for the record type |
| `created_at` | Creation timestamp | ISO 8601 with explicit offset |
| `updated_at` | Last substantive update | ISO 8601 with explicit offset |
| `timezone` | IANA timezone | Use `Asia/Jakarta` for the project's default local time |
| `source` | Provenance | Identify the source type and supporting reference where available |

### 5.2 Provenance values

Use one of these values for `source.type`:

- `user_confirmed` — explicitly stated or confirmed by the user;
- `ai_inferred` — inferred by the assistant and not yet confirmed;
- `external_source` — obtained from an external source; include a citation or URL in the body;
- `reconstructed` — reconstructed from incomplete context or secondary notes;
- `mixed` — record contains multiple provenance types; identify them at section or assertion level.

For mixed records, mark important claims in the body, for example: **User-confirmed**, **AI interpretation**, **External source**, or **Unverified**.

Do not place credentials, access tokens, passwords, security answers, or unnecessary sensitive personal information in metadata or record bodies.

### 5.3 Optional common fields

Use only when relevant:

```yaml
project_id: PRJ-example-project
related_topics:
  - TOP-memory-retrieval
related_decisions:
  - DEC-20261224-001
related_sessions:
  - SES-20261224-001
supersedes: null
superseded_by: null
tags:
  - architecture
  - memory
```

Use repository-relative paths or stable IDs for internal references. Avoid fragile line-number references unless the source format requires them.

---


### 5.4 Metadata validation and legacy timestamps

Before a record is committed, validate its YAML front matter:

1. The opening and closing `---` delimiters must exist and enclose valid YAML.
2. Required common keys must be present exactly once; record-specific keys must match the applicable schema.
3. `record_type`, `status`, and provenance values must use the permitted values defined in this document.
4. IDs must match the record type and canonical path; referenced IDs and paths must resolve or be explicitly marked unavailable/pending.
5. New `created_at` and `updated_at` values must use ISO 8601 with an explicit Asia/Jakarta offset. `updated_at` must not precede `created_at`.
6. Use `Asia/Jakarta` and the corresponding explicit offset by default. Date-only values are permitted only for legacy records when the original time is unknown; do not fabricate a time to make old metadata appear more precise.
7. Quote timestamps and strings containing YAML-sensitive punctuation. Use YAML lists for multiple references and `null` for an intentionally empty nullable field.
8. After editing, parse/inspect the front matter and compare it with the schema before writing; after writing, read it back and repeat the validation.

Valid new-record example:

```yaml
---
record_type: topic
id: TOP-example-topic
title: "Example topic"
status: active
created_at: "2026-12-24T16:00:00+07:00"
updated_at: "2026-12-24T16:00:00+07:00"
timezone: "Asia/Jakarta"
source:
  type: user_confirmed
  reference: "User-confirmed discussion"
---
```

The timestamp above is illustrative only. Use the actual creation/update time when known; if the original time for a legacy record is unknown, preserve date-only precision rather than substituting the illustrative value.

## 6. Record-specific schemas

### 6.1 Session documentation

Canonical path: `EPISODIC/YYYY/MM/<session-id>/session-documentation.md`

Required metadata includes:

```yaml
---
record_type: session
id: SES-YYYYMMDD-NNN
title: Session title
status: completed
created_at: "YYYY-MM-DDTHH:MM:SS+07:00"
updated_at: "YYYY-MM-DDTHH:MM:SS+07:00"
timezone: "Asia/Jakarta"
source:
  type: mixed
  reference: "Conversation context available during documentation"
transcript_fidelity: unavailable
chat_references: []
project_ids: []
topic_ids: []
decision_ids: []
---
```

Permitted `transcript_fidelity` values:

- `complete` — original transcript is available and archived in full;
- `partial` — only part of the original transcript is available;
- `reconstructed` — session record was reconstructed from accessible context or notes;
- `unavailable` — no original transcript was available to archive.

Session body sections:

1. Purpose and starting context
2. Topics and questions
3. Discussion and alternatives
4. User-confirmed preferences and constraints
5. Decisions and rationale
6. Rejected alternatives and reasons
7. Work performed and results
8. Changes and corrections
9. Unresolved issues and risks
10. Next actions and recovery instructions
11. Related records
12. Transcript availability and limitations

Do not create a transcript file unless original transcript content is actually available. Do not label a summary as a transcript.

### 6.2 Decision record

Canonical path: `DECISIONS/<decision-id>.md` (or the project decision folder when the decision is strictly project-scoped).

Required decision-specific fields:

```yaml
decision_status: proposed
decision_owner: user
confirmed_by_user: false
effective_date: null
review_trigger: null
```

Permitted statuses: `proposed`, `accepted`, `rejected`, `superseded`, `withdrawn`.

Decision body sections:

1. Context/problem
2. Decision statement
3. Alternatives considered
4. Rationale
5. Consequences and trade-offs
6. Constraints and dependencies
7. Confirmation evidence
8. Related sessions/topics/projects
9. Supersession history, if any

Only set `confirmed_by_user: true` when the user explicitly confirms the decision. An assistant recommendation remains proposed until confirmed.

### 6.3 Topic record

Canonical path: `TOPICS/<topic-id>.md`.

Required topic-specific fields:

```yaml
topic_status: active
first_discussed_at: "YYYY-MM-DD"
last_discussed_at: "YYYY-MM-DD"
current_summary: "Short current state"
```

Permitted topic statuses: `active`, `dormant`, `completed`, `superseded`, `archived`.

Topic body sections:

1. Scope and definition
2. Current understanding/state
3. Chronological discussion history
4. Confirmed decisions
5. Rejected/deferred alternatives
6. Open questions
7. Related sessions and records
8. Last review and next review trigger

### 6.4 Project records

Each project folder must contain:

- `overview.md` — purpose, scope, objectives, constraints, owners, and canonical references;
- `progress.md` — current status, milestones, completed work, blockers, next actions, and latest verified checkpoint pointer;
- `decisions/` — project-scoped decision records or links to canonical decisions;
- `checkpoints/` — project-specific recovery snapshots where useful.

Avoid duplicating the full text of a global decision inside a project file. Link to its canonical decision record and summarize the project impact.

### 6.5 Checkpoint

Canonical path: `CHECKPOINTS/<checkpoint-id>.md`.

Required checkpoint-specific fields:

```yaml
checkpoint_status: verified
scope: project
project_id: PRJ-example-project
source_session: SES-YYYYMMDD-NNN
```

Permitted checkpoint statuses: `prepared`, `submitted`, `verified`, `superseded`.

Checkpoint body sections:

1. State at checkpoint time
2. Current objective and active task
3. Latest confirmed decisions
4. Completed work and verified artifacts
5. Open issues, risks, and dependencies
6. Pending/unverified persistence operations
7. Next actions in priority order
8. Retrieval instructions and key paths

A checkpoint is a recovery snapshot, not a replacement for detailed session history.

### 6.6 Semantic change record

Canonical path: `CHANGES/YYYY/MM/<change-id>.md`.

Required change-specific fields:

```yaml
change_status: applied
change_type: architecture
source_session: SES-YYYYMMDD-NNN
affected_paths: []
```

Permitted change statuses: `proposed`, `applied`, `reverted`, `superseded`.

Document what changed, why, the before/after state, impact, confirmation status, and links to related persistence operations. A change record describes meaning; it does not prove a GitHub write was verified.

### 6.7 Persistence operation

Canonical pending log: `PENDING/pending-changes.md` (or a future dedicated operation log if volume requires it).

Use the operation states defined in the synchronization protocol: `pending`, `submitted`, `verified`, `failed`, `conflict`.

Each operation entry should identify its OP ID, target path, intended action, base version if known, result/error, verification evidence, and retry instructions. Do not use an OP ID as a semantic change ID.

---

## 7. Status and lifecycle rules

### 7.1 General lifecycle

`proposed → active/accepted → completed → archived`

Not every record uses every state. The record-specific schema controls permitted values.

### 7.2 Supersession

When a decision or record is superseded:

1. preserve the original record;
2. update its status to `superseded`;
3. set `superseded_by` to the new record ID;
4. set `supersedes` on the new record where appropriate;
5. update the relevant index;
6. explain what changed and why.

Do not silently rewrite historical records to make them appear as though the new decision was always in force.

### 7.3 Timestamp rules

- Use ISO 8601 timestamps with an explicit Asia/Jakarta offset.
- Use `Asia/Jakarta` as the default timezone for this project unless the user specifies otherwise.
- Use a date-only value for date fields that do not require a time.
- Do not invent a precise time when it is unknown; use the date or mark the time unavailable.
- `created_at` is immutable; `updated_at` changes only after a substantive edit.

---

## 8. Index schema

Indexes are compact navigation tables. They should not become alternate canonical records.

Example topic index:

| Topic ID | Title | Status | Last discussed | Canonical path |
|---|---|---|---|---|
| `TOP-example-topic` | Example topic | active | 2026-12-24 | `TOPICS/TOP-example-topic.md` |

Each index must:
- contain one entry per canonical record;
- link to the exact canonical path;
- reflect the record's current status;
- be updated after the target record exists;
- avoid storing long narrative content;
- identify missing, pending, or archived targets clearly rather than silently dropping them.

The root `INDEX.md` is a compact entry point, not a duplicate of every specialized index.

---

## 9. Retrieval and loading order

At session start, use this order when the files exist:

1. `INDEX.md`
2. `CORE/permanent-instructions.md`
3. `ACTIVE/current-context.md`
4. `ACTIVE/current-task.md`
5. Relevant `PROJECTS/<project-id>/overview.md` and `progress.md`
6. Latest verified checkpoint for the relevant scope
7. `INDEXES/topic-index.md` and relevant `TOPICS/` records
8. Relevant decision records
9. Relevant session documentation
10. Original transcript segments only when available and necessary
11. Archive only when the task requires historical investigation

Do not load all files by default. Record what was actually inspected.

---

## 10. Privacy, retention, and user control

1. The repository remains user-controlled.
2. Do not place secrets, credentials, API keys, passwords, or authentication tokens in the repository.
3. Avoid recording sensitive personal information unless strictly necessary and explicitly authorized.
4. Do not assume that every chat should be archived.
5. Archive transcripts only when the user has supplied or authorized a supported transcript source.
6. Respect explicit requests to correct or remove information, while preserving only the minimum audit trail required and authorized.
7. Never copy user memory to a framework creator's central store.

---

## 11. Implementation phases

The architecture is implemented in stages:

- **Phase A — Design:** approve this architecture and schema.
- **Phase B — Skeleton:** create root index, core instructions, active state, project folder, and empty navigation indexes.
- **Phase C — Initial records:** create project overview, initial progress, topic/decision records, and first checkpoint from verified available material.
- **Phase D — Retrieval test:** confirm a later session can locate and correctly interpret the initial records.
- **Phase E — Persistence test:** create a controlled update, read it back, verify it, and test conflict-safe handling.
- **Phase F — Operational readiness:** update the audit and status only after the tests pass.

Do not describe AIMF as fully operational before the retrieval and persistence tests succeed.

---

## 12. Conformance checklist

A record conforms to this architecture when:

- [ ] It has a canonical location and stable unique ID.
- [ ] Required metadata is present and valid.
- [ ] Timestamps include an explicit offset.
- [ ] Provenance and uncertainty are clear.
- [ ] Status is valid for its record type.
- [ ] Related records are linked by stable IDs or paths.
- [ ] It does not duplicate another record as a competing source of truth.
- [ ] Historical decisions and supersession are preserved.
- [ ] Indexes point to the canonical record.
- [ ] No secrets or unnecessary sensitive data are stored.
- [ ] Persistence state is reported accurately.

---

**End of Architecture & Data Schema — Draft 1.0**
