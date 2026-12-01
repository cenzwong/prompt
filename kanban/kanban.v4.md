# Handoff: Lifecycle-Aware Agent-Native Engineering V4

## Hierarchical Execution Management and Persistent Agent State

**Version:** 4.0  
**Supersedes:** V2 File-Based Project Management and V3 Platform-Native Project Management  
**Architecture:** Remote Strategic Control Plane + Local Tactical Execution Plane  
**Primary objective:** Autonomous, recoverable and sustainable human–AI software engineering.

---

## 1. Mission

Establish a lightweight, reusable, lifecycle-aware engineering environment in which humans and AI agents can collaboratively develop, maintain and evolve software projects.

The environment must support long-running engineering tasks that span multiple agent sessions, context windows, repositories, machines and potentially different agent runtimes.

An agent entering an existing workspace without previous conversation history should be able to determine:

- What the project is.
- Why it exists.
- What operating rules apply.
- Which deliverables are currently required.
- Which deliverable is actively being implemented.
- How the deliverable has been decomposed.
- What implementation work has already been completed.
- What remains unfinished.
- What is blocked.
- What validation has been performed.
- Where the relevant implementation resides.
- How to safely continue execution.

The system must not require the original agent to remain available throughout the entire implementation lifecycle.

**Treat agents as replaceable execution workers and project state as persistent infrastructure.**

Do not build a custom agent runtime, orchestration platform or project management application to achieve this objective.

Use existing infrastructure and simple filesystem conventions wherever possible.

---

## 2. Evolution from V2 and V3

### V2: File-Based Project Management

V2 introduced:

- Filesystem-native Kanban.
- Individual Markdown task files.
- Explicit task dependencies.
- Task claiming.
- Execution lifecycle management.
- Completed task archival.
- Repository garbage collection.

Its main strength was persistent, inspectable and agent-readable execution state.

Its main limitation was duplicating capabilities already provided by GitHub and GitLab.

### V3: Platform-Native Project Management

V3 replaced file-based task management with:

- GitHub Issues.
- GitHub Projects.
- GitLab Issues.
- GitLab Issue Boards.
- Native milestones.
- Native dependency relationships.
- Official CLI and API integrations.

Its main strength was eliminating unnecessary project management infrastructure.

However, remote issues are not always the most appropriate mechanism for managing fine-grained, temporary agent execution state.

Creating a remote issue for every intermediate implementation step introduces excessive operational overhead and pollutes the strategic project backlog.

### V4: Hierarchical Execution Management

V4 combines both approaches.

Remote project management defines what the project needs to deliver.

Local execution management defines how an agent intends to deliver it.

The local board is not a mirror of the remote board.

It is a subordinate execution workspace associated with a specific deliverable.

| Capability | V2 | V3 | V4 |
|---|---|---|---|
| Remote project management | Optional | Yes | Yes |
| Local task decomposition | Yes | Limited | Yes |
| Persistent execution checkpoints | Yes | Limited | Yes |
| Agent session recovery | Yes | Partial | Yes |
| Native issue integration | No | Yes | Yes |
| Cross-repository coordination | Limited | Yes | Yes |
| Separate strategic and tactical planning | No | No | Yes |
| Temporary execution state lifecycle | Yes | Limited | Yes |
| Custom management infrastructure required | No, but proposed | No | No |

V4 should preserve the useful engineering policies from both previous versions while replacing their conflicting project management assumptions.

---

## 3. Core Philosophy

The architecture is based on the following principles:

- The remote board represents project-level intent and delivery state.
- Remote issues represent deliverables and work orders.
- The local board represents tactical execution state.
- Local task files represent intermediate implementation steps.
- Checkpoints preserve resumable execution context.
- AGENTS.md defines agent operating policy.
- PROJECT.md defines project intent.
- Documentation stores durable institutional knowledge.
- Git stores implementation history and recoverable checkpoints.
- Source code represents executable implementation.
- Tests represent executable verification.
- Agents are replaceable workers.
- Humans provide direction, requirements and governance.

Standardise agent behaviour and execution conventions rather than developing another software management framework.

The execution environment exists to support the product.

It must not become another product requiring continuous maintenance.

---

## 4. Target Architecture

```mermaid
flowchart TD
    Human[Human Developer]
    Agent[Replaceable AI Agent]

    subgraph Strategic[Strategic Control Plane]
        Remote[GitHub / GitLab]
        Issues[Issues and Handoffs]
        Board[Project Board]
        Milestones[Milestones]

        Remote --- Issues
        Remote --- Board
        Remote --- Milestones
    end

    subgraph Tactical[Tactical Execution Plane]
        Workspace[Local Execution Workspace]
        Plan[Implementation Plan]
        Tasks[Local Kanban Tasks]
        Checkpoint[Recovery Checkpoints]

        Workspace --- Plan
        Workspace --- Tasks
        Workspace --- Checkpoint
    end

    subgraph Knowledge[Knowledge Plane]
        Policy[AGENTS.md]
        Context[PROJECT.md]
        Docs[Documentation and ADRs]
    end

    subgraph Implementation[Implementation Plane]
        Source[Source Code]
        Tests[Tests]
        Git[Git Commits and Branches]
        CI[CI and Artifacts]
    end

    Human --> Strategic
    Agent --> Strategic
    Issues --> Workspace
    Agent --> Tactical
    Knowledge --> Agent
    Tactical --> Implementation
    Implementation --> Checkpoint
    Implementation --> CI
    CI --> Issues
```

### 4.1 Strategic Control Plane

Responsible for:

- Project objectives.
- Product requirements.
- Feature requests.
- Large implementation handoffs.
- Delivery milestones.
- Strategic priorities.
- Cross-repository dependencies.
- Human-visible blockers.
- Final delivery outcomes.

Use GitHub or GitLab native functionality.

### 4.2 Tactical Execution Plane

Responsible for:

- Deliverable-specific implementation planning.
- Task decomposition.
- Local task dependencies.
- Intermediate implementation progress.
- Agent ownership and coordination.
- Recovery checkpoints.
- Partial validation results.
- Temporary technical findings.
- Session continuity.

Use lightweight filesystem conventions.

### 4.3 Knowledge Plane

Responsible for:

- Project context.
- Operating policies.
- Architecture.
- Specifications.
- Compatibility constraints.
- Significant architectural decisions.
- Durable engineering knowledge.

Use version-controlled documentation.

### 4.4 Implementation Plane

Responsible for:

- Production source code.
- Tests.
- Configuration.
- Dependency manifests.
- Git commits.
- Pull requests and merge requests.
- CI pipelines.
- Release artifacts.

Use the project's existing implementation and delivery infrastructure.

---

## 5. Canonical State Ownership

