# Migration Handoff: Lifecycle-Aware Agent-Native Engineering V3

**Migration:** V2 → V3  
**Architecture:** Native Issue-Driven Agent Engineering  
**Primary backends:** GitHub Projects / GitLab Issue Boards  
**Fallback backend:** Local filesystem, when explicitly required

---

## 1. Mission

Migrate the existing Lifecycle-Aware File-Based Agent-Native Project Structure V2 into a simpler, platform-native engineering environment.

The objective is to enable humans and AI agents to collaboratively develop, maintain and evolve software projects without introducing unnecessary project management infrastructure.

V2 established a file-based project management system using Markdown task files, directory-based Kanban states and completion indexes.

V3 replaces these mechanisms with native project management capabilities provided by the repository hosting platform.

The engineering workflow must remain:

- Agent-native.
- Human-readable.
- Lifecycle-aware.
- Auditable.
- Portable across agent runtimes.
- Suitable for autonomous execution.
- Suitable for multi-repository ecosystems.
- Minimal in operational complexity.

The migration must preserve existing product functionality, architectural decisions, historical knowledge and unfinished work.

This is a migration of the engineering management architecture, not a migration of the product architecture.

---

## 2. Architectural Decision

### ADR: Adopt Native Project Management Infrastructure

**Status:** Accepted for V3

### Context

V2 introduced the following project management mechanisms:

- File-based Kanban directories.
- Individual Markdown task files.
- Custom task identifiers.
- YAML-based task dependencies.
- Filesystem-based task claiming.
- Completed task indexes.
- Task archival procedures.
- Potential custom project management CLI tooling.

GitHub and GitLab already provide most of these capabilities through their native issue management, project boards, milestones, APIs and official CLIs.

Maintaining an additional project management system introduces:

- Duplicate sources of truth.
- Unnecessary repository growth.
- Git merge conflicts involving task state.
- Additional agent context requirements.
- Custom dependency management.
- Custom archival logic.
- Increased maintenance overhead.
- Coordination difficulties across repositories and machines.

### Decision

Use the repository hosting platform as the authoritative project execution control plane.

Use the filesystem for project knowledge, operating instructions, source code and reproducible implementation.

Do not maintain a parallel file-based task management system for hosted projects.

### Consequences

Agents require authenticated access to the hosting platform to discover and manage work.

A repository clone alone will not necessarily contain complete project execution history.

The project management backend must be explicitly discoverable.

These trade-offs are accepted in exchange for reduced complexity and better collaboration.

---

## 3. Revised Core Philosophy

The V3 architecture is based on the following principles:

- The filesystem stores durable knowledge.
- Git stores implementation history.
- AGENTS.md defines operating policy.
- PROJECT.md defines project intent.
- Issues represent work orders.
- Kanban represents execution state.
- Milestones represent delivery objectives.
- Pull requests and merge requests represent proposed changes.
- Source code represents executable implementation.
- Tests represent executable verification.
- Agents execute work.
- Humans provide direction and governance.

The objective is to standardise engineering behaviour, not to standardise the underlying project management software.

Prefer existing infrastructure over custom infrastructure.

---

## 4. Target Architecture

```mermaid
flowchart TD
    Human[Human Developer]
    Agent[AI Agent]

    Human --> UI[Native Web Interface]
    Agent --> CLI[Official CLI / API / MCP]

    UI --> Platform
    CLI --> Platform

    subgraph Platform[GitHub / GitLab]
        Issues[Issues]
        Board[Project Board]
        Milestones[Milestones]
        PR[Pull / Merge Requests]
        CI[CI and Artifacts]

        Issues --- Board
        Issues --- Milestones
        Issues --- PR
        PR --- CI
    end

    Agent --> Repository
    PR --> Repository

    subgraph Repository[Git Repository]
        Policy[AGENTS.md]
        Context[PROJECT.md]
        Knowledge[Documentation and ADRs]
        Source[Source Code]
        Tests[Tests]
        History[Git History]
    end
```

The architecture separates three responsibilities:

### Knowledge Plane

Responsible for durable project knowledge.

Includes:

- AGENTS.md.
- PROJECT.md.
- README.md.
- Architecture documentation.
- Specifications.
- Architectural Decision Records.
- Optional strategic roadmap.

### Execution Control Plane

Responsible for coordinating work.

Includes:

- Issues.
- Project boards.
- Task ownership.
- Dependencies.
- Priorities.
- Milestones.
- Blockers.
- Progress updates.
- Completed work history.

### Implementation Plane

Responsible for building and validating the product.

Includes:

- Source code.
- Tests.
- Configuration.
- Dependency manifests.
- Lockfiles.
- Git commits.
- Branches.
- Pull requests.
- CI pipelines.
- Release artifacts.

Do not duplicate responsibilities across these planes.

---

## 5. Canonical Knowledge Ownership

Maintain exactly one authoritative source for each category of information.

| Information | Authoritative location |
|---|---|
| Product introduction | README.md |
| Project mission and constraints | PROJECT.md |
| Agent operating policy | AGENTS.md |
| Long-term product direction | PROJECT.md or optional ROADMAP.md |
| Delivery milestones | Native milestones |
| Active tasks | Native issues |
| Task execution status | Native project board status or its backing field |
| Task ownership | Issue assignees |
| Task dependencies | Native issue relationships |
| Task-specific acceptance criteria | Issue description |
| Task progress and blockers | Issue comments and metadata |
| Completed task outcomes | Closed issues and linked PRs |
| Architecture | docs/architecture/ |
| Significant decisions | docs/decisions/ |
| Detailed requirements | docs/specs/ |
| Implementation | Source code |
| Verified behaviour | Tests |
| Execution evidence | CI and appropriate artifact storage |
| Historical implementation changes | Git history |

