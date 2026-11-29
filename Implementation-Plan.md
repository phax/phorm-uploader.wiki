# Implementation Plan

Phases are ordered by risk; each ends with something runnable.

| # | Phase | Result | Exit criterion |
|---|-------|--------|----------------|
| 0 | Wiring Spring Boot + ph-oton ([[ADR 0004\|ADR-0004-Spring-Boot-and-ph-oton]]) | Login page in an executable JAR | Acceptance criteria of ADR 0004 met - **done** |
| 1 | Skeleton | Maven project (parent `com.helger:parent-pom`, BOMs for ph-oton, ph-scuba, ph-diver), license header check, CI, Dockerfile | `mvn clean install` green on Java 21 - **done** (CI not yet) |
| 2 | Security | Login, roles, user management, optional TOTP | Anonymous access to any secure page impossible (test) - **done** except optional TOTP |
| 3 | Repository registry | Read ph-diver repo config, open repos, repository status page | localfs, http, aws-s3 repositories listed; non-writable ones marked - **done** (optional active probe for http/aws-s3 in phase 4) |
| 4 | Browse | Versions, exists, hashes | Matches `scuba versions` / `exists` on the same repo - **done** |
| 5 | Validate + upload | Upload with dry-run, expected hash, WORM policy, serialised writes, audit via the ph-oton audit support | Release version overwrite refused, SNAPSHOT overwrite allowed, tested - **done** |
| 6 | VES status page | One page for add-status, deprecate, revert deprecation, validity, latest*; deprecation view (deprecated VES, validity dates, active VES that still `requires` a deprecated one) | Results identical to CLI on the `phorm/example-repository` - **done** |
| 6b | Wizard A: XSD | `.xsd` or ZIP with `main`, in-memory include check via the phive loader, VES generated and uploaded last, re-runnable, dry-run preview and pre-flight validation before the commit, version suggestion (major / minor / micro), form prefill from an existing VES ([[ADR 0007\|ADR-0007-Guided-Rule-Publishing]]) | Generated VES equals the hand-written `order.ves` pattern; passes `VesContentValidator` - **done** |
| 6c | Wizard B: Schematron / XSLT | `.sch` or ZIP (includes resolved in memory), `.sch` as is, `.sch` transpiled (ISO / SchXslt / SchXslt2), `.xslt` as is | Generated VES equals the `order-rules.ves` pattern; transpiled result validates the same documents as the `.sch` engine - **done** except ZIP includes (U9) |
| 6d | Base VES from phorm API | List VESIDs from phorm; built-in `requires` through the phive resolver hook (U4a-c, done) | Uploaded VES with built-in `requires` passes `VesContentValidator` and loads in phorm - **done** (tested against a fake phorm only) |
| 7 | phorm integration | Reload client, result display of `added` / `removed` VESIDs after every commit; configuration property `phorm.uploader.phorm.max-response-size` (default 10 MB, passed to phorm-client, U8) | Example repository: uploaded VES appears in `/api/get/vesids` after reload - **done** (tested against a fake phorm only) |
| 8 | Hardening + docs | `/ping` (health check) and `/ready` (readiness check) endpoints, modelled on phoss-smp, upload limits, CSRF/headers review, backup notes, user documentation on this wiki | Security review done - **code done** (CSRF, headers, `/ping`, `/ready`, CI, fail-fast default password, Browse lock); user documentation on this wiki; backup notes in [[Operations]]; formal security review open |

Upstream dependencies: see [[Upstream Tasks|Upstream-Tasks]] - all resolved except U9 (ZIP includes in Wizard B).

Backlog: `ves add FILE` (raw `.ves` upload), no priority.

Not planned: testing a rule against a sample document before upload (needs a temporary second phorm repository with delete rights, conflicts with WORM); read-only API token for CI (would open a general REST API topic, not wanted for now).

## Testing

* Unit tests for `WormPolicy` (qualifier detection incl. `1.0.0-snapshot` casing - ph-diver matches pre-release qualifiers case-insensitively; confirm against `DVRVersion` when implementing).
* Integration tests against a temporary `localfs` repository; reuse `phorm/example-repository` as fixture.
* Cross-check with the CLI: same input, same repository content.
* HTTP/S3: tests with the embedded Jetty approach of ph-diver-repo-http; S3 via a local emulator (to decide).

## Bilingual user interface

German and English texts for all own pages, the menu, the header and the messages of the services, with the text enums of [[ADR 0008|ADR-0008-Bilingual-UI-Texts]] - **done** (2026-11-30).
The text enums are checked by `TextEnumsTest`; every page has a test with `locale=de_DE`.

## Documentation duties

Keep this wiki in sync (Home, Sidebar); add `News-and-noteworthy` once the first version number exists.
