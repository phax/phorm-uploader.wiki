# Upstream Tasks

Changes in other projects that this project depends on.
Each task names the blocking phase of the [[Implementation Plan|Implementation-Plan]]; the Status column links the GitHub issue (created 2026-11-27) and the state as of 2026-11-29.
phorm 3.0.0 and phorm-client 1.1.0 are released (2026-11-29); the uploader uses phorm-client 1.1.0 (no longer a SNAPSHOT).

| # | Project | Task | Blocks | Status |
|---|---------|------|--------|--------|
| U1 | phive | Reusable resolution of a Schematron in a ZIP | Wizard B ZIP upload (6c) | Resolved: [phive#40](https://github.com/phax/phive/issues/40) (phive 12.4.0) |
| U2 | ph-schematron | Unified in-memory Schematron to XSLT conversion | Wizard B transpile mode (6c) | Resolved: [ph-schematron#205](https://github.com/phax/ph-schematron/issues/205) (commit `7b9aed04`) |
| U3 | ph-scuba-phive (and ph-scuba-cli) | Revert a VES deprecation | VES status page (6) | Resolved: [ph-scuba#2](https://github.com/phax/ph-scuba/issues/2) (commit `44bffc0`) |
| U4a-c | phive, phorm, ph-scuba-phive | Requirement resolver hook for built-in VES (Option B; Option A "phorm as `IRepoStorage`" assessed, not recommended) | Base VES from phorm (6d) | [phive#41](https://github.com/phax/phive/issues/41) (U4a, resolved), [phorm#24](https://github.com/phax/phorm/issues/24) (U4b, resolved, commit `15e2410`), [ph-scuba#3](https://github.com/phax/ph-scuba/issues/3) (U4c, resolved, commit `44bffc0`) |
| U5 | phorm-client | Admin APIs, `getRepositoryID ()`, BOM alignment | phase 7 and 6d | Resolved: [phorm-client#1](https://github.com/phax/phorm-client/issues/1) (commit `1b92799`) |
| U6 | phorm | Readiness API `GET /ready` (phorm has only `/ping` and `/status`) | phase 8 (phorm status on the status page) | Resolved: [phorm#26](https://github.com/phax/phorm/issues/26) (commit `0d9a590`) |
| U7 | phorm-client | `isReady ()` for the phorm readiness API | phase 8 | Resolved: [phorm-client#2](https://github.com/phax/phorm-client/issues/2) (commit `73ea81e`) |
| U8 | phorm-client | Maximum response size (default 10 MB) instead of the deprecated `EntityUtils.toByteArray` | phase 7 (the uploader sets it from `phorm.uploader.phorm.max-response-size`) | Resolved: [phorm-client#3](https://github.com/phax/phorm-client/issues/3) (commit `d539d75`) |
| U9 | ph-schematron | Forward-port commit 31c4f667 (include resolver gets the including resource, only on `v10`) to master (11.x); needed for ZIP includes in Wizard B | phase 6c (ZIP with `<include>`) | Closed upstream on 2026-11-30: [ph-schematron#207](https://github.com/phax/ph-schematron/issues/207); the 3 tests of the uploader that are disabled for it are still to be re-checked |
| U10 | ph-scuba | `ZipContentValidator` ignores the folder `__MACOSX/` of ZIPs created on macOS (the uploader removes it from XSD ZIPs itself until then) | Publish XSD with a ZIP from macOS | Open: [ph-scuba#5](https://github.com/phax/ph-scuba/issues/5) |
| U11 | ph-scuba-phive | `SPDXHelper` lists all SPDX licenses (the uploader reads the resource `external/codelists/spdx.xml` itself until then) | SPDX drop-down of the wizards | Open: [ph-scuba#6](https://github.com/phax/ph-scuba/issues/6) |

## U1 - phive: Schematron in ZIP (reusable)

Owner decision: the include resolution for a Schematron in a ZIP is provided in phive, so that it is reusable (the uploader and others use it).

* Verified starting points:
  * `DefaultVESLoaderXSD` already reads a ZIP into memory (`ZipWalker`, `ZipWalkerSettings`, no nested ZIPs, defaults 50 MB unzipped / 10,000 entries, static setters) and resolves XSD includes from it.
  * `DefaultVESLoaderSchematron` supports only the resource types `sch` and `xslt`.
  * `PSReader` accepts an `ISchematronIncludeResolver` (`IReadableResource getResolvedSchematronResource (String sHref)`), `SchematronFilePreprocessor` produces a Schematron with includes and abstract patterns resolved.
* Proposed scope: a phive class that takes a ZIP (as bytes / stream), the main `.sch` path and the limits, resolves includes from the ZIP entries in memory and returns the preprocessed, self-contained Schematron.
  The ZIP handling (path unification, duplicate entries, limits) should be shared with `DefaultVESLoaderXSD` instead of copied.
* Scope decided (owner): only the reusable resolver class, no `zip` resource type for Schematron; the result is always one resolved, transpiled XSLT file or one preprocessed `.sch`.

## U2 - ph-schematron: in-memory conversion

* Verified: `SchematronXsltCreator` (ph-schematron-engine-factory, since 11.0.0) converts **files** only (`convertFile (File, File, ErrorListener)`).
  On engine level the configuration is built from an `IReadableResource` (verified for SchXslt2: `SchematronSchXslt2Config.builder (IReadableResource)`) and `createSchematronXSLT (config)` returns a DOM `Document` (verified for ISO, SchXslt and SchXslt2: `SchematronProviderXSLTFromSCH`, `SchematronProviderXSLTFromSchXslt_XSLT2`, `SchematronProviderXSLTFromSchXslt2`).
  `SchematronXsltCreator.getXsltDocumentAsString (Document, String)` is static.
* Gap: no single engine-independent in-memory entry point in the engine factory; without it the uploader needs three engine-specific code paths.
* Proposed: add to ph-schematron-engine-factory a method that takes a `SchematronEngineSettings` and an `IReadableResource` (byte-array based, so an `InputStream` source works) and returns the XSLT `Document` / `String`, used by `convertFile` as well.
* Until then the uploader may use the engine-level APIs or private temporary files.

## U3 - revert a VES deprecation

* Verified: `PhiveUploader.setVESDeprecated` (ph-scuba-phive) only sets `deprecated=true` (optional reason and replacement), appends the history item "Marked as deprecated" and returns `UNCHANGED` if already deprecated. There is no method to revert it, and no CLI command.
* Proposal: `PhiveUploader.setVESNotDeprecated (DVRCoordinate)` (name to be decided, matching the existing style) that sets `deprecated=false`, clears reason and replacement (to be decided), updates `statusLastModified`, appends a history item and writes the status like the other methods (checked before writing, `UNCHANGED` if not deprecated); plus the CLI command `ves undeprecate`.
* To verify before implementation: that `VesStatusContentValidator` ("deprecation consistency") accepts `deprecated=false` with no reason/replacement and that the hash handling of the status is unaffected.
* The class is in ph-scuba, not ph-diver; ph-diver is not involved.

## U4 - built-in VES as `requires`

Owner statement: the uploader never executes a validation, so it does not need to resolve a built-in VES.
Correct for the validation, but the VES is *loaded* with its requirements at upload (ph-scuba-phive `VesContentValidatorSPI`, eager) and at phorm start/reload (`ExternalVESLoader`, eager; any error aborts the startup, a failed reload keeps the previous state).
Both resolve `requires` only from one repository storage.

### Option A: phorm as a read-only `IRepoStorage` (owner question)

What the interface needs (verified in ph-diver): `IRepoStorageBase` has three methods - `exists (RepoStorageKey)`, `read (RepoStorageKey)` returning an `IRepoStorageReadItem`, and `readHashValue (RepoStorageKey)`; `IRepoStorage` adds `getID`, `getRepoType`, `canWrite`/`write` and `canDelete`/`delete`, which a read-only implementation answers with `false` / failure.
`RepoStorageChain` composes such storages; the chain itself is an `IRepoStorageBase`, which is what `VESLoader` takes.
The interface is therefore small; the content is the problem:

* `VESLoader` resolves a requirement by reading the **`.ves` XML** of the required VESID from the storage and building a `LoadedVES` from it (`_loadVESFromRepo`).
  A built-in rule of phorm has no `.ves`: it is an `IValidationExecutorSet` built in Java from phive-rules (classpath XSD/Schematron, preconditions, custom code).
* A storage would have to **synthesise** a `.ves` per built-in VESID, plus every referenced XSD/Schematron artefact with its SHA-256, and the loader would then build *new* executors from that export instead of using the real built-in ones.
  This is only possible where a built-in can be expressed as VES at all; not verified for all 30+ standards, probably not for all.
* A transport is needed as well: either a new phorm endpoint that serves artefacts in the layout `RepoStorageHttp` expects (not read in detail), or an in-process implementation (only works inside phorm, not for the uploader).
* Verdict: feasible for the interface, expensive and lossy for the content. Not recommended as the primary solution.

### Option B (recommended): a resolver hook in phive instead of a fake repository

* The requirement is a `LoadedVES`; the built-in is an `IValidationExecutorSet`. The missing piece is an extension point in phive's `VESLoader` that resolves a requirement that is not in the repository to an `IValidationExecutorSet` supplied by the caller (name to be decided, e.g. a "built-in requirement resolver"), and a `LoadedVES` that can hold such a requirement. `LoadedVES` is a final class with a package-private constructor, so this is a change in phive, not an addition around it.
* phorm supplies a resolver that returns its real built-in set from `AppValidator` (U4b): the executors are the real ones, no export.
* The uploader supplies a resolver backed by the phorm VESID list (via phorm-client, U5) that returns a placeholder set, because nothing is executed (U4a). `VesContentValidatorSPI` needs a way to receive it.
* Same hook for both sides, no artefact duplication, the namespace context / output customisation / `stopOnError` of `RequiredVES` stay in phive.
* Not verified: how `LoadedVES.createVES ()` combines the executors of a requirement, i.e. whether the `RequiredVES` options (custom errors, `stopOnError`, partial requirements) can be applied unchanged to an executor set. To be checked when U4 is designed.

### Tasks

| # | Project | Change |
|---|---------|--------|
| U4a | phive | Requirement resolver hook in `VESLoader` / `LoadedVES` (Option B) |
| U4b | phorm | Provide the resolver from its built-in registry; keep the "any error aborts startup" behaviour for unknown requirements |
| U4c | ph-scuba-phive | Pass a resolver into `VesContentValidatorSPI`; the uploader sets it |

U4a must be released before U4b and U4c; U4b must be deployed **before** the uploader offers built-in VES, otherwise phorm would fail its start or reload.
Residual risks: a built-in VESID must exist at upload time; a later phorm release that removes or renames it breaks the repository on reload, so the reload result must be shown by the uploader.

## U5 - phorm-client (extend and use, owner decision)

Verified in `phorm-client` 1.0.1-SNAPSHOT: it covers the five validation APIs including `getAllVESIDs ()` (`PhormVESID`: VESID, name, deprecated, latest); it does **not** cover the admin APIs, and `PhormVESID` ignores the `repository` property that `ApiGetAllVESIDs` adds for VES of an external repository.
Needed by the uploader:

* `GET /api/admin/repositories` and `POST /api/admin/repositories/reload` (admin `X-Token`; the reload response lists `added` and `removed` VESIDs).
* `PhormVESID.getRepositoryID ()` (nullable): a VESID without a repository is built-in. This makes the "only IDs" list sufficient and tells built-in and external apart.
* Alignment of the BOMs: phorm-client's POM imports ph-schematron-bom 10.3.3 and phive-bom 12.3.2, while the uploader uses ph-schematron 11.x.