Maintain a single authoritative source for each category of information.

| Information | Authoritative location |
|---|---|
| Project mission | PROJECT.md |
| Product introduction | README.md |
| Agent operating rules | AGENTS.md |
| Long-term direction | PROJECT.md or optional ROADMAP.md |
| Strategic deliverables | Remote issues |
| Strategic execution status | Remote project board |
| Delivery milestones | Native milestones |
| Deliverable acceptance criteria | Parent remote issue |
| Implementation decomposition | Local execution workspace |
| Local task status | Local Kanban |
| Local task dependencies | Local task metadata |
| Recovery checkpoints | Local execution workspace |
| Current implementation | Source code |
| Verified behaviour | Tests and evidence |
| Significant architecture decisions | ADRs |
| Durable technical knowledge | Documentation |
| Historical implementation changes | Git |
| Final delivery outcome | Remote issue and linked PRs |

The parent remote issue owns the required outcome.

The local execution workspace owns the current implementation plan.

Local planning must not silently modify parent requirements.

If a parent issue changes materially during execution, reconcile the local plan before continuing.

Do not continuously synchronise every local task with a remote issue.

---

## 6. Project Management Backend

For hosted projects, use the existing repository hosting platform.

| Environment | Strategic backend |
|---|---|
| GitHub repository | GitHub Issues and Projects |
| GitHub organisation | Organisation-level GitHub Project |
| GitLab repository | GitLab Issues and Issue Boards |
| GitLab group | Group-level Issue Board |
| Local-only repository | Local strategic backlog, when necessary |
| Offline project | Local strategic backlog, when necessary |

Prefer existing boards.

Do not create a duplicate project board if an appropriate board already exists.

Use official tooling:

- Git.
- GitHub CLI: gh.
- GitLab CLI: glab.
- Native REST or GraphQL APIs when necessary.
- Existing MCP integrations when available.

Verify provider capabilities, permissions and installed CLI versions.

Where the project uses mise, manage development tools through mise while preserving native package management conventions.

For example, use uv with pyproject.toml for Python projects rather than replacing native dependency management.

Do not introduce custom CLI wrappers merely to standardise existing commands.

---

## 7. Strategic Project Board

The remote board should manage meaningful project-level deliverables.

Examples:

- Implement a new library.
- Refactor a public API.
- Migrate the documentation architecture.
- Upgrade a major dependency.
- Implement a new execution engine.
- Complete an ecosystem-wide migration.
- Investigate and resolve a significant technical problem.

A remote issue may contain a substantial handoff document requiring many implementation steps.

Do not assume that one issue must correspond to one commit, one file or one agent session.

### Recommended Strategic States

| State | Meaning |
|---|---|
| Backlog | Future or insufficiently refined work |
| Ready | Authorised and executable deliverable |
| In Progress | Deliverable currently being implemented |
| Blocked | Delivery cannot proceed without intervention |
| Done | Deliverable successfully implemented and validated |

Existing simpler workflows are acceptable.

For example:

```text
Todo → In Progress → Done
```

If the board does not distinguish Backlog from Ready, use an existing label, issue field or explicit authorisation to determine execution readiness.

Do not introduce additional columns unless they improve actual project operation.

---

## 8. Remote Issue as a Parent Work Order

A remote issue defines a complete delivery objective.

Example:

```markdown
# PySparky Ecosystem — Documentation Migration

## Objective

Migrate the existing documentation into the revised
ecosystem architecture.

## Scope

- Audit existing documentation.
- Establish canonical documentation ownership.
- Migrate repository-specific documentation.
- Update installation and usage instructions.
- Validate documentation references.

## Acceptance Criteria

- Documentation ownership is unambiguous.
- Relevant repositories have updated documentation.
- Obsolete duplicate documentation is removed.
- Documentation references resolve.
- Existing functionality remains unaffected.

## References

- Architecture handoff.
- Existing repository documentation.
- Related project issues.
```

A parent issue may include or reference a lengthy engineering handoff.

The agent should read the complete handoff, identify requirements and constraints, inspect the existing implementation, and produce an appropriate tactical execution plan.

Do not create numerous additional remote issues solely to represent temporary implementation steps.

Create native sub-issues when a piece of work has independent strategic value, separate ownership, an independent delivery lifecycle or needs explicit visibility to other teams.

---

## 9. Local Execution Workspace

Introduce a persistent, agent-agnostic execution directory.

Recommended location:

```text
.agent/
```

Do not use agent-vendor-specific directories as the canonical execution state.

The execution state must remain readable by different agents, including Codex, Claude Code, Gemini CLI, Kiro and future agent runtimes.

### Reference Structure

```text
project/
├── AGENTS.md
├── PROJECT.md
├── README.md
├── ROADMAP.md                 # Optional
│
├── .agent/
│   ├── tasks/
│   │   └── github/
│   │       └── organisation/
│   │           └── repository/
│   │               └── 15/
│   │                   ├── TASK.md
│   │                   ├── backlog/
│   │                   ├── ready/
│   │                   ├── in-progress/
│   │                   ├── blocked/
│   │                   └── done/
│   │
│   ├── tmp/
│   └── logs/
│
├── docs/
│   ├── architecture/
│   ├── decisions/
│   └── specs/
│
├── src/
└── tests/
```

The structure is a reference convention, not a mandatory directory checklist.

Do not create unused directories merely to satisfy the template.

Use the parent issue identity to scope each execution workspace.

The canonical parent issue URL must be recorded in TASK.md.

When supporting multiple GitHub or GitLab instances, include the hosting instance in the workspace identity where necessary to avoid collisions.

For local-only work, use a stable local deliverable identifier.

---

## 10. Progressive Execution Scaffolding

Not every deliverable requires a complete local Kanban board.

Use the smallest persistent representation appropriate to the task.

### Level 0: Direct Execution

Suitable for:

- Typographical fixes.
- Small configuration changes.
- Trivial documentation updates.
- Small, well-understood bug fixes.

No dedicated execution workspace is required if the task can be completed safely within one session.

### Level 1: Persistent Checklist

Suitable for:

- Small features.
- Moderate bug fixes.
- Tasks with several sequential implementation steps.
- Work that may require session recovery.

Example:

```text
.agent/tasks/github/org/repo/15/
└── TASK.md
```

TASK.md contains an implementation checklist and recovery context.

### Level 2: Local Kanban

Suitable for:

- Large features.
- Substantial refactoring.
- Long implementation handoffs.
- Tasks requiring multiple agent sessions.
- Work with internal dependencies.

Example:

```text
.agent/tasks/github/org/repo/15/
├── TASK.md
├── ready/
├── in-progress/
├── blocked/
└── done/
```

### Level 3: Ecosystem Execution Workspace

