# ADR 0007 - Guided rule publishing and unified VES status page

Status: Proposed

## Context

Users of the CLI must write the VES XML and upload resources and VES in separate steps.
The target users should be able to upload a Schematron file and get a working VES created in the background.
A VES (`urn:com:helger:phive:ves:v1.0`, `ves-1.0.xsd` in phive-ves-model) consists of: `groupId`, `artifactId`, `version`, `name`, optional `released`, `license`*, `metadata`*, an optional `requires` (one VES, with optional namespaces and output customisation), optional `partialRequires`, and then exactly one of `xsd`, `schematron`+ (each with `resource`, optional `engine`, precondition, namespaces, input options) or `edifact`.
The example repository of phorm builds a rule set as VES `order` (XSD only, resource `order-xsd`) plus VES `order-rules` (`requires` `order`, Schematron resource `order-sch`).

## Decision

### 1. "Publish rules" wizard (primary path)

1. Select the target repository (writable ones only).
2. Select the kind: Schematron only, XSD only, XSD + Schematron.
3. Optionally select a base VES to `requires` - the way an XSD is "selected": the new Schematron VES runs after the base VES, exactly like `order-rules` after `order`. Sources of the choice: VES of the selected repository, and (if configured) the VES list of phorm (`GET /api/get/vesids`).
4. Upload the `.sch` (and/or `.xsd`) file; it is checked by the ph-scuba validators immediately.
5. Enter VES metadata: coordinates, name, release date, licence (SPDX, validated by ph-scuba-phive), Schematron engine (default `iso-schematron` as in the example), optional namespaces.
   Resource coordinates are proposed from the VES coordinate (example convention: `<artifact>-sch`, `<artifact>-xsd`) and are editable.
6. Review: the generated VES XML is shown (read-only) together with the result of a complete dry run, including the check that the VES resolves its requirements, and the WORM status of every artefact.
7. Commit in this order: resources first, VES last, so that a failure never leaves a VES that points to missing files.
8. Optional: reload phorm and show the `added` / `removed` VESIDs.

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
* **References to phive-rules artefacts:** phorm's `ExternalVESLoader` creates one `VESLoader` per repository storage, so `requires` and resources are resolved only inside that repository (verified in the phorm source and its CLAUDE.md).
  Offering built-in phive-rules VES in step 3 therefore needs either a change in phorm (e.g. a chain with the built-in registry) or a different mechanism; this is not decided - see [[Open Questions|Open-Questions]].
  Until then step 3 offers only VES of the same repository.
* Whether a deprecation can be reverted is not clear from the CLI (only `deprecate` exists) and must be checked in `PhiveUploader` before the status page is designed in detail.