Where native dependency relationships are unavailable, use explicit issue references in the dependent issue.

Do not introduce a separate dependency database.

If conflicting information is discovered, reconcile it with the authoritative source.

---

## 6. Target Repository Structure

Use the following as a reference structure rather than a mandatory directory checklist.

```text
project/
├── AGENTS.md
├── README.md
├── PROJECT.md
├── ROADMAP.md                 # Optional
│
├── mise.toml                  # Where applicable
├── .gitignore
│
├── docs/
│   ├── architecture/
│   ├── decisions/
│   └── specs/
│
├── src/
├── tests/
├── experiments/               # Optional
│
└── .github/
    ├── ISSUE_TEMPLATE/
    ├── pull_request_template.md
    └── workflows/
```

For GitLab-hosted repositories, use the corresponding native GitLab templates and CI conventions.

### Minimum Viable Structure

A small project may require only:

```text
project/
├── AGENTS.md
├── README.md
├── PROJECT.md
├── src/
└── tests/
```

Add additional files only when justified by actual requirements.

### Deprecated V2 Structure

The following structures are no longer required for hosted projects:

```text
board/
├── backlog/
├── ready/
├── in-progress/
├── blocked/
├── done/
└── completed.jsonl
```

Individual task files are also deprecated:

```text
TASK-001-*.md
TASK-002-*.md
TASK-003-*.md
```

Do not remove existing task files until their contents, relationships and relevant history have been successfully migrated or preserved.

---

## 7. Project Management Backend Selection

Select the backend according to the project's existing infrastructure.

| Environment | Backend |
|---|---|
| GitHub repository | GitHub Issues and Projects |
| GitHub organisation | Organisation-level GitHub Project |
| GitLab repository | GitLab Issues and Issue Boards |
| GitLab group | Group-level Issue Board |
| Local-only Git repository | Optional file-based Kanban |
| Offline-only project | Optional file-based Kanban |

### Backend Discovery

During project bootstrap or execution:

1. Inspect the Git remote configuration.
2. Identify the repository hosting platform.
3. Read AGENTS.md for project management instructions.
4. Discover existing project boards.
5. Identify the authoritative board.
6. Verify authentication and permissions.
7. Inspect existing statuses, fields, workflows and milestones.

Do not create another project board if an appropriate board already exists.

If multiple boards exist and the authoritative board cannot be determined safely, report the ambiguity.

If the backend is temporarily unavailable, report the access limitation.

Do not silently create a local task board as a replacement.

### Backend Configuration

Record the minimum stable information required for agents to locate the backend in AGENTS.md.

Example:

```markdown
## Project Management

Provider: GitHub
Organisation: PySparky
Project: PySparky development

Use GitHub Issues as work orders and the organisation
project board as the authoritative execution queue.

Discover project identifiers using the official gh CLI.
```

Once discovered, record a stable project URL or identifier if necessary.

Do not introduce a custom project management configuration format unless a demonstrated requirement justifies it.

---

## 8. Native Kanban Workflow

Use the following logical execution states.

| State | Meaning |
|---|---|
| Backlog | Identified but insufficiently refined work |
| Ready | Actionable work with satisfied prerequisites |
| In Progress | Work currently claimed and being implemented |
| Blocked | Work requiring intervention or an unmet prerequisite |
| Done | Successfully implemented and validated work |

```mermaid
stateDiagram-v2
    [*] --> Backlog
    Backlog --> Ready
    Ready --> InProgress
    InProgress --> Done
    InProgress --> Blocked
    Ready --> Blocked
    Blocked --> Ready
    InProgress --> Ready: Release ownership
    Done --> Backlog: Reopened when justified
```

### Progressive Complexity

A small project may initially operate with:

```text
Todo → In Progress → Done
```

Do not introduce additional states merely to conform to this handoff.

However, the agent must be able to distinguish executable work from speculative ideas.

If the project uses a minimal board, readiness may be represented by a native label, an explicit issue field or equivalent agreed metadata.

For autonomous execution, prefer the five-state workflow when practical.

### Review State

A separate Review column is optional.

Without a Review column, work awaiting mandatory review remains In Progress.

### Cancelled Work

Cancelled, duplicate, superseded or rejected work must not be interpreted as successfully completed.

Use the platform's native closure reason, status or explicit outcome metadata.

---

## 9. Platform-Specific State Mapping

### GitHub

Prefer the GitHub Project Status field as the execution state.

Use native GitHub capabilities for:

- Issue descriptions.
- Assignees.
- Labels.
- Milestones.
- Issue dependencies.
- Sub-issues.
- Custom project fields.
- Project views.
- Built-in workflows.

Do not duplicate the Project Status field using status labels unless required by an existing integration.

### GitLab

Use the existing Issue Board and its supported state representation.

Depending on the GitLab version and subscription tier, this may use:

- Board lists backed by labels.
- Native work item statuses.
- Scoped labels.
- Milestones.
- Linked issues.

For a label-based implementation, a possible mapping is:

```text
status::backlog
status::ready
status::in-progress
status::blocked
```

Use mutually exclusive status labels, enforced by native scoped-label functionality where available or by the agent's update procedure.

The Closed list may represent terminal work, but closure alone must not imply successful completion.

Verify the available capabilities before configuring the board.

Do not assume GitHub and GitLab have identical project management features.

---

## 10. Native Issue Model

A native issue replaces an individual TASK Markdown file.

Use the platform-generated issue identifier.

Examples:

```text
PySparky/pysparky-pipeline#15
PySparky/pysparky-core#8
```

For cross-repository and cross-host operations, prefer the canonical issue URL.

Do not introduce another globally unique task numbering system.

### Issue Metadata

Use native metadata where available:

| Metadata | Representation |
|---|---|
| Identity | Issue number and repository |
| Title | Issue title |
| Priority | Project field or label |
| Owner | Assignee |
| Category | Label or issue type |
| Dependencies | Native issue relationship |
| Milestone | Native milestone |
| Status | Board status or backing field |

### Priority

Recommended priority levels:

```text
Critical
High
Medium
Low
```

Reuse the project's existing priority conventions where available.

### Issue Description Template

```markdown
## Goal

Describe the expected outcome.

## Context

Explain why the work is required.

Reference relevant specifications, source files,
architectural decisions and related issues.

## Scope

Define what is included and excluded.

## Acceptance Criteria

- [ ] Observable expected outcome.
- [ ] Required functionality implemented.
- [ ] Relevant verification completed.
- [ ] Required documentation updated.

## Dependencies

Reference prerequisite issues when native dependency
relationships are unavailable.

## Constraints

Record task-specific technical or operational
constraints where applicable.
```

Implementation notes, validation outcomes and blockers can be added as concise issue comments.

Do not turn an issue into an unlimited transcript of agent activity.

---

## 11. Official Tooling

Use existing platform tooling rather than developing an additional project management CLI.

### GitHub

Preferred interface:

```text
gh CLI
```

Alternatives:

```text
GitHub REST API
GitHub GraphQL API
Existing GitHub MCP integration
```

Example discovery commands:

```bash
gh auth status

gh project list --owner "$OWNER" --format json

gh project view "$PROJECT_NUMBER" \
  --owner "$OWNER" \
  --format json

gh project field-list "$PROJECT_NUMBER" \
  --owner "$OWNER" \
  --format json

gh project item-list "$PROJECT_NUMBER" \
  --owner "$OWNER" \
  --format json \
  --limit 100
```

The final command retrieves a bounded set of items.

Agents must account for pagination or result limits when performing a complete migration inventory.

Inspect an issue:

```bash
gh issue view "$ISSUE_URL" --comments
```

Create an issue:

```bash
gh issue create \
  --repo "$REPOSITORY" \
  --title "$TITLE" \
  --body-file "$ISSUE_BODY"
```

Add an existing issue to a project:

```bash
gh project item-add "$PROJECT_NUMBER" \
  --owner "$OWNER" \
  --url "$ISSUE_URL"
```

Assign an issue:

```bash
gh issue edit "$ISSUE_URL" \
  --add-assignee @me
```

Update a project status using the supported CLI interface.

For CLI versions supporting named field selection:

```bash
gh project item-edit "$PROJECT_NUMBER" \
  --owner "$OWNER" \
  --url "$ISSUE_URL" \
  --field Status \
  --value "In Progress"
```

Alternatively, use the stable ID-based interface:

```bash
gh project item-edit \
  --id "$ITEM_ID" \
  --project-id "$PROJECT_ID" \
  --field-id "$STATUS_FIELD_ID" \
  --single-select-option-id "$STATUS_OPTION_ID"
```

Discover actual project, item, field and option identifiers rather than hardcoding unknown values.

Record progress:

```bash
gh issue comment "$ISSUE_URL" \
  --body "$PROGRESS_SUMMARY"
```

Close successfully completed work:

```bash
gh issue close "$ISSUE_URL" \
  --reason completed
```

Close issues only when the Definition of Done and applicable merge requirements have been satisfied.

### GitLab

Preferred interface:

```text
glab CLI
```

Alternatives:

```text
GitLab REST API
GitLab GraphQL API
Existing GitLab MCP integration
```

Example commands:

```bash
glab auth status

glab issue list

glab issue view 15

glab issue update --help

glab issue note 15 -m "Validation completed."

glab issue close 15
```

The interactive board can be inspected using:

```bash
glab issue board view
```

For autonomous machine-readable operations, prefer structured CLI output or the native API.

### Environment Management

Where the project already uses mise, manage the applicable platform CLI through mise where supported.

Preserve native ecosystem tooling:

- Python dependencies through uv and pyproject.toml.
- Node.js dependencies through package.json and the selected package manager.
- Git through native Git.
- GitHub through gh.
- GitLab through glab.

Do not replace these tools with custom wrappers.

The example commands are reference operations, not a mandatory execution script.

Verify installed CLI versions, authentication and supported flags before use.

---

## 12. Agent Execution Lifecycle

Retain the V2 execution lifecycle while replacing filesystem-based task operations with native issue operations.

```mermaid
flowchart TD
    A[Discover project context] --> B[Query native project board]
    B --> C[Select suitable ready issue]
    C --> D{Dependencies satisfied?}

    D -->|No| E[Record or update blocker]
    D -->|Yes| F[Claim issue]

    F --> G[Understand requirements]
    G --> H[Implement]
    H --> I[Verify]

    I --> J{Validation passed?}
    J -->|No| H
    J -->|Yes| K[Consolidate knowledge]

    K --> L[Repository hygiene]
    L --> M[Submit changes for review]
    M --> N{Required merge and checks complete?}

    N -->|No| O[Remain In Progress]
    N -->|Yes| P[Record outcome and close issue]
    P --> Q[Verify board status]
```

An agent receiving the instruction:

> Continue working on the project.

Should be able to:

1. Read AGENTS.md.
2. Read PROJECT.md.
3. Discover the project management backend.
4. Inspect the current milestone and existing work.
5. Identify suitable ready issues.
6. Verify prerequisites and ownership.
7. Claim an issue.
8. Understand the requirements.
9. Implement the required changes.
10. Execute relevant verification.
11. Consolidate durable knowledge.
12. Perform repository hygiene.
13. Commit and submit changes within authorised boundaries.
14. Complete the issue when all mandatory conditions are satisfied.

Do not require the user to manually repeat project context or select an issue for every execution session.

---

## 13. Agent Task Selection

Use a pull-based execution model.

Agents should select work according to:

- Current milestone.
- Priority.
- Dependency readiness.
- Release blockers.
- Existing ownership.
- Risk.
- Scope.
- Available permissions.
- Agent capabilities.

An issue is eligible for autonomous execution only when:

- It is open.
- It is explicitly ready or otherwise authorised for execution.
- Its requirements are sufficiently understood.
- Acceptance criteria are meaningful.
- Mandatory dependencies are satisfied.
- It is not already claimed by another worker.

Do not autonomously execute speculative draft items.

A draft project item should normally be converted into a repository issue before implementation begins.

If no suitable task exists, report the reason or refine appropriately scoped work when authorised.

Do not invent product requirements merely to keep an agent occupied.

---

## 14. Task Claiming and Multi-Agent Safety

Replace directory-based task claiming with native ownership mechanisms.

### Standard Claiming Procedure

1. Read the latest issue state.
2. Verify execution readiness.
3. Verify dependency completion.
4. Verify existing ownership.
5. Assign the authorised worker.
6. Update the issue to In Progress.
7. Read back the resulting state.
8. Begin implementation only after successful coordination.

Record the associated agent session, branch or worktree when multiple agents share the same account.

### Concurrency Limitations

Native issue assignment and project status updates do not inherently provide an atomic distributed lock.

Two agents may attempt to claim the same issue concurrently.

Re-reading the issue helps detect some conflicts but does not eliminate race conditions.

Therefore:

- Start with sequential execution or explicitly assigned work.
- Use separate branches or worktrees for parallel tasks.
- Avoid multiple agents modifying the same issue simultaneously.
- Do not overwrite another worker's active changes.
- Do not assume a shared account distinguishes individual agents.
- Use a designated coordinator when simultaneous task dispatch requires exclusive ownership.

Do not introduce a distributed locking service, scheduling service or agent orchestration platform by default.

Only introduce stronger coordination mechanisms when demonstrated concurrency requirements justify them.

---

## 15. Dependency Management

Use native issue relationships where supported.

```mermaid
flowchart LR
    A[Issue A: Core API] --> C[Issue C: Integration]
    B[Issue B: Validation Layer] --> C
    C --> D[Issue D: Release]
```

A prerequisite is satisfied only when its intended outcome has been successfully completed and validated.

A closed issue is not automatically a satisfied dependency.

Before execution:

- Verify every required dependency exists.
- Verify prerequisite outcomes.
- Identify unresolved blockers.
- Identify circular or invalid relationships where relevant.
- Confirm that replacement issues satisfy the original requirement.

If native dependency relationships are unavailable, use explicit issue references inside the dependent issue.

Do not duplicate the same dependency relationship in both native metadata and a separate local file.

If a prerequisite has been cancelled or superseded, update the dependency to reference the replacement explicitly.

---

## 16. Rolling-Wave Planning

Preserve the V2 planning model.

| Planning horizon | Representation |
|---|---|
| Product vision | PROJECT.md |
| Long-term strategic direction | PROJECT.md or optional ROADMAP.md |
| Delivery objectives | Milestones |
| Future capabilities | Parent issues or draft items |
| Upcoming milestone | Candidate issues |
| Current milestone | Refined issues |
| Active work | Explicit acceptance criteria |

Do not convert the entire long-term roadmap into hundreds of speculative implementation issues.

Maintain a small, healthy queue of executable work.

Detailed issues should be created when:

- The requirements are sufficiently understood.
- The work is relevant to current priorities.
- Dependencies can be identified.
- Acceptance criteria can be meaningfully defined.

Use native sub-issues or linked issues to decompose substantial features when supported.

Do not create unnecessary issue hierarchies.

---

## 17. Blocker Management

When an agent cannot continue safely:

1. Record the blocker in the issue.
2. Explain the missing information, dependency, permission or capability.
3. Record relevant attempted solutions.
4. Describe the action required to unblock the work.
5. Update the issue status to Blocked.
6. Preserve the current implementation safely.
7. Continue with another independent issue when authorised.

Example issue comment:

```markdown
## Blocker

The external API contract is currently undefined.

### Missing Information

- Authentication mechanism.
- Response schema.
- Rate limits.

### Unblock Action

Obtain and validate the external API specification.

### Current Implementation

Partial implementation is preserved in the linked
branch. Mandatory integration tests remain outstanding.
```

Do not create a separate BLOCKERS.md file unless it serves a genuinely distinct strategic purpose.

Never report partially validated work as completed.

---

## 18. Git and Pull Request Integration

Use native issue-to-implementation relationships.

### Branch Naming

Recommended examples:

```text
feat/15-documentation-migration
fix/23-invalid-schema-handling
refactor/42-pipeline-execution
```

Reuse existing repository naming conventions where appropriate.

### Commit Messages

Reference the associated issue when useful.

```text
feat: add fuzzy matching interface

Refs #15
```

### Pull Request Description

```markdown
## Summary

Describe the implemented change.

## Related Issue

Refs #15

## Changes

- Main implementation changes.
- Significant architectural decisions.

## Verification

- Tests actually executed.
- CI outcomes.
- Compatibility checks.

## Limitations

Document outstanding limitations where applicable.
```

Use native issue-closing keywords only when merging the PR is sufficient to satisfy the Definition of Done.

If mandatory post-merge validation remains outstanding, use a non-closing issue reference and close the issue explicitly after verification.

For GitLab, use the equivalent merge request conventions.

### Safety

Do not automatically:

- Push without established authorisation.
- Merge pull requests without authorisation.
- Bypass required review.
- Bypass branch protection.
- Publish packages.
- Deploy to production.
- Rewrite shared Git history.
- Delete branches containing required work.

The agent must follow the repository's established authorisation and release policies.

---

## 19. Native Project Automation

Prefer native project workflows over custom automation.

Suitable automation may include:

- Assigning new issues an initial Backlog or Todo status.
- Automatically adding relevant repository issues to the organisation project.
- Updating board status after a successfully completed issue is closed.
- Archiving eligible terminal items after a retention period.
- Running CI checks when pull requests are created.

Inspect existing workflows before introducing new ones.

Avoid automation that:

- Marks unvalidated work as completed.
- Interprets every closed issue as successful.
- Overrides intentional human status changes.
- Creates duplicate project items.
- Closes issues prematurely.
- Creates conflicting bidirectional state updates.

Do not enable a Done-to-Closed workflow unless the project explicitly defines moving an issue to Done as an authorised completion action.

Review any native status synchronisation configuration to ensure it respects the Definition of Done.

Custom GitHub Actions or GitLab CI automation should be introduced only when built-in capabilities cannot satisfy an actual requirement.

---

## 20. Extended Definition of Done

Retain the extended Definition of Done from V2.

A task is complete only when all applicable requirements are satisfied.

### Functional Completion

- Acceptance criteria are satisfied.
- Required functionality is implemented.
- Important edge cases are addressed.
- Compatibility constraints are preserved.

### Verification

- Relevant tests have been executed.
- Required checks pass.
- Validation outcomes are recorded.
- Known limitations are documented.
- No mandatory verification remains outstanding.

### Documentation

- Required documentation is current.
- Significant architectural decisions are recorded.
- Durable knowledge is consolidated.
- Unnecessary duplication is avoided.

### Repository Hygiene

- Temporary files are removed where safe.
- Generated artifacts are not accidentally tracked.
- Obsolete implementation introduced or superseded by the task is handled.
- Documentation references remain valid.
- Git changes are reviewed for unrelated modifications.

### Delivery

- Implementation is committed.
- Required review has been completed.
- Changes are merged when required.
- Relevant PR or MR references are recorded.
- Mandatory post-merge checks have passed.

### Project Management

- Issue outcome is recorded.
- Dependency relationships remain valid.
- The issue is closed with the correct outcome.
- The project board reflects the actual execution state.

Do not mark a task Done merely because the agent has finished writing code.

---

## 21. Completed Work and Archival

Remove the custom V2 completion index from the hosted-project architecture.

The following file is deprecated:

```text
board/completed.jsonl
```

Native closed issues and linked pull requests become the authoritative completed-work history.

Preserve:

- Original issue description.
- Acceptance criteria.
- Significant implementation decisions.
- Verification outcomes.
- Relevant commits.
- Pull request or merge request references.
- Important artifact references.
- Closure outcome.

### Native Archival

Where supported, archive completed project board items when they are no longer relevant to active planning.

Archiving an item from a project board must not delete its underlying issue.

Cancelled and superseded work should retain its actual outcome.

### Historical Retrieval

Use native issue history, Git history and linked PRs to retrieve completed work.

Do not copy every completed issue into the repository.

For portability, compliance or disaster recovery requirements, an occasional explicit export may be justified.

Such exports must be treated as snapshots rather than an alternative active task database.

---

## 22. Artifact Lifecycle Management

Preserve the V2 artifact classification model.

| Category | Examples | Destination |
|---|---|---|
| Production source | Code, configuration, tests | Git |
| Durable knowledge | Architecture, decisions, specifications | Documentation |
| Execution evidence | CI results, benchmark reports | Artifact storage |
| Temporary state | Logs, caches, scratch files | Ignored local storage |

The repository is not an unlimited archive of agent execution.

Prefer storing reproducible methods rather than every execution result.

### Rules

- Ignore generated artifacts by default.
- Track required dependency lockfiles.
- Preserve important non-reproducible evidence.
- Reference execution evidence from issues or PRs.
- Define retention requirements for important evidence.
- Do not rely exclusively on short-lived CI artifacts for critical release records.
- Remove temporary outputs when no longer required.
- Never commit credentials or private environment configuration.

---

## 23. Knowledge Consolidation

The native issue tracker stores execution history.

The repository stores durable institutional knowledge.

These responsibilities must remain distinct.

When completing an issue, determine whether the work produced knowledge that future developers or agents require.

| Discovery | Destination |
|---|---|
| New architectural constraint | Architecture documentation |
| Significant technical decision | ADR |
| Updated product requirement | Specification |
| New installation procedure | README or development guide |
| Runtime compatibility limitation | Compatibility documentation |
| Temporary implementation finding | Issue comment |
| New feature proposal | Backlog issue |
| Test execution output | CI artifact |
| Reproducible verification method | Test source |

Do not rely on future agents searching hundreds of closed issues to discover essential architectural constraints.

Consolidate durable knowledge into its authoritative location.

Do not preserve information merely because an agent generated it.

---

## 24. Repository Garbage Collection

Repository maintenance remains an explicit part of V3.

### Task-Level Maintenance

Before completing each issue:

- Remove temporary outputs generated by the task.
- Consolidate relevant documentation.
- Remove unnecessary duplication.
- Inspect generated files.
- Review the Git diff.
- Verify no unrelated files were modified.

### Milestone-Level Maintenance

At milestone boundaries:

- Review obsolete documentation.
- Review retained experiments.
- Remove unnecessary generated artifacts.
- Review unused dependencies.
- Review package and module boundaries.
- Verify important evidence remains accessible.
- Review stale issues.
- Review unresolved blockers.
- Review milestone completion.
- Archive eligible project items.

Native issue archival replaces manual task-file archival.

Do not create separate archival infrastructure.

---

## 25. Multi-Repository Ecosystem Architecture

For ecosystems consisting of multiple repositories, prefer an organisation-level or group-level project board.

Example:

```mermaid
flowchart TD
    Org[Organisation]
    Org --> Board[Shared Development Project]

    Board --> I1[Repository A Issues]
    Board --> I2[Repository B Issues]
    Board --> I3[Repository C Issues]

    I1 --> R1[Repository A]
    I2 --> R2[Repository B]
    I3 --> R3[Repository C]

    R1 --> P1[Code / Tests / Docs]
    R2 --> P2[Code / Tests / Docs]
    R3 --> P3[Code / Tests / Docs]
```

The organisation-level project provides:

- A unified execution queue.
- Cross-repository dependency visibility.
- Shared milestone context.
- Ecosystem-level prioritisation.
- Shared progress tracking.
- A common human-agent collaboration interface.

Each repository retains:

- Its own source code.
- Its own tests.
- Its own configuration.
- Its own documentation.
- Its own repository-specific AGENTS.md.
- Its own issues and PRs.

### Local Ecosystem Workspace

An agent managing multiple repositories may use a local workspace:

```text
ecosystem-workspace/
├── AGENTS.md
├── PROJECT.md                  # Ecosystem context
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

The workspace-level AGENTS.md defines cross-repository operating rules.

Repository-level instructions define local implementation constraints.

The workspace does not need to become another Git repository unless explicitly justified.

Do not introduce Git submodules solely to represent repositories within the same ecosystem.

Do not introduce another central task board.

---

## 26. PySparky-Specific Application

When applying this architecture to the PySparky ecosystem:

Use the existing GitHub organisation project:

```text
Organisation: PySparky
Project: PySparky development
```

The existing project is the preferred central execution control plane.

Do not create another PySparky development board.

The agent should:

1. Discover the existing organisation project and its identifier.
2. Enumerate accessible PySparky repositories.
3. Inspect existing issues, draft items and PRs.
4. Identify the current ecosystem migration work.
5. Identify missing or duplicated tasks.
6. Refine the existing board where authorised.
7. Associate executable work with the appropriate repository.
8. Establish cross-repository issue relationships.
9. Use the shared project board for ongoing task selection.

Example workspace:

```text
pysparky-workspace/
├── AGENTS.md
├── PROJECT.md
│
├── pysparky-pipeline/
├── <other-existing-repositories>/
└── <approved-new-repositories>/
```

Do not assume that proposed repositories already exist.

Do not create repositories solely because an issue mentions a proposed library.

Discover and verify the actual ecosystem architecture first.

Existing PySparky project decisions, including package boundaries, documentation ownership and mise with native uv tooling, must remain intact unless explicitly superseded.

---

## 27. Migration Procedure

The migration must be incremental, safe and recoverable.

```mermaid
flowchart TD
    A[Inspect V2 project] --> B[Discover native backend]
    B --> C[Verify permissions]
    C --> D[Inventory legacy tasks]
    D --> E[Reconcile existing native issues]
    E --> F[Migrate unresolved work]
    F --> G[Preserve completed history]
    G --> H[Migrate dependencies]
    H --> I[Verify native board]
    I --> J[Update operating instructions]
    J --> K[Cut over authoritative state]
    K --> L[Remove deprecated structures]
    L --> M[Validate V3 workflow]
```

### Phase 1: Inspect

Inspect:

- Git repository configuration.
- Existing AGENTS.md.
- PROJECT.md.
- ROADMAP.md.
- Existing documentation.
- V2 board directories.
- Individual task files.
- Completion indexes.
- Existing native issues.
- Existing native project boards.
- Existing branches and PRs.
- Existing project automations.

Determine which V2 mechanisms have actually been implemented.

Do not assume every repository contains the complete V2 structure.

If no file-based task system exists, skip its migration and adopt V3 directly.

### Phase 2: Establish Baseline

Inventory all legacy tasks and classify them as:

- Backlog.
- Ready.
- In progress.
- Blocked.
- Completed.
- Cancelled.
- Archived.
- Invalid or ambiguous.

Identify:

- Existing task IDs.
- Task dependencies.
- Task ownership.
- Linked implementation branches.
- Validation evidence.
- Existing native issue equivalents.
- Historical Git revisions.
- Uncommitted task information.

Detect missing or duplicate identifiers.

Do not discard uncommitted or historically inaccessible information.

### Phase 3: Discover Native Backend

Identify the authoritative GitHub Project or GitLab Issue Board.

Verify:

- Read permissions.
- Issue creation permissions.
- Issue editing permissions.
- Project board access.
- Project status update permissions.
- Repository access.
- Dependency management capabilities.

Inspect existing automations and state synchronisation.

Determine whether existing project statuses can support the V3 workflow.

Record access blockers before making destructive changes.

### Phase 4: Reconcile Existing Native Issues

Before creating an issue, check whether an equivalent issue already exists.

Match using:

- Legacy task identifiers.
- Explicit issue references.
- Existing migration markers.
- Title and scope.
- Acceptance criteria.
- Linked PRs.
- Existing implementation branches.

Do not assume two issues are equivalent merely because they have similar titles.

Reuse existing issues when they accurately represent the work.

Flag ambiguous matches for review.

### Phase 5: Migrate Active Tasks

Convert unresolved legacy tasks into native issues.

Preserve:

- Goal.
- Context.
- Scope.
- Acceptance criteria.
- Dependencies.
- Priority.
- Ownership.
- Important implementation notes.
- Blockers.
- Validation limitations.

During migration, retain a stable reference to the legacy task.

Example:

```markdown
## Migration Provenance