Suitable for:

- Multi-repository migrations.
- Platform-wide changes.
- Large engineering programmes.
- Cross-repository releases.
- Work requiring coordinated implementation across multiple components.

The execution workspace should live at an appropriate shared workspace root.

It must explicitly reference all participating repositories and implementation branches.

Do not create multiple competing execution boards for the same parent issue.

### Principle

Allow an execution workspace to grow progressively.

A simple checklist may later become a local Kanban board when the complexity of the deliverable justifies it.

---

## 11. Parent Execution Document

Each persistent execution workspace must have a TASK.md entry point.

TASK.md is the local execution control document.

It is not a duplicate copy of the remote issue.

It contains sufficient context for another agent to recover the implementation.

### Recommended Template

```markdown
# Execution Workspace

## Parent Deliverable

URL: <canonical-parent-issue-url>

## Objective

Concise summary of the required delivery outcome.

## Requirements

Reference the parent issue and applicable specifications.

Record the parent issue revision or last observed
update timestamp where practical.

## Execution Scope

Describe the local implementation scope and
important constraints.

## Repositories

- Repository name.
- Local path.
- Working branch.
- Base revision.

## Implementation Plan

Describe the major execution phases.

Reference individual task files when present.

## Current Checkpoint

Summarise what has been completed, what remains
unfinished and the current implementation state.

## Recovery Instructions

Identify the active task, relevant files, outstanding
changes and the next safe action.

## Validation

Record actual verification results and outstanding
mandatory checks.

## Blockers

Record material unresolved blockers.

## Delivery

Reference relevant commits, pull requests,
merge requests and delivery requirements.
```

Do not turn TASK.md into an extensive session transcript.

Keep it concise, current and oriented towards recovery.

Task completion states must remain authoritative in their local task files or directory locations.

Any progress summary in TASK.md is informational and must be reconciled against the actual board.

---

## 12. Local Kanban Model

Use directory-based execution states when a persistent checklist is insufficient.

```text
backlog/
ready/
in-progress/
blocked/
done/
```

### State Definitions

| State | Meaning |
|---|---|
| backlog | Identified implementation work not yet refined |
| ready | Executable task with satisfied prerequisites |
| in-progress | Task currently being implemented |
| blocked | Task cannot safely continue |
| done | Task acceptance criteria and required local validation satisfied |

Directory location is the authoritative status of a local task.

Do not duplicate task status in YAML front matter.

### State Transitions

```mermaid
stateDiagram-v2
    [*] --> Backlog
    Backlog --> Ready
    Ready --> InProgress
    InProgress --> Done
    InProgress --> Blocked
    Ready --> Blocked
    Blocked --> Ready
    InProgress --> Ready: Released or interrupted
    Done --> Ready: Reopened after verification failure
```

An interrupted task may remain In Progress if its checkpoint is sufficient for recovery.

Do not automatically reset all unfinished tasks to Ready after restarting an agent.

Inspect their actual implementation state first.

Cancelled or superseded local tasks must not be counted as successfully completed dependencies. Record their outcome explicitly if they remain relevant to the execution plan.

---

## 13. Local Task Model

Use one Markdown file per substantive local execution task.

Example:

```text
001-audit-repositories.md
002-identify-documentation-ownership.md
003-migrate-pipeline-docs.md
004-update-installation-guide.md
005-validate-documentation.md
```

Task identifiers only need to be unique within the parent execution workspace.

The combination of the parent issue identity and local task ID uniquely identifies the task.

Example:

```text
PySparky/pysparky-pipeline#15 / Task 003
```

Do not introduce another global task ID generator.

### Recommended Local Task Template

```markdown
---
id: "003"
depends_on:
  - "001"
  - "002"
---

# Migrate Pipeline Documentation

## Goal

Move pipeline-specific documentation into its
authoritative repository.

## Context

Reference relevant specifications, source files
and previous local tasks.

## Acceptance Criteria

- [ ] Existing documentation inventoried.
- [ ] Target documentation structure established.
- [ ] Installation documentation migrated.
- [ ] API documentation migrated.
- [ ] Obsolete documentation removed.
- [ ] Relevant links validated.

## Implementation Notes

Record significant findings required for execution.

## Checkpoint

Describe the current partial implementation.

## Next Action

Describe the next concrete, safe implementation step.

## Validation

Record checks actually performed and their outcomes.

## Blocker

Include only when applicable.
```

Additional metadata such as assignee, target repository or priority may be introduced when required.

Keep metadata deliberately small.

Do not reproduce information already available in the parent issue or durable project documentation.

---

## 14. Dynamic Task Decomposition

The agent is responsible for decomposing a parent deliverable into appropriate implementation tasks.

The initial plan is not expected to be perfect.

As implementation produces new information, the agent may:

- Create additional local tasks.
- Split large tasks.
- Combine redundant tasks.
- Refine acceptance criteria.
- Reorder implementation work.
- Update dependencies.
- Identify unexpected blockers.
- Remove obsolete planned work.

These changes are permitted within the authorised parent scope.

The agent must not:

- Introduce unrelated product features.
- Silently remove parent acceptance criteria.
- Expand the delivery scope without justification.
- Change important product requirements.
- Mark unverified implementation as complete.

If discovered work materially exceeds the parent scope, record it as a proposed follow-up remote issue or raise the scope change for authorisation.

Use rolling-wave planning rather than attempting to fully specify every implementation detail before execution.

---

## 15. Local Dependency Management

Use lightweight local task dependencies.

Example:

```yaml
id: "005"
depends_on:
  - "002"
  - "003"
  - "004"
```

```mermaid
flowchart LR
    A[001: Audit] --> B[002: Define structure]
    B --> C[003: Migrate documentation]
    B --> D[004: Update examples]
    C --> E[005: Validate]
    D --> E
```

Before beginning a local task:

1. Verify required task identifiers exist.
2. Verify prerequisites are satisfied.
3. Inspect relevant validation outcomes.
4. Detect circular or invalid dependencies when applicable.
5. Confirm that cancelled tasks have not been incorrectly treated as completed prerequisites.

Keep completed local task files available while other local tasks depend on them.

There is no requirement for a permanent completed.jsonl index.

The entire execution workspace has a shared lifecycle governed by its parent deliverable.

Do not build a complex dependency resolution engine unless actual project requirements justify it.

---

## 16. Persistent Agent State

The local execution workspace is an externalised execution memory.

Its purpose is to preserve the information required to resume work after:

- Agent termination.
- Context window exhaustion.
- Execution quota exhaustion.
- Network failure.
- Application restart.
- Machine restart.
- Unexpected implementation errors.
- Switching agent runtimes.
- Switching AI models.
- Handover to a human developer.
- Handover to another authorised machine.

