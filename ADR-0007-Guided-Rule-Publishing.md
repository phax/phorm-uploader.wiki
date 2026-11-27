# ADR 0007 - Guided rule publishing and unified VES status page

Status: Proposed

## Context

Users of the CLI must write the VES XML and upload resources and VES in separate steps.
The target users should be able to upload a Schematron file and get a working VES created in the background.
A VES (`urn:com:helger:phive:ves:v1.0`, `ves-1.0.xsd` in phive-ves-model) consists of: `groupId`, `artifactId`, `version`, `name`, optional `released`, `license`*, `metadata`*, an optional `requires` (one VES, with optional namespaces and output customisation), optional `partialRequires`, and then exactly one of `xsd`, `schematron`+ (each with `resource`, optional `engine`, precondition, namespaces, input options) or `edifact`.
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
phive's loader has its own limits when phorm loads the ZIP (`DefaultVESLoaderXSD`: 50 MB unzipped, 10,000 entries by default, changeable via static setters); the uploader limits must not allow something phorm will refuse to load.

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
* **References to built-in phive-rules VES:** listing them via the phorm API is possible, but using them is not yet.
  phorm's `ExternalVESLoader` creates one `VESLoader` per repository storage with eager requirement loading, and `VesContentValidatorSPI` in ph-scuba-phive does the same against the target repository.
  A `requires` that points to a built-in VESID is therefore refused by the upload validation and would fail the phorm reload.
  Making this work needs (a) a change in phorm so that requirements fall back to its built-in registry and (b) a way for the uploader to accept such a requirement (a change in ph-scuba-phive or its own check against the phorm API).
  Both are not designed yet (tracked in [[Open Questions|Open-Questions]]); the wizard offers only same-repository VES until then.