Legacy task: TASK-012
Source: board/ready/TASK-012-example.md
Source revision: <verified-git-revision>
```

Record the actual revision or source location.

The migration provenance enables duplicate detection and historical retrieval.

Add each migrated issue to the authoritative project board and assign the appropriate state.

Do not create duplicate issues when the migration is rerun.

### Phase 6: Migrate Completed History

Do not blindly convert every archived task into a closed issue.

For completed tasks:

- Reuse existing closed issues and PRs where available.
- Preserve significant historical references.
- Create historical issues only when required for active dependencies, auditability or unresolved context.
- Preserve actual completion outcomes.
- Verify referenced Git revisions are accessible.

Important historical knowledge must be consolidated before removing legacy task files.

For archived dependencies still referenced by active work, either map them to an appropriate historical issue or explicitly document the verified prerequisite outcome.

Do not fabricate native completion dates or historical events.

### Phase 7: Migrate Dependencies

After establishing the native issue identities:

1. Resolve each legacy dependency reference.
2. Map the dependency to its corresponding native issue or verified historical outcome.
3. Create supported native dependency relationships.
4. Preserve explicit issue references where native relationships are unavailable.
5. Verify unresolved prerequisites.
6. Detect invalid and circular relationships.

A temporary migration mapping may be used during execution.

It must not become a permanent secondary task database.

### Phase 8: Update Operating Instructions

Update AGENTS.md to reflect:

- Native backend selection.
- Project discovery.
- Issue-driven execution.
- Task claiming.
- Dependency verification.
- Blocker management.
- Definition of Done.
- PR and MR discipline.
- Native task archival.
- Multi-agent coordination constraints.

Update PROJECT.md only where the engineering management architecture is relevant.

Remove obsolete references to:

```text
board/ready/
board/in-progress/
board/blocked/
board/done/
completed.jsonl
```

Preserve valid product-specific instructions.

Do not copy this entire handoff into AGENTS.md.

Translate it into concise operational instructions.

### Phase 9: Validate Before Cutover

Verify:

- Every unresolved legacy task has a native representation.
- Existing native issues have not been duplicated.
- Acceptance criteria have been preserved.
- Blockers remain visible.
- Existing task ownership is respected.
- Dependencies are valid.
- Completed outcomes remain recoverable.
- The project board represents the intended execution state.
- Required permissions are available.
- Important historical evidence is preserved.

Freeze legacy task-state updates during final reconciliation.

Once verification succeeds, explicitly designate the native backend as authoritative.

Do not operate both task systems indefinitely.

### Phase 10: Remove Deprecated Structures

After successful cutover and required authorisation:

- Remove migrated legacy task files.
- Remove deprecated board directories.
- Remove the completion index.
- Remove obsolete task management scripts.
- Remove redundant task templates.
- Remove outdated documentation references.
- Remove dependencies used solely by deprecated custom management tooling, where safe.

Ensure required historical information remains recoverable through accessible Git history or another appropriate retention mechanism.

Do not remove unrelated implementation files.

Do not rewrite Git history.

### Phase 11: Verify V3 Execution

Verify the complete workflow using real, appropriately authorised project work:

1. Discover an existing issue.
2. Verify its requirements and dependencies.
3. Claim it safely.
4. Implement the required changes.
5. Execute relevant tests.
6. Update documentation.
7. Submit the change through the established Git workflow.
8. Record the outcome.
9. Close the issue when complete.
10. Verify the resulting board state.

Do not create synthetic product tasks solely to demonstrate the architecture.

If no real executable task is available, perform read-only workflow validation and report the remaining verification requirement.

---

## 28. Migration Idempotency and Recovery

Migration operations must be safe to resume.

GitHub and GitLab mutations are remote operations and are not part of the same transaction as local Git changes.

Therefore:

- Check for existing issues before creating new ones.
- Use stable legacy provenance for migrated issues.
- Re-read remote state after important mutations.
- Do not retry uncertain creation requests blindly.
- Preserve successful partial migration results.
- Record incomplete migration operations.
- Do not remove legacy files before verification.
- Do not automatically delete remotely created issues during rollback.
- Do not overwrite unrelated human changes.

If migration fails before cutover, retain the legacy system as authoritative and reconcile remote changes before resuming.

If migration fails after cutover, repair the native system or explicitly authorise a controlled rollback.

Do not silently reactivate both systems.

Temporary migration scripts and mappings may be retained until the migration is accepted.

Remove them afterwards unless they have a demonstrated ongoing purpose.

---

## 29. Local-Only Fallback

The original file-based model remains a valid fallback for projects that genuinely operate without a hosted issue tracker.

However, it is no longer the default architecture.

Use a local backend only when:

- The project is intentionally local-only.
- Offline operation is a permanent requirement.
- Hosted project management is explicitly unavailable or unsuitable.
- The user explicitly selects a local backend.

Keep local task management minimal.

Do not implement both native and filesystem backends as continuously synchronised systems.

Do not build a generic backend abstraction, provider adapter framework or task synchronisation engine merely to support this theoretical portability.

If a local project later adopts GitHub or GitLab, migrate its task state using the procedure defined in this handoff.

---

## 30. Recommended AGENTS.md Template

The resulting AGENTS.md should be concise and operational.

```markdown
# Agent Operating Instructions

## Project Context

Read PROJECT.md and relevant documentation before
implementing changes.

Follow existing repository conventions.

## Project Management

Use the designated native GitHub Project or GitLab
Issue Board as the authoritative execution queue.

Use native issues as work orders.

Do not maintain a parallel local task board.

## Work Selection

Select ready, unblocked issues according to priority,
milestone, ownership and dependency readiness.

Do not execute speculative or already claimed work.

## Execution

1. Discover project context.
2. Select an eligible issue.
3. Verify dependencies and ownership.
4. Claim the issue.
5. Understand the requirements.
6. Implement the smallest coherent change.
7. Run relevant verification.
8. Consolidate durable knowledge.
9. Perform repository hygiene.
10. Submit and complete the work according to the
    repository's authorised delivery workflow.

## Repository Minimalism

Prefer updating existing authoritative files.

Do not introduce unnecessary packages, infrastructure,
dependencies, documentation or generated artifacts.

## Completion

Do not mark an issue complete until its acceptance
criteria, mandatory verification, documentation and
delivery requirements have been satisfied.