```mermaid
sequenceDiagram
    participant A as Agent A
    participant S as Execution Workspace
    participant G as Git
    participant B as Agent B

    A->>S: Create implementation plan
    A->>S: Decompose parent issue
    A->>G: Implement changes
    A->>S: Record checkpoint
    A->>G: Persist recoverable revision

    Note over A: Agent interrupted

    B->>S: Read TASK.md
    B->>S: Inspect unfinished tasks
    B->>G: Inspect actual implementation
    B->>S: Reconcile execution state
    B->>G: Continue implementation
    B->>S: Update checkpoint
```

The persistent workspace must remain independent of agent conversation history.

Do not assume a subsequent agent has access to previous prompts, hidden reasoning, session logs or runtime-specific memory.

Persist actionable engineering state, not conversation transcripts.

---

## 17. Checkpoint Management

Agents must checkpoint meaningful progress during execution.

Do not wait until an entire remote issue has been completed before persisting execution state.

### Checkpoint Triggers

Create or update checkpoints when:

- A substantive local task is completed.
- A significant implementation phase is reached.
- Important new technical information is discovered.
- A blocker prevents continued implementation.
- A major architectural decision changes the plan.
- Work switches between repositories.
- Work is handed over.
- The agent expects to terminate its current session.

Where practical, maintain checkpoints frequently enough that an unexpected termination does not require substantial reconstruction.

### Required Checkpoint Information

A useful checkpoint identifies:

- Parent issue.
- Active local task.
- Completed work.
- Current implementation state.
- Relevant repository and branch.
- Current Git revision, where applicable.
- Important uncommitted changes.
- Relevant files.
- Validation actually performed.
- Outstanding mandatory checks.
- Known blockers.
- Next safe action.

### Example

```markdown
## Checkpoint

Repository: pysparky-pipeline
Branch: feat/15-documentation-migration
Last known revision: <actual-git-sha>

Completed:
- Repository documentation audit.
- Documentation ownership specification.
- Installation guide migration.

In progress:
- API reference migration.

Current state:
- docs/api/ contains partially migrated documentation.
- Several references still use the previous namespace.

Validation:
- Installation examples verified.
- Full link validation not yet executed.

Next action:
Inspect remaining old namespace references in docs/api/.
Update references and run the documented validation command.
```

Checkpoints must accurately represent the actual implementation.

Do not record future intended actions as completed outcomes.

---

## 18. Checkpoint Consistency and Crash Recovery

The filesystem, Git and remote issue tracker do not participate in a shared transaction.

An interruption may occur between:

- Editing source code.
- Updating task files.
- Creating a Git commit.
- Moving a task to Done.
- Pushing a branch.
- Updating a remote issue.

The system must tolerate these partial transitions.

### Safe Checkpoint Procedure

For substantive implementation changes:

1. Preserve the implementation changes.
2. Execute the relevant verification.
3. Record actual implementation and validation state.
4. Persist the source changes and associated checkpoint together where practical.
5. Update local task status only when justified.
6. Confirm the checkpoint is recoverable.
7. Update the remote issue only when strategically relevant.

Use coherent Git commits to preserve recoverable implementation and execution state.

A completed task record must not refer exclusively to code or evidence that no longer exists.

### Recovery Procedure

After an unexpected termination:

1. Read TASK.md.
2. Inspect In Progress and Blocked tasks.
3. Inspect Git status.
4. Inspect the current Git diff.
5. Inspect recent commits.
6. Compare task checkpoints with the actual implementation.
7. Identify partially completed changes.
8. Re-run relevant checks when validation is uncertain.
9. Reconcile incorrect task states.
10. Continue from the next safe action.

Treat the local board as execution memory, not proof of implementation correctness.

Source code, Git state and verified test results remain authoritative.

If a task is marked Done but its implementation cannot be located or validated, reopen the task.

Do not blindly trust completion markers.

---

## 19. Git Persistence Strategy

Distinguish between local persistence and cross-machine recoverability.

| Persistence level | Recovery capability |
|---|---|
| In-memory agent state | Current agent session only |
| Local filesystem | Agent restart on the same persistent workspace |
| Local Git commit | Recovery from committed local changes |
| Authorised pushed branch | Recovery from another machine with access |
| Durable backup | Additional recovery from infrastructure loss |

A local execution board does not automatically survive machine failure or workspace deletion.

For important long-running work, preserve recoverable execution state in Git or another explicitly designated durable storage mechanism.

### Recommended Default

Track essential active execution state on the associated working branch.

Examples:

```text
.agent/tasks/.../TASK.md
.agent/tasks/.../ready/*.md
.agent/tasks/.../in-progress/*.md
.agent/tasks/.../blocked/*.md
.agent/tasks/.../done/*.md
```

Do not automatically merge temporary execution state into the production branch.

Before final delivery, consolidate necessary knowledge and remove execution state that no longer serves an active purpose.

If cross-machine recovery is required, push the appropriate checkpoint branch within established authorisation.

A local commit alone does not provide remote recovery.

### Git Ignore Policy

Ignore temporary agent-generated data.

Example:

```gitignore
# Temporary agent execution data
.agent/tmp/
.agent/logs/
.agent/cache/

# Generated outputs
artifacts/
reports/
coverage/

# Local credentials and environment configuration
.env
.env.*
!.env.example
```

Do not ignore the entire .agent directory when its task files are intended to be recoverable through Git.

Never commit:

- Credentials.
- Access tokens.
- Private environment configuration.
- Sensitive conversation transcripts.
- Unnecessary personal data.
- Unredacted logs containing secrets.

For public repositories, remember that pushed execution branches may expose their contents publicly.

Use an explicitly authorised private checkpoint location when execution state contains confidential information.

---

## 20. Agent Handover and Resume Protocol

The system must support instructions such as:

> Continue the current task.

Or:

> Resume issue #15.

Or:

> Continue working on the project.

An incoming agent should:

### Discover

1. Read the applicable AGENTS.md.
2. Read PROJECT.md.
3. Identify the strategic project backend.
4. Discover active local execution workspaces.
5. Identify the requested or assigned parent issue.

### Recover

1. Read the parent issue and its requirements where accessible.
2. Read TASK.md.
3. Inspect local task states.
4. Inspect the current checkpoint.
5. Locate relevant repositories and branches.
6. Inspect actual Git and implementation state.
7. Verify existing ownership.
8. Determine the next safe action.

### Resume

1. Continue the unfinished local task where appropriate.
2. Reconcile the execution plan if the requirements or implementation have changed.
3. Avoid unnecessarily repeating completed work.
4. Execute remaining tasks.
5. Update checkpoints.
6. Complete the parent deliverable when all required conditions are satisfied.

