# Arcleam issue conventions

This repository publishes the shared Bug, Feature and Task issue forms ([`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/)) and machine-readable intake declaration ([`conventions.yml`](conventions.yml)) for Arcleam repositories. Repositories without local `ISSUE_TEMPLATE` overrides inherit these forms from the `conventions` default branch.

## Ownership

- **`arcleam/.github`** owns shared GitHub issue intake forms and issue conventions.
- **`arcleam/foundation`** (`standards/contracts/README.md`) owns documentation and technical-contract policy, schemas and validation.
- **`arcleam/agent-toolkit`** owns portable agent procedures and behavioral evaluations.
- Community health files in `arcleam/.github` govern GitHub issue intake only; agent instructions, pinned digests and skill locks remain repository-owned.

## Forms, labels and relationships

English is the engineering language for issues and forms. Repositories use native GitHub issue types, native planning fields (`Priority`, `Points`, `Start date`, `Target date`), native planning statuses, native close reasons (`not_planned`, `duplicate`), repository milestones and the `product` repository custom property declared in [`conventions.yml`](conventions.yml).

| Type      | Form                                                | Required sections                                   | Optional sections                               |
| --------- | --------------------------------------------------- | --------------------------------------------------- | ----------------------------------------------- |
| `Bug`     | [`bug.yml`](.github/ISSUE_TEMPLATE/bug.yml)         | `What happened`, `Expected`, `Steps`, `Environment` | —                                               |
| `Feature` | [`feature.yml`](.github/ISSUE_TEMPLATE/feature.yml) | `Problem`, `Outcome`, `Acceptance criteria`         | `Technical contract`, `Scope and relationships` |
| `Task`    | [`task.yml`](.github/ISSUE_TEMPLATE/task.yml)       | `Goal`, `Done when`                                 | `Technical contract`, `Scope and relationships` |

- **Labels:** Every repository uses the exact 11 labels in [`conventions.yml`](conventions.yml) (`security`, `accessibility`, `performance`, `docs`, `design`, `ci`, `dependencies`, `i18n`, `needs-owner`, `agent-ready`, `breaking`). Do not add repository-specific, `blocked`, `approved`, `epic`, priority or workflow-status labels.
- **Relationships:** Use native parent / sub-issues for containment, native `blocked_by` / `blocking` dependencies for execution prerequisites, and `owner/repo#N` cross-references for non-blocking context.

## Optional traceability

- **Before readiness:** Leave `Technical contract` and `Scope and relationships` blank for problem reports, discovery, spikes and design work.
- **Implementation-ready work:** Link the canonical contract or specification (`contractId`, repository/path, reviewed commit or revision, applicable acceptance IDs), concise scope boundaries and verification commands rather than copying design narratives into issue bodies. Form fields and labels never self-certify independent review or owner approval.

## Canonical references

- Intake standard and forms: [`conventions.yml`](conventions.yml), [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) (mirrored for parser tests in `arcleam/keel` under `docs/conventions/`)
- Technical-contract and documentation policy: `arcleam/foundation` (`standards/contracts/README.md`)
- Agent procedures and evaluations: `arcleam/agent-toolkit`
