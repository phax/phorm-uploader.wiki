# Implementation Plan

Phases are ordered by risk; each ends with something runnable.

| # | Phase | Result | Exit criterion |
|---|-------|--------|----------------|
| 0 | Wiring Spring Boot + ph-oton ([[ADR 0004|ADR-0004-Spring-Boot-and-ph-oton]]) | Login page in an executable JAR | Acceptance criteria of ADR 0004 met |
| 1 | Skeleton | Maven project (parent `com.helger:parent-pom`, BOMs for ph-oton, ph-scuba, ph-diver), license header check, CI, Dockerfile | `mvn clean install` green on Java 21 |
| 2 | Security | Login, roles, user management, optional TOTP | Anonymous access to any secure page impossible (test) |
| 3 | Repository registry | Read ph-diver repo config, open repos, repository status page | localfs, http, aws-s3 repositories listed; non-writable ones marked |
| 4 | Browse | Versions, exists, hashes | Matches `scuba versions` / `exists` on the same repo |
| 5 | Validate + upload | Upload with dry-run, expected hash, WORM policy, serialised writes, audit | Release version overwrite refused, SNAPSHOT overwrite allowed, tested |
| 6 | VES status page | One page for add-status, deprecate, validity, latest* | Results identical to CLI on the `phorm/example-repository` |
| 6b | Wizard A: XSD | `.xsd` or ZIP with `main`, in-memory include check via the phive loader, VES generated and uploaded last, re-runnable ([[ADR 0007|ADR-0007-Guided-Rule-Publishing]]) | Generated VES equals the hand-written `order.ves` pattern; passes `VesContentValidator` |
| 6c | Wizard B: Schematron / XSLT | `.sch` or ZIP (includes resolved in memory), `.sch` as is, `.sch` transpiled (ISO / SchXslt / SchXslt2), `.xslt` as is | Generated VES equals the `order-rules.ves` pattern; transpiled result validates the same documents as the `.sch` engine |
| 6d | Base VES from phorm API | List VESIDs from phorm; built-in `requires` only after phorm/ph-scuba changes | Decision on open question 1 |
| 7 | phorm integration | Reload client, result display | Example repository: uploaded VES appears in `/api/get/vesids` after reload |
| 8 | Hardening + docs | Upload limits, CSRF/headers review, backup notes, user documentation on this wiki | Security review done |

Upstream dependencies: see [[Upstream Tasks|Upstream-Tasks]] - U3 before phase 6, U1 and U2 before phase 6c, U4 before phase 6d.

Backlog: `ves add FILE` (raw `.ves` upload), no priority.

## Testing

* Unit tests for `WormPolicy` (qualifier detection incl. `1.0.0-snapshot` casing - ph-diver matches pre-release qualifiers case-insensitively; confirm against `DVRVersion` when implementing).
* Integration tests against a temporary `localfs` repository; reuse `phorm/example-repository` as fixture.
* Cross-check with the CLI: same input, same repository content.
* HTTP/S3: tests with the embedded Jetty approach of ph-diver-repo-http; S3 via a local emulator (to decide).

## Documentation duties

Keep this wiki in sync (Home, Sidebar); add `News-and-noteworthy` once the first version number exists.