If remote access is temporarily unavailable, an agent may continue previously authorised local work when the persisted requirements are sufficient and the work remains safe.

Do not claim new remote issues or report remote completion while the remote backend cannot be accessed.

If the latest requirements cannot be established and proceeding would create material risk, stop and record the blocker.

---

## 21. Task Claiming and Multi-Agent Coordination

Support sequential agent handover as the default execution model.

Do not introduce distributed coordination infrastructure prematurely.

### Parent Issue Ownership

Use native issue assignment and project status.

Before claiming:

- Verify the issue is eligible.
- Verify the issue is not actively owned by another worker.
- Verify required strategic dependencies.
- Verify authorisation.

### Local Task Ownership

For agents using the same local execution workspace:

- Select a suitable Ready task.
- Move it into In Progress using a safe, non-overwriting operation.
- Record worker or session identity when necessary.
- Verify the resulting ownership before implementation.

Use an appropriate filesystem operation that actually prevents overwriting an existing claim.

Do not assume every ordinary file move provides atomic task claiming.

### Concurrent Execution

Parallel execution may be appropriate when:

- Local tasks are sufficiently independent.
- Ownership is explicit.
- Shared dependencies are understood.
- Implementation changes do not conflict.
- Separate worktrees or branches are used where appropriate.

However:

- Remote issue assignment is not a distributed lock.
- Separate Git clones do not share live filesystem state.
- A Git commit is not a distributed lock.
- Reading an ownership marker does not guarantee exclusive access.
- Multiple agents sharing one account may not have distinguishable ownership.

For genuinely concurrent execution across machines, use a designated coordinator or explicitly allocated work.

Do not introduce a custom scheduler, locking service or message queue unless actual concurrency requirements justify it.

### Stale Ownership

Do not automatically assume an old checkpoint means an agent has stopped.

Confirm that the original worker is no longer active or obtain explicit reassignment before taking over work that may still be running.

---

## 22. Strategic and Tactical State Integration

The two boards have different lifecycles.

They must not be treated as continuously synchronised copies.

| Event | Remote strategic board | Local tactical board |
|---|---|---|
| Deliverable created | Backlog or Ready | No workspace required |
| Deliverable claimed | In Progress | Initialise workspace if needed |
| Local task created | No change | Add task |
| Local task completed | No change | Move to Done |
| Agent interrupted | Usually no change | Preserve checkpoint |
| Agent replaced | Usually no change | Resume execution |
| Local task blocked | Usually no change | Move task to Blocked |
| Entire deliverable blocked | Blocked | Record detailed blocker |
| Major implementation phase completed | Optional summary | Update checkpoint |
| Implementation awaiting review | In Progress or Review | Record outstanding delivery gate |
| Parent deliverable validated | Done or Closed | Eligible for cleanup |
| Parent deliverable cancelled | Cancelled or equivalent | Preserve necessary state and stop |

Do not update the remote issue after every local task.

Promote information to the remote issue when it is meaningful to the parent deliverable.

Appropriate remote updates include:

- Significant implementation milestones.
- Material scope changes.
- Parent-level blockers.
- Important architectural decisions requiring review.
- Delivery progress relevant to stakeholders.
- Pull request references.
- Final validation outcomes.

Avoid excessive issue comments and operational noise.

Do not build a bidirectional synchronisation engine.

---

## 23. Blocker Management

A blocked local task does not necessarily mean the parent deliverable is blocked.

Example:

```mermaid
flowchart TD
    Issue[Parent Issue: In Progress]
    Issue --> A[Task A: Done]
    Issue --> B[Task B: Blocked]
    Issue --> C[Task C: Ready]
    Issue --> D[Task D: Ready]

    B --> E[Requires external information]
    C --> F[Continue independent work]
    D --> F
```

When a local task becomes blocked:

1. Record the missing information, dependency or capability.
2. Record relevant attempted solutions.
3. Describe the required unblock action.
4. Preserve partial implementation.
5. Move the task into Blocked.
6. Continue independent executable tasks when authorised.

Update the parent remote issue to Blocked only when the deliverable itself cannot meaningfully progress or requires stakeholder intervention.

Do not invent missing requirements.

Do not report mandatory unexecuted validation as successful.

---

## 24. Multi-Repository Execution

For a multi-repository ecosystem, use a shared strategic project board.

Example:

```text
PySparky Organisation
└── PySparky Development Project
    ├── Pipeline repository issues
    ├── Core library issues
    ├── Documentation issues
    └── Ecosystem-wide migration issues
```

A parent issue may require implementation changes across several repositories.

Use one canonical execution workspace for that parent deliverable.

### Ecosystem Workspace Structure

```text
ecosystem-workspace/
├── AGENTS.md
├── PROJECT.md
│
├── .agent/
│   └── tasks/
│       └── github/
│           └── organisation/
│               └── repository/
│                   └── 15/
│                       ├── TASK.md
│                       ├── ready/
│                       ├── in-progress/
│                       ├── blocked/
│                       └── done/
│
├── repository-a/
│   ├── .git/
│   └── AGENTS.md
│
├── repository-b/
│   ├── .git/
│   └── AGENTS.md
│
└── repository-c/
    ├── .git/
    └── AGENTS.md
```

Workspace-level instructions define cross-repository operating conventions.

Repository-specific instructions define local implementation constraints.

Do not introduce Git submodules solely because several repositories belong to the same ecosystem.

### Cross-Repository Checkpoints

Record the relevant state of each participating repository.

Example:

```markdown
## Repository Checkpoint

| Repository | Branch | Revision | State |
|---|---|---|---|
| repository-a | feat/15-migration | <sha> | Validated |
| repository-b | feat/15-migration | <sha> | In progress |
| repository-c | feat/15-migration | <sha> | Not started |
```

Actual checkpoints must contain verified repository identities and revisions.

Record outstanding uncommitted changes separately.

An execution workspace outside the individual repositories is not automatically version-controlled.

If cross-machine recovery is required, select an existing authorised repository or durable workspace location to persist the ecosystem execution state.

Do not create another coordination repository by default.

If no suitable durable location exists, report the recovery limitation.

---

## 25. Git and Pull Request Discipline

Each meaningful implementation change should be traceable to its parent deliverable.

Use existing branch naming conventions.

Example:

```text
feat/15-documentation-migration
```

Use coherent commits.

Example:

```text
docs: migrate pipeline installation guide

Refs #15
```

Local task identifiers may be referenced when useful.

Example:

```text
docs: update API reference structure

Refs #15
Local task: 003
```

Do not create commits for every trivial checklist update unless necessary for recovery.

Prefer meaningful checkpoints.

### Parent Issue Completion

