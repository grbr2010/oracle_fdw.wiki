# Contribution Workflow and Process

<cite>
**Referenced Files in This Document**
- [AGENTS.md](file://AGENTS.md)
- [README.oracle_fdw](file://README.oracle_fdw)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)
- [Makefile](file://Makefile)
- [CHANGELOG](file://CHANGELOG)
- [oracle_fdw.control](file://oracle_fdw.control)
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)
- [.github/ci/install-postgres.sh](file://.github/ci/install-postgres.sh)
- [.github/ci/install-oracle-client.sh](file://.github/ci/install-oracle-client.sh)
- [.github/ci/setup-oracle.sh](file://.github/ci/setup-oracle.sh)
- [.github/ci/oracle_setup.sql](file://.github/ci/oracle_setup.sql)
- [.github/ci/start-postgres.sh](file://.github/ci/start-postgres.sh)
- [doc/upgrade-to-fork.md](file://doc/upgrade-to-fork.md)
- [TODO](file://TODO)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)
10. [Appendices](#appendices)

## Introduction
This document describes the contribution workflow for the Oracle FDW project, focusing on how to open branches, prepare changes, run tests, request reviews, handle issues, and participate in releases. It is based on the current repository state: a fork that adds dynamic Oracle query functions while keeping most of the upstream foreign data wrapper behavior.

The project maintains English documentation as the source of truth and requires bilingual updates when editing user-facing documentation. The codebase uses PostgreSQL’s PGXS build system, regression testing against an Oracle service, and GitHub Actions for continuous integration.

## Project Structure
At a high level, the repository contains:

- C extension sources for the Oracle foreign data wrapper.
- SQL extension versioning and upgrade scripts.
- Regression test definitions and expected output files.
- Build configuration through `Makefile` and `oracle_fdw.control`.
- GitHub Actions CI that installs PostgreSQL and Oracle, builds the extension, initializes test data, and runs the regression suite.
- Documentation including installation examples, usage guidance, and fork upgrade instructions.
- Review artifacts describing branch-level changes and security findings.

```mermaid
graph TB
  Repo["Repository Root"]
  Src["C Sources<br/>oracle_fdw.c, oracle_utils.c, oracle_gis.c"]
  Sql["SQL Extension Scripts<br/>oracle_fdw--*.sql"]
  Control["Extension Metadata<br/>oracle_fdw.control"]
  Regress["Regression Tests<br/>sql/, expected/"]
  Make["Build Config<br/>Makefile"]
  Docs["Documentation<br/>README.oracle_fdw, doc/*"]
  Ci["CI Configuration<br/>.github/workflows/*.yml, .github/ci/*"]
  Reviews["Review Artifacts<br/>REVIEW_feature-oracle-query*.md"]
  Changelog["Version History<br/>CHANGELOG"]

  Repo --> Src
  Repo --> Sql
  Repo --> Control
  Repo --> Regress
  Repo --> Make
  Repo --> Docs
  Repo --> Ci
  Repo --> Reviews
  Repo --> Changelog
```

**Diagram sources**
- [Makefile:1-12](file://Makefile#L1-L12)
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)

**Section sources**
- [Makefile:1-12](file://Makefile#L1-L12)
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

## Core Components
For contributors, the most important parts are:

| Area | Responsibility | Key Files |
|---|---|---|
| Extension implementation | Oracle connection, session management, foreign table scanning, dynamic query helpers | `oracle_fdw.c`, `oracle_utils.c`, `oracle_gis.c` |
| Extension packaging | Version metadata, default version, relocatable flag | `oracle_fdw.control` |
| SQL API | Functions created by the extension and upgrade paths | `oracle_fdw--1.2.sql`, `oracle_fdw--1.3.sql`, `oracle_fdw--1.2--1.3.sql`, `oracle_fdw--1.0--1.1.sql`, `oracle_fdw--1.1--1.2.sql` |
| Build system | Module name, object files, DATA scripts, regress targets, Oracle client linkage | `Makefile` |
| Testing | SQL test scripts and expected outputs | `sql/`, `expected/` |
| Continuous integration | Matrix testing across PostgreSQL and Oracle versions | `.github/workflows/ci.yml`, `.github/ci/*` |
| Documentation | User guide and bilingual parity requirements | `README.oracle_fdw`, `doc/upgrade-to-fork.md`, `AGENTS.md` |
| Release history | Per-version bugfixes, enhancements, compatibility notes | `CHANGELOG` |

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [CHANGELOG:1-200](file://CHANGELOG#L1-L200)
- [AGENTS.md:1-17](file://AGENTS.md#L1-L17)

## Architecture Overview
The Oracle FDW extension bridges PostgreSQL tables and views with remote Oracle objects. Contributions usually touch one or more layers:

1. **PostgreSQL layer**: FDW handlers, validators, and new C entry points such as the dynamic query functions.
2. **OCI layer**: Oracle Instant Client calls for connecting, preparing statements, binding parameters, fetching results, and managing savepoints.
3. **SQL layer**: Extension version scripts that create or alter functions and revoke privileges where required.
4. **Test layer**: SQL test cases under `sql/` and expected outputs under `expected/`.
5. **CI layer**: A matrix job that provisions PostgreSQL and Oracle, builds the extension, and runs `make installcheck`.

```mermaid
sequenceDiagram
  participant Dev as "Contributor"
  participant Pg as "PostgreSQL Server"
  participant Fdw as "oracle_fdw Extension"
  participant Oci as "Oracle Instant Client"
  participant Ora as "Oracle Service"

  Dev->>Pg: Install and load oracle_fdw
  Pg->>Fdw: Call handler / validator / function
  Fdw->>Oci: Connect using server mapping
  Oci->>Ora: Open session
  Pg->>Fdw: Execute dynamic query or PL/SQL call
  Fdw->>Oci: Prepare/bind/fetch
  Oci->>Ora: Run statement
  Ora-->>Oci: Return result or error
  Oci-->>Fdw: Result rows or OCI status
  Fdw-->>Pg: PostgreSQL result or error
```

**Diagram sources**
- [README.oracle_fdw:200-450](file://README.oracle_fdw#L200-L450)
- [REVIEW_feature-oracle-query.md:1-120](file://REVIEW_feature-oracle-query.md#L1-L120)
- [REVIEW_feature-oracle-query_f6bac80.md:1-190](file://REVIEW_feature-oracle-query_f6bac80.md#L1-L190)

## Detailed Component Analysis

### Branch Naming and Scope
Branch names should describe the change rather than internal identifiers. The existing feature branch demonstrates the convention:

- Branch: `feature/oracle-query`
- Purpose: add dynamic Oracle query and scalar functions while preserving existing foreign table scan behavior.

Recommended conventions:

| Change Type | Example Branch Name | Guidance |
|---|---|---|
| Feature addition | `feature/oracle-query` | Start with `feature/`, then a short descriptive slug. |
| Bug fix | `fix/oracle-utils-null-rejection` | Use `fix/` for defects; keep it focused on one issue. |
| Documentation update | `docs/bilingual-readme-parity` | Use `docs/`; ensure both English and Russian versions stay synchronized. |
| CI or build improvement | `ci/matrix-oracle-clients` | Use `ci/` or `build/` when only automation or compilation changes. |
| Refactor | `refactor/session-management` | Use `refactor/` when changing internals without external behavior. |

**Section sources**
- [REVIEW_feature-oracle-query.md:1-40](file://REVIEW_feature-ororacle-query.md#L1-L40)
- [REVIEW_feature-oracle-query_f6bac80.md:1-40](file://REVIEW_feature-oracle-query_f6bac80.md#L1-L40)

### Commit Message Standards
Commit messages should be clear enough for maintainers to understand what changed and why. Based on recent commits in this repository:

- `docs: add the procedure for upgrading an existing installation to the fork`
- `docs: describe the new limits and error cases`
- `test: extend the regression suite and regenerate expected output`
- `fix(oracle-utils): reject embedded NUL in returned values`
- `refactor(oracle-fdw): track dml_in_transaction per connection`

Guidelines:

- Use a concise subject line describing the change.
- Optionally scope the change with parentheses after the type, for example `fix(oracle-utils)`.
- Types used in this repository include `docs`, `test`, `fix`, `refactor`.
- Reference related issues or review documents when appropriate.
- Do not mix unrelated changes in one commit.

**Section sources**
- [CHANGELOG:1-200](file://CHANGELOG#L1-L200)

### Code Review Requirements
Code review is central to this project. Review artifacts show the expected depth:

- Review reports identify scope, trust model, correctness risks, security implications, robustness issues, and actionable verification steps.
- Security-sensitive changes require explicit threat modeling.
- Functional gaps between planned features and implemented behavior must be documented.
- Regression failures and unexpected outputs should be investigated before merging.

A pull request should include:

1. A description of the feature or fix.
2. Changes to source code, SQL scripts, and build files.
3. Updated regression tests and regenerated expected outputs where needed.
4. Documentation updates following bilingual parity rules.
5. Notes about backward compatibility and privilege changes.
6. Evidence that CI passes locally or in a forked pipeline.

```mermaid
flowchart TD
  Start["Open Pull Request"] --> Describe["Describe Change and Motivation"]
  Describe --> Tests["Add or Update Tests"]
  Tests --> Docs["Update Documentation"]
  Docs --> Build["Build Locally"]
  Build --> CILocal["Run Regression Suite"]
  CILocal --> Review["Request Review"]
  Review --> Feedback{"Feedback Received?"}
  Feedback -->|Yes| Iterate["Fix Issues and Rebase"]
  Iterate --> Review
  Feedback -->|No| Approve["Approval and Merge"]
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

**Section sources**
- [REVIEW_feature-oracle-query.md:1-120](file://REVIEW_feature-oracle-query.md#L1-L120)
- [REVIEW_feature-oracle-query_f6bac80.md:1-190](file://REVIEW_feature-oracle-query_f6bac80.md#L1-L190)

### Issue Reporting Process
When reporting an issue:

1. State the environment: PostgreSQL version, Oracle server and client versions, operating system, and whether the issue occurs during build, install, or runtime.
2. Provide minimal reproduction steps.
3. Include relevant error messages from PostgreSQL and Oracle.
4. Indicate whether the issue affects the foreign table scan path or the new dynamic query functions.
5. If possible, attach regression test fragments and expected vs actual output.

Good issues distinguish between:

- Build failures.
- Incorrect query results.
- Transaction or savepoint behavior.
- Privilege or security concerns.
- Documentation inconsistencies.

**Section sources**
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [REVIEW_feature-oracle-query.md:120-200](file://REVIEW_feature-oracle-query.md#L120-L200)

### Feature Request Procedures
Feature requests should explain:

- The use case, especially migration from Oracle database links or remote PL/SQL calls.
- Whether the feature needs read-only queries, write-capable functions, or procedures with OUT parameters.
- Compatibility requirements across PostgreSQL and Oracle versions.
- Backward compatibility impact on existing users.
- Test coverage expectations.

The existing `feature/oracle-query` branch illustrates a feature split: it first implements dynamic SELECT-like functionality, while the broader plan also covers PL/SQL blocks and OUT parameters. Contributors should clarify which part of the design they are implementing.

**Section sources**
- [REVIEW_feature-oracle-query.md:40-120](file://REVIEW_feature-oracle-query.md#L40-L120)

### Contributing Bug Fixes
Bug fixes should follow this pattern:

1. Reproduce the defect.
2. Add or expand regression tests under `sql/`.
3. Regenerate expected outputs under `expected/` if the correct behavior changes the output.
4. Implement the fix in the smallest possible scope.
5. Update `CHANGELOG` under the next version heading.
6. Avoid changing unrelated functionality.

Recent changes demonstrate this approach: rejecting embedded NUL bytes in returned values and tracking DML transaction state per connection.

**Section sources**
- [CHANGELOG:1-200](file://CHANGELOG#L1-L200)

### Release Process
Release activities involve three main areas:

#### Version Management
- The extension control file defines the default installed version.
- Extension SQL scripts define each version and upgrade path.
- The Makefile lists DATA scripts so the correct SQL files are packaged.

Current indicators:

- Default version: `1.3`
- Extension scripts: `oracle_fdw--1.2.sql`, `oracle_fdw--1.3.sql`, and upgrade script `oracle_fdw--1.2--1.3.sql`.
- Older compatibility scripts remain present: `oracle_fdw--1.0--1.1.sql`, `oracle_fdw--1.1--1.2.sql`.

#### Changelog Maintenance
- Each release groups changes into bugfixes and enhancements.
- Bugfixes should describe symptoms, affected components, and impact.
- Enhancements should describe new capabilities, limits, and compatibility requirements.
- Recent changelog entries cover dynamic query functions, CI matrix improvements, bind placeholder validation, memory safety, and backward compatibility considerations.

#### Deployment Procedures
- Users install the extension through PostgreSQL’s extension mechanism.
- The fork provides a documented upgrade procedure for replacing an existing installation built from the original repository.
- Privilege changes may require administrators to explicitly grant `EXECUTE` on functions previously available to all roles.

```mermaid
flowchart TD
  Version["Decide New Version"] --> Scripts["Create or Update Extension SQL Scripts"]
  Scripts --> Control["Update Default Version"]
  Control --> Make["Update Makefile DATA List if Needed"]
  Make --> Changelog["Write CHANGELOG Entry"]
  Changelog --> Tests["Run Regression Suite"]
  Tests --> Docs["Update README and Upgrade Guide"]
  Docs --> Release["Publish Release"]
```

**Diagram sources**
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [Makefile:1-12](file://Makefile#L1-L12)
- [CHANGELOG:1-200](file://CHANGELOG#L1-L200)
- [doc/upgrade-to-fork.md:1-200](file://doc/upgrade-to-fork.md#L1-L200)

**Section sources**
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [Makefile:1-12](file://Makefile#L1-L12)
- [CHANGELOG:1-200](file://CHANGELOG#L1-L200)
- [doc/upgrade-to-fork.md:1-200](file://doc/upgrade-to-fork.md#L1-L200)

### Documentation Guidelines
Documentation contributions must observe bilingual parity:

- English documentation is maintained in `README.oracle_fdw`.
- `README.md` is a symlink to `README.oracle_fdw`.
- Russian documentation exists as `README.ru.md`.
- Every documentation change must be applied to both language files in the same commit.
- When adding, changing, removing, or updating options, examples, notes, or links, synchronize both versions.

Additional documentation responsibilities:

- Keep usage examples aligned with actual functions.
- Document new limits, error cases, and privilege requirements.
- Maintain the fork upgrade procedure when deployment behavior changes.
- Avoid leaving documentation out of sync with implementation.

**Section sources**
- [AGENTS.md:1-17](file://AGENTS.md#L1-L17)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [REVIEW_feature-oracle-query.md:1-40](file://REVIEW_feature-oracle-query.md#L1-L40)

### API Reference Maintenance
When extending the SQL API:

1. Add function declarations in the appropriate version script.
2. Create or update upgrade scripts for existing installations.
3. Ensure privilege revocation matches the security model.
4. Update user documentation with argument descriptions, return types, parameter binding rules, and error behavior.
5. Add regression tests covering normal results, empty results, bind parameters, and errors.
6. Record the change in `CHANGELOG`.

The dynamic query surface demonstrates these responsibilities: two read-oriented functions for arbitrary result sets and scalar values, plus functions intended for modifying operations and anonymous PL/SQL blocks.

**Section sources**
- [README.oracle_fdw:200-450](file://README.oracle_fdw#L200-L450)
- [REVIEW_feature-oracle-query.md:1-120](file://REVIEW_feature-oracle-query.md#L1-L120)

### Backward Compatibility Guidelines
Backward compatibility is important because existing installations depend on stable extension versions and public functions.

Guidelines:

- Preserve existing function signatures unless a breaking change is unavoidable.
- Use upgrade scripts to transition behavior safely.
- Keep the existing foreign table scan path unchanged unless specifically fixing a defect.
- Be careful with privilege changes; revoking `PUBLIC` access may break deployments that relied on default grants.
- Document any change in behavior, limits, error messages, or supported PostgreSQL/Oracle versions.

Recent changelog items illustrate backward-compatibility awareness, including rollback fixes, RAW column conversion fixes, cursor leak fixes, and version requirements.

**Section sources**
- [CHANGELOG:1-200](file://CHANGELOG#L1-L200)
- [REVIEW_feature-oracle-query_f6bac80.md:1-190](file://REVIEW_feature-oracle-query_f6bac80.md#L1-L190)

### CI/CD Pipeline Configuration
The CI pipeline runs on every push and pull request. Its responsibilities are:

- Check out the repository.
- Install PostgreSQL and PostGIS headers.
- Install Oracle Instant Client basic and SDK packages.
- Build and install `oracle_fdw`.
- Initialize the Oracle test schema and privileges.
- Start PostgreSQL.
- Run `make installcheck`.
- Collect logs and artifacts on failure.

```mermaid
flowchart TD
  Trigger["Push or Pull Request"] --> Checkout["Checkout Repository"]
  Checkout --> PgInstall["Install PostgreSQL and PostGIS"]
  PgInstall --> IcInstall["Install Oracle Instant Client"]
  IcInstall --> Build["Build and Install oracle_fdw"]
  Build --> OracleSetup["Initialize Oracle Test Schema"]
  OracleSetup --> PgStart["Start PostgreSQL"]
  PgStart --> Regress["Run make installcheck"]
  Regress --> Diagnostics{"Tests Passed?"}
  Diagnostics -->|Yes| Success["CI Passes"]
  Diagnostics -->|No| Collect["Collect Logs and Artifacts"]
  Collect --> Fail["CI Fails"]
```

**Diagram sources**
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [.github/ci/install-postgres.sh:1-12](file://.github/ci/install-postgres.sh#L1-L12)
- [.github/ci/install-oracle-client.sh:1-20](file://.github/ci/install-oracle-client.sh#L1-L20)
- [.github/ci/setup-oracle.sh:1-17](file://.github/ci/setup-oracle.sh#L1-L17)
- [.github/ci/oracle_setup.sql:1-12](file://.github/ci/oracle_setup.sql#L1-L12)
- [.github/ci/start-postgres.sh:1-11](file://.github/ci/start-postgres.sh#L1-L11)

**Section sources**
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [.github/ci/install-postgres.sh:1-12](file://.github/ci/install-postgres.sh#L1-L12)
- [.github/ci/install-oracle-client.sh:1-20](file://.github/ci/install-oracle-client.sh#L1-L20)
- [.github/ci/setup-oracle.sh:1-17](file://.github/ci/setup-oracle.sh#L1-L17)
- [.github/ci/oracle_setup.sql:1-12](file://.github/ci/oracle_setup.sql#L1-L12)
- [.github/ci/start-postgres.sh:1-11](file://.github/ci/start-postgres.sh#L1-L11)

### Automated Testing Requirements
Contributors must ensure:

- The extension builds successfully with the selected PostgreSQL and Oracle client versions.
- All regression tests pass.
- Expected outputs match the current PostgreSQL and Oracle behavior.
- New SQL tests cover normal flows, edge cases, and error conditions.
- Changes do not silently alter unrelated expected output.

The Makefile defines the regression targets, and the CI matrix exercises at least two Oracle configurations. Contributors should verify that their changes do not break either configuration.

**Section sources**
- [Makefile:1-12](file://Makefile#L1-L12)
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)

### Contributor Onboarding
New contributors should:

1. Clone the repository.
2. Read `README.oracle_fdw` to understand the extension’s purpose and objects.
3. Install PostgreSQL and Oracle dependencies.
4. Build the extension using `make` with the correct `ORACLE_HOME` and `PG_CONFIG`.
5. Install the extension and run `make installcheck`.
6. Inspect `regression.out` and `regression.diffs` if tests fail.
7. Follow bilingual documentation rules before submitting changes.
8. Ask questions in the repository’s discussion channels or issue tracker.

If you want to set up a containerized development environment, the `TODO` list mentions a Docker image as a desired future enhancement.

**Section sources**
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [Makefile:1-42](file://Makefile#L1-L42)
- [AGENTS.md:1-17](file://AGENTS.md#L1-L17)
- [TODO:1-20](file://TODO#L1-L20)

### Communication Channels and Community Guidelines
Community participation should follow these principles:

- Use issues for bugs, questions, and feature proposals.
- Use pull requests for concrete changes.
- Keep discussions focused on technical correctness, security, performance, and backward compatibility.
- Respect reviewer feedback and iterate until changes are safe and complete.
- Avoid merging changes that leave documentation out of sync.
- Treat security-related findings seriously, especially around arbitrary SQL execution and role privileges.

**Section sources**
- [AGENTS.md:1-17](file://AGENTS.md#L1-L17)
- [REVIEW_feature-oracle-query_f6bac80.md:1-190](file://REVIEW_feature-oracle-query_f6bac80.md#L1-L190)

### Templates and Examples

#### Template: Feature Addition
Use this template when proposing a new capability:

- Summary: One sentence describing the feature.
- Motivation: Why users need it and what problem it solves.
- Scope: Which components are affected.
- Implementation Notes: C changes, SQL changes, transaction behavior, privilege model.
- Compatibility: Breaking changes, deprecations, and upgrade steps.
- Tests: SQL test cases and expected outputs.
- Documentation: Updates to README and upgrade guide.
- CI: Matrix versions tested.

Example scenario based on the repository:

- Adding `oracle_query` and `oracle_scalar` to support dynamic Oracle queries.
- Later phases should consider `oracle_call` and `oracle_exec` for DML and OUT parameters.

**Section sources**
- [REVIEW_feature-oracle-query.md:1-120](file://REVIEW_feature-oracle-query.md#L1-L120)
- [README.oracle_fdw:200-450](file://README.oracle_fdw#L200-L450)

#### Template: Bug Fix
Use this template for defect repairs:

- Symptom: What the user sees.
- Environment: PostgreSQL, Oracle, OS, and configuration.
- Reproduction: Minimal SQL or steps.
- Root Cause: High-level explanation.
- Fix: What was changed and why.
- Tests: Added or updated regression cases.
- Backward Compatibility: Any risk to existing installations.

Example scenarios from recent history:

- Rejecting embedded NUL bytes in returned values.
- Fixing RAW column conversion to `bytea`.
- Tracking DML transaction state per connection.

**Section sources**
- [CHANGELOG:1-200](file://CHANGELOG#L1-L200)

#### Template: Documentation Update
Use this template for documentation work:

- Change: What documentation section was added, modified, or removed.
- Language Impact: Confirm both English and Russian files were updated.
- Accuracy: Verify examples and links still match the code.
- Accessibility: Explain concepts clearly for non-experts.

**Section sources**
- [AGENTS.md:1-17](file://AGENTS.md#L1-L17)

#### Template: CI or Build Improvement
Use this template for automation changes:

- Goal: What the CI or build change improves.
- Dependencies: PostgreSQL, Oracle client, OS packages.
- Matrix: Versions tested.
- Failure Handling: How diagnostics are collected.
- Local Reproduction: Steps to reproduce CI behavior locally.

**Section sources**
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)

## Dependency Analysis
The extension depends on several layers:

```mermaid
graph TB
  PgExt["PostgreSQL Extension Framework"]
  MakefileNode["Makefile"]
  ControlNode["oracle_fdw.control"]
  Csrc["C Source Files"]
  SqlScripts["Extension SQL Scripts"]
  RegTests["Regression Tests"]
  ExpectedOut["Expected Outputs"]
  GithubCi["GitHub Actions CI"]
  PgSvc["PostgreSQL Server"]
  OracleClient["Oracle Instant Client"]
  OracleSrv["Oracle Service"]

  MakefileNode --> PgExt
  ControlNode --> PgExt
  Csrc --> PgExt
  SqlScripts --> PgExt
  RegTests --> ExpectedOut
  GithubCi --> MakefileNode
  GithubCi --> PgSvc
  GithubCi --> OracleClient
  PgExt --> OracleClient
  OracleClient --> OracleSrv
```

**Diagram sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)

Key dependency relationships:

- `Makefile` defines the module, object files, data scripts, regression targets, and Oracle library linkage.
- `oracle_fdw.control` declares the extension’s default version and runtime metadata.
- CI installs PostgreSQL and Oracle dependencies, builds the extension, and runs the regression suite defined in `Makefile`.
- Regression tests depend on a running Oracle service and preconfigured test schema.

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)

## Performance Considerations
Contributors should be mindful of:

- Remote round trips: Dynamic queries can reduce multiple remote calls into fewer network exchanges, but large result sets still incur transfer cost.
- Memory use: Materializing result sets can spill to disk; contributors should avoid unbounded memory growth.
- Bind parameter validation: Correct placeholder checks prevent unnecessary Oracle errors and improve debugging.
- Transaction and savepoint behavior: Incorrect nesting can cause unintended remote commits or lost rollbacks.
- Read-only transactions: The extension should respect PostgreSQL read-only semantics when possible.

These considerations appear throughout the review artifacts and changelog entries, especially around dynamic query materialization, buffer limits, placeholder validation, and transaction state tracking.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common contributor problems and resolutions:

| Problem | Likely Cause | Resolution |
|---|---|---|
| CI fails only on one Oracle configuration | Output varies by PostgreSQL or Oracle version | Compare `regression.out` and `regression.diffs`; update expected outputs only when behavior changes intentionally. |
| Oracle setup fails | Missing privileges or wrong service name | Verify `ORACLE_SERVICE`, SCOTT schema creation, and `v$sql` / `v$sql_plan` grants. |
| Extension loads but Oracle connection fails | Wrong `ORACLE_HOME`, missing Instant Client libraries, or incorrect `TWO_TASK` | Confirm Instant Client installation, shared library configuration, and environment variables. |
| Regression test passes locally but fails in CI | Different PostgreSQL or Oracle version | Align local test matrix with CI matrix entries. |
| Bilingual documentation check fails | English and Russian files are out of sync | Apply matching changes to both files in one commit. |

Useful diagnostic files produced by CI:

- `regression.out`: full test log.
- `regression.diffs`: differences between expected and actual output.
- `pgdata.log`: PostgreSQL server log.
- `oracle-container.log`: Oracle service container log.

**Section sources**
- [.github/workflows/ci.yml:80-125](file://.github/workflows/ci.yml#L80-L125)
- [.github/ci/setup-oracle.sh:1-17](file://.github/ci/setup-oracle.sh#L1-L17)
- [.github/ci/start-postgres.sh:1-11](file://.github/ci/start-postgres.sh#L1-L11)
- [AGENTS.md:1-17](file://AGENTS.md#L1-L17)

## Conclusion
Contributing to Oracle FDW involves disciplined branching, clear commit messages, thorough testing, bilingual documentation, and careful review. The project combines a mature PostgreSQL foreign data wrapper with additional dynamic Oracle query capabilities, making security, transaction correctness, and backward compatibility especially important. Successful contributions align with the existing CI matrix, regression framework, and release practices, and they document changes in both code and user-facing materials.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Appendix A: Quick Checklist for a Pull Request
- [ ] Branch name follows the recommended convention.
- [ ] Commit message explains the change and its scope.
- [ ] Code compiles with PostgreSQL and Oracle dependencies.
- [ ] Regression tests pass locally.
- [ ] Expected outputs are regenerated only when behavior intentionally changes.
- [ ] Documentation is updated in both languages.
- [ ] Privilege and compatibility impacts are documented.
- [ ] CI passes or known failures are explained.
- [ ] Review feedback is addressed.

[No sources needed since this section provides general guidance]

### Appendix B: Related Repository Artifacts
- Fork README and usage examples.
- Fork upgrade procedure.
- Review reports for the dynamic query branch.
- Changelog entries for recent bugfixes and enhancements.
- CI configuration for PostgreSQL and Oracle matrix testing.

**Section sources**
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [doc/upgrade-to-fork.md:1-200](file://doc/upgrade-to-fork.md#L1-L200)
- [REVIEW_feature-oracle-query.md:1-200](file://REVIEW_feature-oracle-query.md#L1-L200)
- [REVIEW_feature-oracle-query_f6bac80.md:1-190](file://REVIEW_feature-oracle-query_f6bac80.md#L1-L190)
- [CHANGELOG:1-200](file://CHANGELOG#L1-L200)
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)