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

**Wizard A - XSD**: upload the `.xsd` (checked by the ph-scuba XSD validator); the VES gets an `xsd` section.

**Wizard B - Schematron / XSLT**: upload a `.sch` or an `.xslt`/`.xsl`, then choose one mode:

| Mode | Uploaded resource | VES `schematron` section |
|------|-------------------|--------------------------|
| Schematron as is | `.sch` | resource type `sch` plus `engine`; the engine transpiles at load time in phorm |
| Transpile before upload | `.xslt` generated from the `.sch` | resource type `xslt`, no `engine` (phive warns if one is given) |
| XSLT as is | `.xslt` | resource type `xslt` |

* Engine choices for the transpilation: **ISO** (`iso-schematron`), **SchXslt** (`schxslt`, `SCHXSLT1`) and **SchXslt2** (`schxslt2`), default **SchXslt2**.
  The IDs and the three engine constants are from `ESchematronEngine` (ph-schematron-api). Other constants (`pure-xpath`, `pure-xslt`, `xslt`) are not offered.
* For "Schematron as is" the same three engines are offered, default SchXslt2; `iso-schematron` is what the phorm example VES uses.
* The transpiler is `SchematronXsltCreator` in ph-schematron-engine-factory (shared by the `convert` command of ph-schematron-cli) - its exact API still has to be read before implementation.
* In "Transpile before upload" the original `.sch` can be stored as an additional artefact for provenance (open question 5).
* The generated XSLT is validated by the ph-scuba XSLT validator like any upload; the transpiler version is part of the audit record, because the result depends on it.

### 2. Raw upload (advanced path)

The generic upload/validate pages of the [[Feature Mapping|Feature-Mapping]] remain for any file type and for a hand-written `.ves`.

### 3. One VES status page

A single page per VES replaces the separate CLI commands `ves add-status`, `deprecate`, `validity`, `latest`, `latest-release`, `latest-active`:
shows the latest / latest-release / latest-active versions, the current status (deprecation with reason and replacement, validity from/to) and the history;
one form changes deprecation and validity dates; each change maps to the matching `PhiveUploader` call.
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
* Whether a deprecation can be reverted is not clear from the CLI (only `deprecate` exists) and must be checked in `PhiveUploader` before the status page is designed in detail.
