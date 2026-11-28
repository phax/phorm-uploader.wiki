# Open Questions

## Decided

| Question | Decision |
|----------|----------|
| `.status` files and WORM | Exempt, mutable by definition ([[ADR 0003|ADR-0003-WORM-Policy]]) |
| Meaning of SNAPSHOT | Version qualifier (`1.0.0-SNAPSHOT`) |
| Spring Boot with ph-oton | Works ([[ADR 0004|ADR-0004-Spring-Boot-and-ph-oton]]) |
| Versions | Spring Boot 4.2.0, ph-oton 10.9.0 (as phoss-ap), ph-schematron 11.x |
| Roles / TOTP | `viewer`, `uploader`, `admin` / optional per user |
| Wizards | Separate wizards for XSD and Schematron/XSLT, no EDIFACT, base VES via phorm API (resolution limit: open question 1), transpiler ISO / SchXslt / SchXslt2, default SchXslt2 ([[ADR 0007|ADR-0007-Guided-Rule-Publishing]]) |
| ZIP uploads | XSD and Schematron wizards accept ZIPs; includes/imports resolved in memory |
| Resource names | `<artifact>-xsd`, `<artifact>-sch`; `-xslt` when transpiled (then only the XSLT is uploaded, no source `.sch`) |
| `ves add FILE` | Later, no priority |
| Status operations | Only for VES of the selected repository, never built-in; deprecation is revertible |
| Upload limit | Configurable, starts at 10 MB; ZIP limits via ph-commons `ZipWalkerSettings` |
| `--allow-unknown-extension`, reload | Not exposed; reload as button plus optional auto-reload |
| Preprocessed Schematron from a ZIP | Accepted (includes and abstract patterns resolved; hash of the original ZIP in the audit log) |
| Single-file XSLT | Accepted: no `xsl:include` / `xsl:import` |
| Missing in-memory conversion / ZIP resolution / deprecation revert | Tracked as [[Upstream Tasks|Upstream-Tasks]] U1 to U3 |
| Built-in VESID list | From `GET /api/get/vesids` (IDs only) |
| Phive Schematron ZIP scope | Reusable resolver class only |
| ZIP limits | Separate configuration for phorm and the uploader, default values aligned (50 MB unzipped, 10,000 entries as phive's `DefaultVESLoaderXSD`) |
| phorm-client | To be used and extended by the uploader (U5) |
| Docker image name | `phorm-uploader` |
| Dry-run preview, pre-flight validation | Yes: wizards show files, hashes and existing/new status, and validate before the commit |
| Test a rule before upload | No: would need a temporary second phorm repository with delete rights |
| Audit | Use the audit support of ph-oton |
| Version suggestion | Yes: next major, minor and micro |
| Clone as new version | Yes, named "form prefill" |
| Deprecation view | Yes, on the status page |
| Reload feedback | Yes: `added` / `removed` VESIDs after commit |
| Health | `/ping` = health check, `/ready` = readiness check, like phoss-smp (what `/ready` verifies: open question 1) |
| Read-only API token for CI | Not wanted for now: would need a mock phorm in CI and starts a general REST API topic |

## Open

| # | Question | Impact | Current assumption |
|---|----------|--------|--------------------|
| 1 | What does `/ready` verify? | Phase 8 | Ready when (a) the repository configuration was read and at least one repository is open and (b) the user and audit data of ph-oton is usable. Not part of it: phorm reachability (the uploader can write without phorm; coupling to it would take the uploader out of rotation during a phorm outage, the pattern the [phoss-smp readiness page](https://github.com/phax/phoss-smp/wiki/Readiness-API) warns against) and the writability of individual repositories (shown on the repository status page). Time limit configurable, JSON `{"ready":true/false}` with HTTP 200/503, no reason disclosed. phorm's own readiness (U6, U7) is shown on the status page |
