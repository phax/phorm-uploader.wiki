# Upstream Tasks

Changes in other projects that this project depends on.
Each task names the blocking phase of the [[Implementation Plan|Implementation-Plan]]; none of them is started.

| # | Project | Task | Blocks | Status |
|---|---------|------|--------|--------|
| U1 | phive | Reusable resolution of a Schematron in a ZIP | Wizard B ZIP upload (6c) | Open |
| U2 | ph-schematron | Unified in-memory Schematron to XSLT conversion | Wizard B transpile mode (6c) | Open |
| U3 | ph-scuba-phive (and ph-scuba-cli) | Revert a VES deprecation | VES status page (6) | Proposal |
| U4 | phorm and ph-scuba-phive | Resolve `requires` of built-in VES | Base VES from phorm (6d) | Open, not designed |

## U1 - phive: Schematron in ZIP (reusable)

Owner decision: the include resolution for a Schematron in a ZIP is provided in phive, so that it is reusable (the uploader and others use it).

* Verified starting points:
  * `DefaultVESLoaderXSD` already reads a ZIP into memory (`ZipWalker`, `ZipWalkerSettings`, no nested ZIPs, defaults 50 MB unzipped / 10,000 entries, static setters) and resolves XSD includes from it.
  * `DefaultVESLoaderSchematron` supports only the resource types `sch` and `xslt`.
  * `PSReader` accepts an `ISchematronIncludeResolver` (`IReadableResource getResolvedSchematronResource (String sHref)`), `SchematronFilePreprocessor` produces a Schematron with includes and abstract patterns resolved.
* Proposed scope: a phive class that takes a ZIP (as bytes / stream), the main `.sch` path and the limits, resolves includes from the ZIP entries in memory and returns the preprocessed, self-contained Schematron.
  The ZIP handling (path unification, duplicate entries, limits) should be shared with `DefaultVESLoaderXSD` instead of copied.
* Open: whether phive's VES loader should also accept a resource type `zip` for Schematron (the uploader does not need it, it uploads the preprocessed `.sch`) - see [[Open Questions|Open-Questions]].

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

The list of built-in VESIDs is available from phorm (`GET /api/get/vesids`, IDs are sufficient, owner decision).
Resolving them is not: phorm's `ExternalVESLoader` and the ph-scuba VES validator resolve `requires` inside one repository.
A design (phorm fallback to its built-in registry; acceptance of such a requirement in the uploader's validation) has to be agreed first.