A parent deliverable may require several pull requests across several repositories.

Do not automatically close the parent issue when the first partial pull request is merged.

Use non-closing issue references for intermediate changes.

Close the parent issue only after all required implementation, review, merge and validation requirements have been satisfied.

Respect existing permissions, branch protection, release policies and approval requirements.

---

## 26. Extended Execution Lifecycle

```mermaid
flowchart TD
    A[Discover project] --> B[Select remote issue]
    B --> C[Verify readiness and ownership]
    C --> D[Claim parent deliverable]
    D --> E{Existing execution workspace?}

    E -->|Yes| F[Recover and reconcile state]
    E -->|No| G[Understand and decompose work]

    G --> H[Create minimal persistent plan]
    F --> I[Select local task]
    H --> I

    I --> J[Implement]
    J --> K[Verify]
    K --> L[Persist checkpoint]

    L --> M{More executable work?}
    M -->|Yes| I
    M -->|No| N{Parent acceptance criteria satisfied?}

    N -->|No| O[Record remaining work or blocker]
    O --> I

    N -->|Yes| P[Consolidate durable knowledge]
    P --> Q[Complete delivery and review]
    Q --> R[Record remote outcome]
    R --> S[Close parent issue]
    S --> T[Garbage collect execution workspace]
```

If no further executable work exists and the parent requirements are not satisfied, report the blocker and stop rather than repeatedly selecting nonexistent work.

The standard execution lifecycle is:

Discover → Select → Claim → Decompose → Execute → Verify → Checkpoint → Consolidate → Deliver → Complete → Garbage Collect.

Checkpointing is a continuous activity throughout implementation rather than a single final operation.

---

## 27. Local Definition of Done

A local task may move into Done only when:

- Its intended outcome is achieved.
- Its local acceptance criteria are satisfied.
- Required local verification has been performed.
- Relevant implementation changes are preserved.
- Important findings are recorded.
- Remaining limitations are explicit.
- Dependent tasks can safely proceed.

A completed local task does not imply that the parent deliverable is complete.

A local task may be reopened when later integration work reveals an issue.

Do not introduce a permanent completion archive for local subtasks.

Retain completed tasks while they are required for the active execution workspace.

---

## 28. Parent Definition of Done

A remote parent deliverable is complete only when all applicable requirements are satisfied.

### Functional Completion

- Parent acceptance criteria are satisfied.
- Required implementation is complete.
- Relevant compatibility requirements are preserved.
- Significant edge cases are addressed.

### Verification

- Required tests have been executed.
- Mandatory checks pass.
- Validation outcomes are recorded.
- Known limitations are documented.
- No mandatory validation remains outstanding.

### Documentation

- Required documentation is current.
- Significant decisions are captured in ADRs.
- Durable technical knowledge is consolidated.
- Obsolete duplication is removed.

### Repository Hygiene

- Temporary outputs are removed where safe.
- Generated artifacts are not accidentally tracked.
- Git diffs have been reviewed.
- Unrelated changes have not been introduced.

### Delivery

- Required changes are committed.
- Required pull requests or merge requests are merged.
- Required review is complete.
- Mandatory post-merge checks pass.
- Required release or deployment gates are satisfied, when part of the parent scope.

### Execution State

- Mandatory local tasks are complete.
- Outstanding local blockers have been resolved or explicitly excluded from the accepted scope.
- Deferred work is recorded appropriately.
- Important checkpoints and evidence are recoverable where required.

### Strategic State

- The final outcome is recorded in the parent issue.
- Relevant implementation references are attached.
- The issue closure outcome is correct.
- The remote board reflects the actual delivery state.

Do not close the parent issue solely because all local task files are marked Done.

The parent requirements remain authoritative.

---

## 29. Knowledge Consolidation

The local execution workspace stores temporary operational knowledge.

The repository stores durable institutional knowledge.

Before completing a parent deliverable, identify information future agents and developers will need.

| Information | Destination |
|---|---|
| Architecture change | Architecture documentation |
| Significant decision | ADR |
| Changed requirement | Specification |
| New installation procedure | README or development guide |
| Compatibility limitation | Relevant documentation |
| Reusable verification method | Tests or tools |
| Important test evidence | CI or durable artifact storage |
| Final delivery summary | Parent remote issue |
| Future product work | Remote backlog |
| Temporary execution notes | Remove after consolidation |

Do not require future agents to reconstruct architectural knowledge from historical execution checkpoints.

Promote important findings into their canonical documentation.

Avoid preserving information merely because an agent generated it.

Knowledge consolidation should reduce the amount of context future agents need to read.

---

## 30. Execution Workspace Lifecycle

The execution workspace has a lifecycle associated with its parent deliverable.

```mermaid
stateDiagram-v2
    [*] --> Planned
    Planned --> Active
    Active --> Interrupted
    Interrupted --> Active: Resume
    Active --> Blocked
    Blocked --> Active: Unblocked
    Active --> Validated
    Validated --> Delivered
    Delivered --> Consolidated
    Consolidated --> GarbageCollected
    GarbageCollected --> [*]

    Active --> Cancelled
    Blocked --> Cancelled
    Cancelled --> Consolidated
```

These are conceptual lifecycle states.

Do not introduce a separate state database or mandatory lifecycle metadata file.

Derive state from the parent issue, local board, implementation and delivery evidence.

### Active Workspace

Preserve:

- Parent issue reference.
- Implementation plan.
- Local tasks.
- Checkpoints.
- Relevant validation outcomes.
- Important implementation findings.

### Delivered Workspace

After successful delivery:

- Record the final outcome.
- Consolidate durable knowledge.
- Preserve important evidence.
- Verify implementation history remains accessible.
- Remove redundant execution state when safe.

### Cancelled Workspace

For cancelled or superseded work:

- Record the actual outcome.
- Preserve important partial implementation.
- Preserve unresolved findings where useful.
- Identify branches or artifacts that must be retained.
- Remove temporary state only when recovery is no longer required.

Do not treat cancellation as successful completion.

---

## 31. Execution Workspace Garbage Collection

Do not allow .agent/tasks/ to become an unlimited archive of historical agent activity.

An execution workspace is eligible for cleanup when:

1. Its parent deliverable has reached an appropriate terminal outcome.
2. Relevant implementation is preserved.
3. Durable technical knowledge is consolidated.
4. Important validation evidence is retained.
5. Outstanding work has been explicitly handled.
6. Other active execution workspaces do not depend on its temporary state.
7. Historical recovery requirements have been satisfied.
8. Required authorisation is available.

After these conditions are met:

- Remove the completed execution workspace.
- Remove obsolete temporary files.
- Remove redundant checkpoints from the active tree.
- Preserve required historical Git references.
- Retain relevant remote issue and PR history.

