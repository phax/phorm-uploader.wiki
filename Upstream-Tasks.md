# Upstream Tasks

Changes in other projects that this project depends on.
Each task names the blocking phase of the [[Implementation Plan|Implementation-Plan]]; none of them is started.

| # | Project | Task | Blocks | Status |
|---|---------|------|--------|--------|
| U1 | phive | Reusable resolution of a Schematron in a ZIP | Wizard B ZIP upload (6c) | Open |
| U2 | ph-schematron | Unified in-memory Schematron to XSLT conversion | Wizard B transpile mode (6c) | Open |
| U3 | ph-scuba-phive (and ph-scuba-cli) | Revert a VES deprecation | VES status page (6) | Proposal |
| U4a | ph-scuba-phive | Accept externally confirmed `requires` in the VES upload check | Base VES from phorm (6d) | Proposal |
| U4b | phorm | Resolve `requires` against the built-in registry | Base VES from phorm (6d) | Proposal |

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
That is right for the validation itself, but the VES is *loaded* in two places that resolve `requires` inside one repository:

1. **ph-scuba-phive (upload check):** `VesContentValidatorSPI` runs `VESLoader` with eager requirement loading against the target repository (verified in the source).
   A `requires` that points to a built-in VESID is refused at upload.
   Proposed change (U4a): the validator accepts a requirement that is not in the repository if a caller-provided check confirms it (the uploader provides the check from the phorm list `GET /api/get/vesids`); everything else of the VES check stays.
2. **phorm (the real blocker):** `ExternalVESLoader` creates one `VESLoader` per repository with eager requirement loading; according to phorm's CLAUDE.md any error aborts the startup, and a failed reload keeps the previous state.
   An uploaded VES with a built-in `requires` would therefore make phorm fail at its next start or reload.
   Proposed change (U4b): phorm resolves a requirement that is not in the repository against its built-in registry.
   U4b must be released and deployed **before** the uploader offers built-in VES in the wizard.

Residual risks to document: the built-in VESID must exist at upload time (checked via the phorm list); a later phorm release that removes or renames it breaks the repository on reload; the reload response of phorm shows such a problem and the uploader must display it.

Owner decision on the IDs: only the IDs are needed, `GET /api/get/vesids` is sufficient.