Record actual validation outcomes in the issue or PR.

## Blockers

Record unresolved blockers and required intervention
in the native issue tracker.

Do not invent missing requirements.

## Safety

Respect existing work, permissions, branch protection,
review requirements and release policies.

Do not assume issue assignment is an atomic lock.

Do not push, merge, publish or deploy outside established
authorisation.

## Tooling

Prefer official tooling and native ecosystem commands.

Use mise for development environment management where
applicable, while preserving native dependency manifests.
```

Add actual backend identifiers and repository-specific commands during migration.

Do not leave unresolved placeholders in production operating instructions.

---

## 31. Repository Minimalism and Architecture Policy

Retain the architectural principles established in V2.

Before introducing a new file, package, dependency or infrastructure component, determine:

1. Does an existing component already provide this responsibility?
2. Can an existing tool or platform solve the requirement?
3. Does the change introduce duplicate state?
4. Does it create unnecessary maintenance overhead?
5. Is there an actual operational requirement?
6. Does it improve correctness, maintainability or usability?

Prefer:

```text
Native capability
    ↓
Existing tool
    ↓
Simple convention
    ↓
Small targeted implementation
    ↓
Dedicated infrastructure only when justified
```

Do not create a framework merely to enforce a convention.

Do not create an abstraction merely because multiple implementations could theoretically exist.

Do not introduce complexity before the problem has demonstrated its necessity.

---

## 32. Explicit Non-Goals

The following are outside the default V3 scope:

- Custom Kanban applications.
- Custom task management databases.
- Custom task ID generators.
- File-based issue mirrors.
- Bidirectional issue synchronisation.
- Custom completion indexes.
- Custom archival engines.
- Distributed task locking services.
- Generic project management provider frameworks.
- Mandatory custom MCP servers.
- Custom agent orchestration platforms.
- Dedicated project management CLI applications.
- Vector databases for ordinary project documentation.
- Unlimited archives of agent execution logs.
- Duplicate dashboards.

Do not implement these systems unless a concrete requirement cannot reasonably be satisfied using existing capabilities.

---

## 33. Migration Acceptance Criteria

The migration is successful when:

### Project Management

- [ ] An authoritative native project board has been identified.
- [ ] Existing project management infrastructure has been reused.
- [ ] Every unresolved legacy task has a native representation.
- [ ] Native issues are not duplicated.
- [ ] Dependencies are preserved and valid.
- [ ] Ownership and blockers remain discoverable.
- [ ] Completed and cancelled outcomes remain distinguishable.

### Repository

- [ ] AGENTS.md reflects V3.
- [ ] PROJECT.md retains accurate project context.
- [ ] Obsolete file-based management references are removed.
- [ ] Deprecated board structures are removed after verified cutover.
- [ ] Historical knowledge remains recoverable.
- [ ] Existing product functionality is preserved.
- [ ] Existing tests remain operational.
- [ ] No unnecessary management infrastructure has been introduced.

### Agent Operation

- [ ] An agent can discover the project board.
- [ ] An agent can identify eligible work.
- [ ] An agent can inspect dependencies.
- [ ] An agent can coordinate issue ownership.
- [ ] An agent can record progress and blockers.
- [ ] An agent can associate implementation with an issue.
- [ ] An agent can update execution state within authorised boundaries.
- [ ] An agent can determine whether work is genuinely complete.

### Maintainability

- [ ] There is no competing active task datastore.
- [ ] Durable knowledge has clear authoritative locations.
- [ ] Generated artifacts follow lifecycle policies.
- [ ] Completed work remains auditable.
- [ ] The workflow is understandable without prior conversation history.
- [ ] The system does not require a custom orchestration service.

---

## 34. Required Migration Deliverables

Provide the following outcomes:

1. Updated agent operating instructions.
2. Verified native project management backend.
3. Reconciled and migrated active issues.
4. Preserved dependencies and ownership.
5. Preserved relevant historical outcomes.
6. Appropriate native Kanban configuration.
7. Updated documentation and references.
8. Removal of verified obsolete V2 infrastructure.
9. Migration validation results.
10. Outstanding blockers and limitations.

The final migration summary should include:

- Repositories inspected.
- Existing project boards reused.
- Issues created.
- Issues reused.
- Dependencies migrated.
- Historical records preserved.
- Files updated.
- Files removed.
- Verification performed.
- Remaining blockers.
- Important assumptions.

Do not create another permanent report file merely to demonstrate that migration work has been performed.

Record the migration outcome in the relevant migration issue or PR.

---

## 35. Reference Documentation

Use official platform documentation when implementation details require verification.

### GitHub

- https://docs.github.com/en/issues
- https://docs.github.com/en/issues/planning-and-tracking-with-projects
- https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-issue-dependencies
- https://cli.github.com/manual/gh_project
- https://cli.github.com/manual/gh_issue
- https://cli.github.com/manual/gh_pr

### GitLab

- https://docs.gitlab.com/user/project/issue_board/
- https://docs.gitlab.com/api/issues/
- https://docs.gitlab.com/cli/issue/
- https://docs.gitlab.com/cli/issue/board/

Verify provider capabilities, installed CLI versions, authentication requirements and subscription limitations rather than assuming all environments behave identically.

---

## 36. Final Operating Principle

The engineering environment exists to support the product.

It must not become another product that requires continuous maintenance.

Use the filesystem for knowledge.

Use Git for implementation history.

Use native issues for work orders.

Use native project boards for execution state.

Use tests for verification.

Use agents for execution.

Use humans for direction and governance.

Prefer integration over reinvention.

Prefer conventions over frameworks.

Prefer existing infrastructure over custom infrastructure.

Build the product.

Maintain the knowledge.

Manage the lifecycle.

Keep the repository lean.