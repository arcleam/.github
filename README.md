# Arcleam issue conventions

This repository publishes the shared Bug, Feature and Task issue forms (`.github/ISSUE_TEMPLATE/`) and machine-readable intake conventions ([conventions.yml](conventions.yml)) for Arcleam repositories.

## Scope and ownership

- **`arcleam/.github`** owns shared GitHub issue intake forms and issue-writing conventions.
- **`arcleam/foundation`** (`standards/contracts/README.md`, `templateVersion: "1.0.0"`, `policyVersion: "1.0.0"`) owns the canonical technical-contract lifecycle policy, metadata schema and structural validation.
- **`arcleam/agent-toolkit`** owns portable procedural skills and behavioral evaluations.
- **Organization community health files do not distribute agent instructions.** Default community files served from `arcleam/.github` govern GitHub issue intake only. Agent instructions, pinned Foundation digests and skill installations remain repository-owned.

## Standard types, required sections and labels

English is the engineering language for issues and forms. Every repository uses native GitHub issue types, native planning fields (`Priority`, `Points`, `Start date`, `Target date`), native planning statuses, native close reasons (`not_planned`, `duplicate`), repository milestones and the `product` repository custom property as declared in [conventions.yml](conventions.yml).

| Type | Form | Required sections | Optional traceability sections |
| --- | --- | --- | --- |
| `Bug` | [bug.yml](.github/ISSUE_TEMPLATE/bug.yml) | `What happened`, `Expected`, `Steps`, `Environment` | — |
| `Feature` | [feature.yml](.github/ISSUE_TEMPLATE/feature.yml) | `Problem`, `Outcome`, `Acceptance criteria` | `Technical contract`, `Scope and relationships` |
| `Task` | [task.yml](.github/ISSUE_TEMPLATE/task.yml) | `Goal`, `Done when` | `Technical contract`, `Scope and relationships` |

Labels follow `label_policy.inventory: exact`: every Arcleam repository carries the exact 11 labels declared in [conventions.yml](conventions.yml) (`security`, `accessibility`, `performance`, `docs`, `design`, `ci`, `dependencies`, `i18n`, `needs-owner`, `agent-ready`, `breaking`). Do not add `blocked`, `approved` or `epic` labels, and do not duplicate native priority or workflow-status taxonomies.

## Technical-contract traceability

The optional `Technical contract` and `Scope and relationships` fields on Feature and Task forms connect implementation-ready issues to canonical specifications without copying entire designs into issue bodies:

- **Before contract readiness (discovery, problem reports, research and design tasks):** Leave optional traceability fields blank. Problem intake, read-only discovery, spikes and design authoring remain creatable before any contract reaches `design-ready`.
- **For implementation-ready work:** Link only the concise traceability coordinates:
  - Canonical contract or specification (`contractId` such as `TC-<SCOPE>-<NNNN>`, repository and path)
  - Relevant revision (reviewed commit SHA or `contractRevision`)
  - Applicable acceptance IDs (for example `AC-01`, `F1-01`..`F1-16`)
  - Concise scope boundaries and non-goals (preserving local execution plans and existing field semantics)
  - Prerequisites (recorded with native `blocked_by` dependencies when tracked as issues)
  - Exact verification commands, checks or empirical receipt references
- **No self-certification:** Filling an issue form field (or applying a label such as `agent-ready`) **cannot** self-certify contract readiness (`design-ready`), independent technical review, `owner-decided`, ADR acceptance or repository-local owner seals. Contract lifecycle states (`draft`, `in-review`, `design-ready`, `owner-decided`, `implemented`, `verified`, `enabled`) are governed strictly by the Foundation technical-contract standard and explicit owner gates.

## Planning relationships: containment vs. blockers vs. related work

Store each planning relationship in its single authoritative GitHub representation:

