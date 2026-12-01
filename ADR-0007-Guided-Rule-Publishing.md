# ADR 0007 - Guided rule publishing and unified VES status page

Status: Proposed

## Context

Users of the CLI must write the VES XML and upload resources and VES in separate steps.
The target users should be able to upload a Schematron file and get a working VES created in the background.
A VES (`urn:com:helger:phive:ves:v1.0`, `ves-1.0.xsd` in phive-ves-model) consists of: `groupId`, `artifactId`, `version`, `name`, optional `released`, `license`*, `metadata`*, an optional `requires` (one VES, with optional namespaces and output customisation), optional `partialRequires`, and then exactly one of `xsd`, `schematron`+ (each with `resource`, optional `engine`, precondition, namespaces, input options) or `edifact`.
phive has no wiki: the VES format is documented in the annotations of `ves-1.0.xsd` and in the [phive README](https://github.com/phax/phive#readme).
The example repository of phorm builds a rule set as VES `order` (XSD only, resource `order-xsd`) plus VES `order-rules` (`requires` `order`, Schematron resource `order-sch`).

## Decision

### 1. Two wizards (EDIFACT is not offered)

Both wizards share the steps: select the writable target repository, select the optional base VES, enter the VES metadata, review, commit.

**Common steps**

* **Base VES (`requires`):** chosen from the VES of the selected repository and from the VES list of phorm (`GET /api/get/vesids`, owner decision). The new VES runs after the base VES, like `order-rules` after `order` in the phorm example.
  See the consequence below: built-in VES cannot be resolved today.
* **VES metadata:** coordinates, name, release date, licence (SPDX, validated by ph-scuba-phive), optional namespaces.
  Resource coordinates are proposed from the VES coordinate (`<artifact>-xsd`, `<artifact>-sch`, as in the example) and are editable.
* **Review:** the generated VES XML (read-only), a complete dry run including the check that the VES resolves its requirements, and the WORM status of every artefact.
* **Commit order:** resources first, VES last, so that a failure never leaves a VES that points to missing files.
* **Optional:** reload phorm and show the `added` / `removed` VESIDs.

**Wizard A - XSD**: upload one of

| Upload | VES `xsd` section | Notes |
|--------|-------------------|-------|
| single `.xsd` | resource type `xsd` | no `include`/`import` resolution: phive's loader ignores `main`, catalog and precondition for this type (it warns) |
| `.zip` with the XSD and everything it includes/imports | resource type `zip` plus `main` (required) | `main` is the path of the main XSD inside the ZIP; the user selects it from the XSD entries of the ZIP; the ZIP is stored as uploaded |

phive's `DefaultVESLoaderXSD` reads the ZIP completely into memory (`ZipWalker`, no nested ZIPs) and resolves includes from it.
The wizard does the same: the ZIP is read into memory with the same limits, and the main XSD is compiled with includes resolved from the ZIP entries before the VES is accepted (the check should reuse the phive loader instead of a second implementation).

**Wizard B - Schematron / XSLT**: upload a `.sch`, a `.zip` containing a Schematron and the files it includes, or an `.xslt`/`.xsl`, then choose one mode:

| Mode | Uploaded resource | VES `schematron` section |
|------|-------------------|--------------------------|
| Schematron as is | `.sch` | resource type `sch` plus `engine`; phorm transpiles at load time |
| Transpile before upload | `.xslt` generated from the `.sch`; the `.sch` is **not** uploaded | resource type `xslt`, no `engine` (phive warns if one is given) |
| XSLT as is | `.xslt` | resource type `xslt` |

* Engine choices for the transpilation: **ISO** (`iso-schematron`), **SchXslt** (`schxslt`, `SCHXSLT1`) and **SchXslt2** (`schxslt2`), default **SchXslt2**.
  The IDs and constants are from `ESchematronEngine` (ph-schematron-api). The other constants (`pure-xpath`, `pure-xslt`, `xslt`) are not offered.
* For "Schematron as is" the same three engines are offered, default SchXslt2.
* ph-schematron 11.x is used (the local checkout is 11.1.0-SNAPSHOT). `SchematronXsltCreator` (ph-schematron-engine-factory, `@since 11.0.0`) takes a `SchematronEngineSettings` and converts **files** (`convertFile (File, File, ErrorListener)`); it has no in-memory entry point, so [[Upstream Tasks|Upstream-Tasks]] U2 adds one; the engine-level APIs already work on an `IReadableResource` and return a DOM `Document`.
* **ZIP with includes (Schematron):** the VES loader of phive supports only the resource types `sch` and `xslt` for Schematron - there is no `zip` type as for the XSD.
  A ZIP is therefore resolved in memory, using a reusable resolver that is to be provided by phive ([[Upstream Tasks|Upstream-Tasks]] U1; the uploader depends on it): `PSReader` accepts an `ISchematronIncludeResolver` (`getResolvedSchematronResource (String sHref)` returns an `IReadableResource`), which can be backed by the ZIP entries; the preprocessor (`SchematronFilePreprocessor`, "includes and abstract patterns resolved") produces one self-contained `.sch`, which is uploaded (mode "as is") or transpiled (mode "transpile").
  Consequences: the stored `.sch` is not byte-identical to the uploaded main file (abstract patterns are resolved as well; accepted by the owner, the SHA-256 of the original ZIP goes to the audit log), and the review step shows the resolved result.
  A hand-written `.xslt` with `xsl:include` / `xsl:import` is not supported (owner decision): only single-file XSLT.
* The generated XSLT is validated by the ph-scuba XSLT validator like any upload; the ph-schematron version and the selected engine are part of the audit record, because the result depends on them.
* Resource coordinates: `<artifact>-xsd`, `<artifact>-sch`, and `<artifact>-xslt` in the transpile mode (editable). The `-sch` artefact is not created in that mode.

**Limits** (configurable): upload size starts at 10 MB. ZIPs are walked with `ZipWalkerSettings` of ph-commons (entry count, total uncompressed bytes, nesting depth).
phive's loader has its own limits when phorm loads the ZIP (`DefaultVESLoaderXSD`: 50 MB unzipped, 10,000 entries by default, changeable via static setters).
The uploader has its own configuration (owner decision); its defaults are aligned with these values, and an operator who lowers phorm's limits must lower the uploader's too.

### 2. Raw upload (advanced path)

The generic upload/validate pages of the [[Feature Mapping|Feature-Mapping]] remain for any file type.
Uploading a hand-written `.ves` (`ves add FILE`) is postponed, no priority.

### 3. One VES status page

A single page per VES replaces the separate CLI commands `ves add-status`, `deprecate`, `validity`, `latest`, `latest-release`, `latest-active`:
shows the latest / latest-release / latest-active versions, the current status (deprecation with reason and replacement, validity from/to) and the history;
one form changes deprecation and validity dates; each change maps to the matching `PhiveUploader` call.
A deprecation can be reverted (owner), but `PhiveUploader` has no such method - proposed as [[Upstream Tasks|Upstream-Tasks]] U3.
The page works only for VES of the selected repository, never for built-in rules; the VES list comes from the repository ToC, not from phorm.
Uploading a complete `.status` file stays available as an advanced action on the same page.
Uploading a complete `.status` file stays available as an advanced action on the same page.

## Consequences

* There is no transaction across several files and nothing can be deleted (ADR 0003).
  A failed commit can leave uploaded resources without a VES.
  The wizard must be re-runnable: an artefact that already exists with an identical SHA-256 counts as done; a different content for an existing release version is refused.
* **References to built-in phive-rules VES:** the VES is loaded with its requirements at upload (ph-scuba-phive) and at phorm start/reload, both from one repository storage.
  Making phorm look like a read-only `IRepoStorage` was assessed and is not recommended (a built-in has no `.ves`); the proposal is a resolver hook in phive, see [[Upstream Tasks|Upstream-Tasks]] U4 and U5.
  The VESID list comes from phorm via phorm-client. Until these tasks are released the wizard offers only same-repository VES.

## Implementation of the VES status page (phase 6)

* `VesStatusService` runs under the registry read/write access and the per-repository write lock; it handles only VES that exist in the selected repository, never built-in ones.
* Operations: status with history, deprecate, revert deprecation (`PhiveUploader.setVESNotDeprecated`, ph-scuba 1.2.0, U3), validity date (full ISO offset date-time, as the CLI), add-status, and `latest`, `latest-release`, `latest-active` (computed by `VESLoaderPseudoVersionResolver`, as the CLI).
* Revert clears the deprecated flag, reason and replacement and adds the history item "Deprecation reverted"; `VesStatusContentValidatorSPI` accepts `deprecated=false`.
* Status writes go directly to the repository (exempt from WORM, ADR 0003); the `.ves` stays byte-identical (tested).
* The author in the history is the login name of the logged-in user.
* Every write attempt is audited, also refused ones; every action needs a confirmation tick.
* `add-status` also requires the VES to exist and replaces an existing `.status` including its history (decided by the owner; the page warns upfront).
* Raw uploads of `.ves` and `.status` stay refused on the Upload page (`ves add FILE` is postponed); the status page is the way to change a `.status`.

## Implementation of Wizard A (phase 6b)

* Two steps: *Check* (no write) shows the preview (files, sizes, SHA-256, state per artefact, generated VES, version suggestion); *Publish* is accepted only for the exact input that passed the check (fingerprint of fields and file). The file is kept in the session between the steps.
* Publish runs under one repository write lock, re-checks, writes the resource first and the VES last, always through `UploadService` (WORM, content checks, audit) plus an own audit entry of the wizard.
* The VES is generated from the phive JAXB model (`VesType`, `VES1Marshaller`), versions as `1.0.0`; the same input gives the same bytes.
* Pre-flight: because the resource is written before the VES, `PendingArtefactsOverlayStorage` presents the repository plus the not-yet-written resource to ph-scuba's own `.ves` checks (SPDX, requirement resolution, loader).
* Single XSD: `include`, `import` with `schemaLocation`, `redefine` and `override` are refused (use a ZIP); a namespace-only `import` is allowed.
* ZIP: read in memory with `InMemoryZipContent` and the limits `phorm.uploader.upload.zip.*`; `main` is required (or used automatically if the ZIP has exactly one XSD); every reference reachable from `main` must resolve inside the ZIP, absolute and external locations are refused.
* Re-run: identical SHA-256 counts as done; different content for an existing release version is refused; a SNAPSHOT overwrite needs a confirmation.
* Version suggestion: next major, minor and micro of the highest release version; SNAPSHOT and other qualifiers are ignored; `1.0.0` if there is no release.
* Prefill: from an existing VES of the repository (only with an XSD in the same group); the version is not copied.

## Implementation of Wizard B (phase 6c)

* Mirrors Wizard A (check, publish, fingerprint, session-held file, one write lock, resource first and VES last, overlay pre-flight); the shared parts are `WizardSupport`, `AbstractWizardRequest` and `AbstractPageSecureWizard`.
* Modes: Schematron as is (resource type `sch`, engine ISO / SchXslt / SchXslt2 in the VES, default SchXslt2), transpile (only the XSLT, type `xslt`, no engine, no `-sch` artefact) and XSLT as is.
* A single `.sch` with an include is refused (use a ZIP); an XSLT with `xsl:include` / `xsl:import` is refused; every XSLT is compiled with Saxon without resolving anything from disk or network.
* The audit entry records the SHA-256 of the uploaded file, the mode, the engine and the ph-schematron version.
* Dependency: ph-schematron 11.1.0-SNAPSHOT (contains the in-memory conversion of #205) is imported before the ph-scuba BOM, which pulls 10.3.6 (ph-scuba 1.2.1-SNAPSHOT, which also provides the per-uploader ZIP limits, the skipped `__MACOSX/` folder and the list of SPDX licenses).
* Known gap: ZIPs whose Schematron contains `<include>` fail, because phive's `SchematronZipResolver` relies on a resolver method that exists only on the ph-schematron `v10` branch (U9, ph-schematron#207); ZIPs without includes work (abstract patterns, extends); three tests are disabled until then.
* SchXslt and SchXslt2 output varies per run (generated ids): every transpiled XSLT gets a header comment with the input hash, engine and version, and an existing XSLT with the same header counts as already present (open question 13).