Do not introduce:

- A global completed.jsonl index.
- Permanent per-subtask completion records.
- A custom task archival database.
- A dedicated task archive application.

The parent issue is the durable delivery record.

Git and the appropriate evidence stores provide implementation history.

If the exact historical execution plan must remain recoverable, ensure the relevant checkpoint revision or archive is retained through an accessible durable reference.

Do not assume a temporary branch remains recoverable indefinitely after deletion.

---

## 32. Artifact Lifecycle Policy

Retain the V2 artifact management model.

| Category | Examples | Policy |
|---|---|---|
| Production source | Code, configuration, tests | Track in Git |
| Durable knowledge | Architecture, specifications, ADRs | Consolidate into documentation |
| Active execution state | Task files and checkpoints | Retain while required for recovery |
| Execution evidence | Benchmarks and validation results | Store appropriately with retention |
| Temporary state | Logs, caches and scratch files | Ignore and remove when safe |

Do not commit every generated execution result.

Prefer committing reproducible methods, test implementations and necessary evidence.

Critical non-reproducible evidence requires an explicit retention strategy.

Do not rely exclusively on short-lived CI artifacts for important release or certification records.

---

## 33. Repository Minimalism Policy

Before creating any new tracked file, package or infrastructure component, determine:

1. Does an existing component already provide this responsibility?
2. Can an existing file be extended?
3. Is the information durable or temporary?
4. Is it already represented elsewhere?
5. Does it need independent maintenance?
6. Does it improve actual implementation or recoverability?
7. Is Git the correct storage location?

Do not create a document solely to demonstrate that work has been performed.

Do not create separate implementation summaries, session summaries, status reports or journals when the information can be recorded concisely in an existing checkpoint, task or issue.

The local execution board must remain lightweight.

Do not artificially increase the number of task files to demonstrate planning effort.

---

## 34. Recommended AGENTS.md Template

The following is a reference operating policy.

Adapt it to actual repository requirements rather than copying this entire handoff into AGENTS.md.

```markdown
# Agent Operating Instructions

## Project Context

Read PROJECT.md and relevant documentation.

Respect repository-specific operating instructions.

## Strategic Project Management

Use the designated GitHub Project or GitLab Issue Board
as the authoritative source of project-level deliverables.

Use native issues as parent work orders.

Discover the actual project identifier and verify access.

## Persistent Execution

For substantial deliverables, create or reuse a local
execution workspace under .agent/tasks/.

Use the smallest sufficient representation:

- Direct execution for trivial work.
- TASK.md checklist for moderate work.
- Local Kanban for complex or long-running work.

The parent issue defines required outcomes.

The local workspace defines implementation decomposition
and recoverable execution state.

Do not mirror local subtasks into remote issues unless
they have independent strategic value.

## Work Selection

Prefer recovering existing assigned execution work before
claiming unrelated new deliverables.

Verify ownership, prerequisites and execution readiness.

## Execution

1. Understand the parent requirements.
2. Inspect existing implementation.
3. Decompose substantive work.
4. Execute eligible local tasks.
5. Run relevant verification.
6. Persist meaningful checkpoints.
7. Consolidate durable knowledge.
8. Complete authorised delivery.

## Recovery

When resuming work:

1. Read TASK.md and active local tasks.
2. Inspect Git status, diffs and recent commits.
3. Reconcile checkpoints with actual implementation.
4. Verify ownership and requirements.
5. Continue from the next safe action.

Do not unnecessarily repeat verified completed work.

## Checkpoints

Persist implementation changes and sufficient recovery
context after meaningful progress.

Track essential execution state where required for recovery.

Do not include credentials or unnecessary transcripts.

Push checkpoints only within established authorisation.

## Completion

Local tasks are complete only after their required
implementation and verification.

The parent issue remains open until all applicable
delivery requirements have been satisfied.

## Lifecycle Management

Consolidate durable knowledge into canonical documentation.

Remove temporary execution state after successful
delivery and verified retention.

## Safety

Do not assume remote assignment or filesystem markers
provide distributed locking.

Respect existing ownership, permissions, branch protection,
review requirements and release policies.

Prefer official tooling and existing infrastructure.

Do not build unnecessary management frameworks.
```

Add the actual strategic board reference and project-specific commands during adoption.

---

## 35. Migration Procedure from V2 and V3

Perform the migration incrementally.

### Phase 1: Inspect Existing Infrastructure

Inspect:

- Existing repository structure.
- AGENTS.md.
- PROJECT.md.
- ROADMAP.md.
- Existing GitHub or GitLab project boards.
- Existing remote issues.
- Existing file-based Kanban directories.
- Existing execution plans and checkpoints.
- Existing implementation branches.
- Existing task dependencies.
- Existing archival records.

Determine which V2 or V3 mechanisms have actually been implemented.

Do not assume every project contains the same structures.

### Phase 2: Establish Strategic Ownership

Identify the authoritative remote project board.

Reuse existing issues and milestones.

Classify existing tasks according to their actual abstraction level:

- Strategic deliverable.
- Independent product requirement.
- Tactical implementation step.
- Temporary execution checkpoint.
- Durable technical knowledge.
- Historical record.

Migrate strategic deliverables into native issues where necessary.

Do not migrate every tactical task into a remote issue.

### Phase 3: Establish Tactical Ownership

Associate existing tactical tasks with their appropriate parent deliverables.

Create or reuse execution workspaces under .agent/tasks/.

Preserve:

- Task acceptance criteria.
- Implementation progress.
- Dependencies.
- Partial changes.
- Blockers.
- Validation outcomes.
- Relevant history.

Where a parent issue cannot be identified, inspect the requirements before assigning ownership.

Do not silently discard orphaned tasks.

### Phase 4: Migrate Existing V2 Boards

For projects already using a global file-based board:

```text
board/
├── backlog/
├── ready/
├── in-progress/
├── blocked/
├── done/
└── completed.jsonl
```

Determine whether each task represents strategic or tactical work.

Move strategic work into the native issue tracker.

Move active tactical work into the corresponding parent execution workspace.

Preserve necessary legacy references during migration.

Retain historical completion records until their active dependencies and recovery requirements have been reconciled.

Do not delete legacy files before verifying the migration.

### Phase 5: Upgrade Existing V3 Workflows

For projects using only native issues:

- Preserve the existing strategic board.
- Introduce persistent local execution workspaces only when justified.
- Select an existing substantial deliverable.
- Create a tactical implementation plan.
- Establish checkpoint and recovery conventions.
- Validate agent handover capability.

Do not recreate a global local board that mirrors the native backlog.

### Phase 6: Update Operating Instructions

Update AGENTS.md to introduce:

- Strategic and tactical state ownership.
- Progressive execution scaffolding.
- Parent issue association.
- Persistent checkpoint management.
- Recovery procedures.
- Multi-agent coordination limitations.
- Git persistence conventions.
- Execution workspace lifecycle.
- Knowledge consolidation.
- Garbage collection.

Preserve valid product-specific operating policies.

### Phase 7: Establish Cutover

Verify:

- Strategic tasks remain visible remotely.
- Tactical tasks have valid parent ownership.
- Existing work is recoverable.
- Dependencies remain valid.
- Blockers are preserved.
- Historical implementation is accessible.
- No competing authoritative task systems remain.

Freeze obsolete task-state updates before final reconciliation.

After successful verification, remove deprecated global task management structures where authorised.

### Phase 8: Validate V4

Use real project work to verify:

1. Remote issue discovery.
2. Parent issue claiming.
3. Local task decomposition.
4. Partial implementation.
5. Persistent checkpoint creation.
6. Agent session termination or controlled handover.
7. Recovery by a new agent session without previous conversation history.
8. Continued implementation.
9. Final validation.
10. Parent issue completion.
11. Execution workspace cleanup.

Do not manufacture artificial product tasks solely to demonstrate the architecture.

If a real handover test is unavailable, report that recovery validation remains outstanding.

---

## 36. PySparky Ecosystem Application

When adopting this architecture for PySparky, reuse the existing strategic project board.

```text
Provider: GitHub
Organisation: PySparky
Project: PySparky development
```

Do not create another organisation-level development board.

A substantial issue such as:

```text
pysparky-pipeline#15
PySparky Ecosystem — Documentation Migration Handoff
```

May have a local execution workspace:

```text
pysparky-workspace/
├── AGENTS.md
├── PROJECT.md
│
├── .agent/
│   └── tasks/
│       └── github/
│           └── PySparky/
│               └── pysparky-pipeline/
│                   └── 15/
│                       ├── TASK.md
│                       ├── ready/
│                       ├── in-progress/
│                       ├── blocked/
│                       └── done/
│
├── pysparky-pipeline/
└── other-existing-repositories/
```

Illustrative tactical decomposition:

```text
001-audit-existing-repositories.md
002-identify-duplicate-documentation.md
003-define-documentation-ownership.md
004-migrate-pipeline-documentation.md
005-update-installation-instructions.md
006-update-examples.md
007-validate-documentation-links.md
008-run-required-tests.md
009-prepare-pull-requests.md
```

These tasks are local implementation steps.

They should not automatically become individual GitHub issues.

The agent must inspect the actual handoff and repository state before establishing the real execution plan.

Do not assume the illustrative decomposition is complete or already authorised.

Existing PySparky architecture decisions, package boundaries and development tooling conventions remain in effect.

---

## 37. Non-Goals

Do not build any of the following as part of the default V4 adoption:

- A custom Kanban web application.
- A project management database.
- A central agent orchestration server.
- A distributed scheduler.
- A custom agent runtime.
- A bidirectional GitHub/GitLab synchronisation engine.
- A generic project management backend framework.
- A mandatory custom CLI.
- A custom dependency resolution service.
- A distributed locking service.
- An agent transcript database.
- A vector database for execution state.
- A permanent archive of every intermediate local task.
- A duplicate strategic backlog.
- A custom graphical dashboard.

The architecture should be implementable with:

```text
GitHub / GitLab
        +
Git
        +
Filesystem
        +
Markdown
        +
Official CLI / API
        +
Disciplined agent behaviour
```

Introduce additional infrastructure only when a demonstrated requirement cannot reasonably be satisfied using these mechanisms.

---

## 38. Acceptance Criteria

V4 adoption is successful when the following conditions are satisfied.

### Strategic Management

- [ ] Existing native project management infrastructure is reused.
- [ ] Strategic deliverables have clear ownership.
- [ ] Remote issues remain the source of required outcomes.
- [ ] Strategic and tactical task states are not duplicated.

### Tactical Execution

- [ ] Complex parent issues can be decomposed locally.
- [ ] Local tasks have meaningful acceptance criteria.
- [ ] Local task dependencies are valid.
- [ ] Execution state remains inspectable and understandable.
- [ ] Local workspaces are created only when justified.

### Recovery

- [ ] Meaningful checkpoints are persisted.
- [ ] Checkpoints reference actual implementation state.
- [ ] An incoming agent can recover without prior conversation history.
- [ ] Unfinished tasks can be resumed.
- [ ] Interrupted work does not need to be unnecessarily reconstructed.
- [ ] Cross-machine recovery limitations are explicitly understood.
- [ ] Stale or inconsistent completion records can be reconciled.

### Engineering Quality

- [ ] Existing product functionality is preserved.
- [ ] Required tests remain operational.
- [ ] Mandatory verification is not bypassed.
- [ ] Durable knowledge has authoritative locations.
- [ ] Existing Git and release policies are respected.

### Lifecycle Management

- [ ] Completed workspaces have a defined cleanup lifecycle.
- [ ] Important evidence remains recoverable.
- [ ] Temporary execution state does not accumulate indefinitely.
- [ ] Obsolete file-based management infrastructure is removed after migration.
- [ ] No unnecessary management services are introduced.

---

## 39. Required Deliverables

When implementing this handoff, provide:

1. Updated AGENTS.md.
2. Verified strategic project management configuration.
3. Appropriate local execution workspace conventions.
4. Migrated existing strategic and tactical work.
5. Persistent checkpoint and recovery policies.
6. Suitable Git tracking and ignore rules.
7. Repository-specific execution instructions.
8. Updated lifecycle and garbage collection policies.
9. Validation results.
10. Outstanding limitations and blockers.

Record the migration outcome in the relevant issue or pull request.

Do not introduce an additional permanent migration report unless the project genuinely requires one.

Do not build a reusable framework inside every product repository.

Translate the methodology into concise operating conventions suitable for the actual project.

---

## 40. Final Operating Principles

A project outlives an individual agent session.

A deliverable may outlive an individual model, machine or execution environment.

Therefore:

Persist the required outcome.

Persist the implementation plan.

Persist meaningful execution progress.

Persist enough state to resume safely.

Consolidate durable engineering knowledge.

Discard temporary execution state when it is no longer needed.

Use GitHub and GitLab for strategic project management.

Use the filesystem for tactical execution management.

Use Git for recoverable implementation history.

Use tests for verification.

Use agents as replaceable workers.

Use humans for direction and governance.

Prefer integration over reinvention.

Prefer conventions over frameworks.

Prefer recoverability over dependence on conversation memory.

Build the product.

Maintain the knowledge.

Preserve execution continuity.

Manage the lifecycle.

Keep the repository lean.