| Relationship | Authoritative mechanism | Use for | Do not use |
| --- | --- | --- | --- |
| **Containment** | Native parent / sub-issue hierarchy | Decomposing an initiative, feature or workstream into child issues | `epic` labels or ad-hoc hierarchy labels |
| **Execution blockers & prerequisites** | Native `blocked_by` / `blocking` issue dependencies | Prerequisite work that must complete before an issue can start or close | `blocked` labels or prose-only notes without the dependency edge |
| **Related work** | Cross-references (`owner/repo#N`) in body or comments | Context, parallel work, design links or follow-ups that do not block execution | `blocked_by` edges or parent/sub-issue containment |

## Consumer template-override audit

GitHub serves `.github/ISSUE_TEMPLATE/` from the default branch (`conventions`) of public `arcleam/.github` to every public and private organization repository that has no valid local override in `.github/ISSUE_TEMPLATE/`, `docs/ISSUE_TEMPLATE/`, `ISSUE_TEMPLATE/`, `.github/ISSUE_TEMPLATE.md`, `docs/ISSUE_TEMPLATE.md` or `ISSUE_TEMPLATE.md`. Any valid local issue template or chooser configuration replaces the entire shared directory.

Verified on `2026-11-29` across all 15 sibling `arcleam` repositories on their default branches:

| Repository | Default branch | Audited commit | Local issue-template override | Inheritance & required consumer update |
| --- | --- | --- | --- | --- |
| `arcleam/agent-toolkit` | `main` | `484d27abae32` | None | Inherits from `arcleam/.github`; no template action required. |
| `arcleam/ai-engine` | `main` | `3e167665d64e` | None | Inherits from `arcleam/.github`; no template action required. |
| `arcleam/bandshift` | `main` | `c7b23e8be720` | None | Inherits from `arcleam/.github` (has `.github/pull_request_template.md` only, which does not override issue templates); no template action required. |
| `arcleam/design-fidelity-engine` | `main` | `e40f99d921e1` | None | Inherits from `arcleam/.github`; no template action required. |
| `arcleam/email` | `main` | `ed864565762e` | None | Inherits from `arcleam/.github`; no template action required. |
| `arcleam/expressive-toolkit` | `main` | `6fd6d00a62b1` | None | Inherits from `arcleam/.github`; no template action required. |
| `arcleam/foundation` | `main` | `2af72ca7d6fc` | None | Inherits from `arcleam/.github`; no template action required. |
| `arcleam/identity-service` | `main` | `09b31eb88055` | None | Inherits from `arcleam/.github`; no template action required. |
| `arcleam/keel` | `main` | `5afc28b7401c` | None | Inherits from `arcleam/.github` (`docs/conventions/` is not a GitHub override path). Follow-up required after merge to `conventions`: sync `docs/conventions/` reference mirror and test fixtures. |
| `arcleam/knowledge-framework` | `main` | `b569199076fe` | None | Inherits from `arcleam/.github`; no template action required. |
| `arcleam/media-understanding-engine` | `main` | `8b63fd55193a` | None | Inherits from `arcleam/.github`; no template action required. |
| `arcleam/observability` | `main` | `3330f82c1eb0` | None | Inherits from `arcleam/.github`; no template action required. |
| `arcleam/platform` | `main` | `3261ddb47dea` | None | Inherits from `arcleam/.github`; no template action required. |
| `arcleam/repository-context-engine` | `main` | `7ff9bb725384` | None | Inherits from `arcleam/.github`; no template action required. |
| `arcleam/tessera` | `main` | `74a04061132e` | None | Inherits from `arcleam/.github`; no template action required. |

**Audit summary:** 0 of 15 sibling repositories carry a local GitHub issue-template override; all 15 automatically inherit the updated shared forms once merged to `arcleam/.github`'s `conventions` branch. Only `arcleam/keel` requires a follow-up consumer update to refresh its staged reference copy and test fixtures under `docs/conventions/`. Repositories adopting technical-contract agent guidance still update their own repository-owned agent instructions, pinned digests or Toolkit locks separately.
