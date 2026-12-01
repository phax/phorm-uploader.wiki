# Open Questions

## Decided

| Question | Decision |
|----------|----------|
| `.status` files and WORM | Exempt, mutable by definition ([[ADR 0003\|ADR-0003-WORM-Policy]]) |
| Extension casing | Lowercased in the repository key (`My.XSD` becomes `.xsd`), decided by the owner; the CLI keeps it as given |
| `add-status` on an existing `.status` | The UI replaces it (history included), decided by the owner; the page warns upfront; no `--overwrite` needed because status files are mutable |
| Reload role | A separate role `publisher` (the administrators have it too); the role `uploader` alone cannot reload phorm manually, decided by the owner |
| Single XSD with `import schemaLocation` (e.g. `xml.xsd`) | Refused, a ZIP is needed; confirmed by the owner |
| Meaning of SNAPSHOT | Version qualifier (`1.0.0-SNAPSHOT`) |
| Spring Boot with ph-oton | Works ([[ADR 0004\|ADR-0004-Spring-Boot-and-ph-oton]]) |
| Versions | Spring Boot 4.2.0, ph-oton 10.9.0 (as phoss-ap), ph-schematron 11.x |
| Roles / TOTP | `viewer`, `uploader`, `admin` / optional per user |
| Wizards | Separate wizards for XSD and Schematron/XSLT, no EDIFACT, base VES via phorm API (resolution limit: open question 1), transpiler ISO / SchXslt / SchXslt2, default SchXslt2 ([[ADR 0007\|ADR-0007-Guided-Rule-Publishing]]) |
| ZIP uploads | XSD and Schematron wizards accept ZIPs; includes/imports resolved in memory |
| Resource names | `<artifact>-xsd`, `<artifact>-sch`; `-xslt` when transpiled (then only the XSLT is uploaded, no source `.sch`) |
| `ves add FILE` | Later, no priority |
| Status operations | Only for VES of the selected repository, never built-in; deprecation is revertible |
| Upload limit | Configurable, starts at 10 MB; ZIP limits via ph-commons `ZipWalkerSettings` |
| `--allow-unknown-extension`, reload | Not exposed; reload as button plus optional auto-reload |
| Preprocessed Schematron from a ZIP | Accepted (includes and abstract patterns resolved; hash of the original ZIP in the audit log) |
| Single-file XSLT | Accepted: no `xsl:include` / `xsl:import` |
| Missing in-memory conversion / ZIP resolution / deprecation revert | Tracked as [[Upstream Tasks\|Upstream-Tasks]] U1 to U3 |
| Built-in VESID list | From `GET /api/get/vesids` (IDs only) |
| Phive Schematron ZIP scope | Reusable resolver class only |
| ZIP limits | Separate configuration for phorm and the uploader, default values aligned (50 MB unzipped, 10,000 entries as phive's `DefaultVESLoaderXSD`) |
| phorm-client | Used and extended by the uploader (U5); release 1.1.0 is used |
| Docker image name | `phorm-uploader` |
| Dry-run preview, pre-flight validation | Yes: wizards show files, hashes and existing/new status, and validate before the commit |
| Test a rule before upload | No: would need a temporary second phorm repository with delete rights |
| Audit | Use the audit support of ph-oton |
| Version suggestion | Yes: next major, minor and micro |
| Clone as new version | Yes, named "form prefill" |
| Deprecation view | Yes, on the status page |
| Reload feedback | Yes: `added` / `removed` VESIDs after commit |
| Health | `/ping` = health check, `/ready` = readiness check, like phoss-smp (scope: see next row) |
| Scope of `/ready` | Ready when the repository configuration was read, at least one repository is open and the ph-oton user and audit data is usable; phorm reachability and the writability of single repositories are not part of it (shown on the status pages); JSON `{"ready":true/false}`, HTTP 200/503, no reason, configurable time limit |
| Read-only API token for CI | Not wanted for now: would need a mock phorm in CI and starts a general REST API topic |
| Real phorm 3.0.0 (former question 19) | Verified on 2026-12-01 with the Docker image `phelger/phorm-arm64:3.0.0`: phorm started against an empty repository (no `toptoc-diver.xml`) and became ready, the uploader published an XSD (VES and resource), its auto-reload added the VES, and phorm validated a valid and an invalid XML with it ([[Deployment]]) |
| Base VES input (former question 8) | A searchable select list (Select2) grouped into the VES of the repository and the rule sets built into phorm; any other `groupID:artifactID:version` can be typed and confirmed. The native `<datalist>` was replaced because browsers handle it differently. |
| ZIP limits in ph-scuba (former question 12) | Resolved with ph-scuba 1.2.1 ([ph-scuba#4](https://github.com/phax/ph-scuba/issues/4)): the limits `phorm.uploader.upload.zip.*` are passed per uploader (`ScubaUploaderSettings.setZipWalkerSettings`) to every content check and upload, not set process wide |

## Open

| # | Question | Impact | Current assumption |
|---|----------|--------|--------------------|
| 2 | Two-step upload (temporary file) so that the SNAPSHOT confirmation does not need a second file selection? | Upload UX | One step with a confirmation checkbox |
| 3 | Should the Upload page require only a role from the group assignment or also the admin shortcut? | Upload | `uploader` role; the administrators group has it |
| 6 | Should a hash mismatch of a `.status` file block changes (`PhiveUploader.setFailOnStatusHashMismatch`)? | VES status page | Warn and continue, as the CLI does by default |
| 9 | Wizard A: VES metadata entries, classifier, `catalog` / `precondition` options of an XSD? | Wizard A | Not offered |
| 10 | Wizard A: the uploaded file is held in the HTTP session (max. upload size) between check and publish; a temporary file instead? | Wizard A | Session |
| 13 | Wizard B: transpiled SchXslt / SchXslt2 XSLT differs per run (generated ids), so a re-run cannot rely on an identical SHA-256 | Wizard B | Every transpiled XSLT starts with a header comment (input SHA-256, engine, ph-schematron version); an existing XSLT with the same header counts as present |
| 14 | Pinned ph-schematron 11.1.0-SNAPSHOT (needed for #205); a release containing it is required before a release of the uploader | Release | Snapshot for now |
| 15 | ph-schematron engines cache compiled results by resource ID; check that phorm never reuses an ID for different content | Wizard B | The uploader derives IDs from the content hash |
| 17 | Must the uploader's repository IDs match phorm's? phorm reloads all repositories with one call; the mapping is a plain list `phorm.uploader.phorm.repositories` of phorm-backed repositories | phorm reload | Plain list, phorm repository ID shown for information |
| 18 | `auto-reload=true` with an empty `repositories` list reloads nothing (the page says why); alternative: treat all repositories as phorm-backed | phorm reload | Reload nothing |
| 20 | Referrer policy is `same-origin` (conservative guess); `no-referrer` or `strict-origin-when-cross-origin` instead? | Phase 8 | `same-origin` |
| 21 | Validate and probe forms also require the CSRF token, although they write nothing | Phase 8 | Uniform rule |
| 22 | CI runs the full test suite on pull requests (about a minute) | CI | Full suite |
