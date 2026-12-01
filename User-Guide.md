# User Guide

Log in at `/secure`.
What you see depends on your role: `viewer` reads, `uploader` additionally publishes and changes status, `publisher` additionally reloads phorm, `admin` additionally manages users and sees the Administration menu.

## Language

The application is available in German and English (default: English).
Switch with the language drop down (with the flags of the countries) at the right of the header (next to the "Logout" button); the choice is remembered for the session.
The pages of the administration (ph-oton) follow the same language.
Messages that come from the libraries (for example the findings of the content check of a file) are shown in English in both languages.
Design: [[ADR 0008|ADR-0008-Bilingual-UI-Texts]].

## Pages

| Page | Role | Purpose |
|------|------|---------|
| Repositories | viewer | Configured repositories with type, location, readable / writable and errors; admins can reload the configuration; "Not verified" (http, aws-s3) can be probed |
| Browse | viewer | Groups, artefacts, versions (SNAPSHOT or release, latest), exists and SHA-256 of a coordinate |
| Validate | viewer | Validate up to 5 files by extension, optionally against a repository; nothing is written |
| Upload | uploader | Upload one file to a coordinate; optional expected SHA-256; "Check only" or "Upload" |
| Publish XSD | uploader | Wizard: an XSD (or a ZIP with a `main` XSD) becomes a resource plus a generated VES |
| Publish Schematron / XSLT | uploader | Wizard: a Schematron (or ZIP), transpiled or not, or an XSLT becomes a resource plus a generated VES |
| VES status | viewer (read), uploader (write) | Status with history, deprecate, revert deprecation, validity date, add status, latest / latest-release / latest-active |
| phorm status | viewer (read), publisher (reload) | phorm version, ready / starting / unreachable, VESID count, reload with `added` / `removed` |
| Account | everyone | Change the own password |
| Administration | admin | Users, groups, roles, audit, system information and the other ph-oton pages |

## The rules of the archive (WORM)

* Nothing is ever deleted.
* An existing artefact can only be overwritten when its **version** has the qualifier `SNAPSHOT` (`1.0.0-SNAPSHOT`); the page asks for a confirmation.
* `.status` files change by definition (deprecation, validity) and are only changed on the VES status page.
* Uploading an identical file to an existing release version is a conflict as well.

## Publishing a rule

1. Choose the writable repository.
2. Enter group, artefact and version (the wizard suggests the next major, minor and micro version; "prefill" copies the fields of an existing VES).
3. Select the file (XSD / ZIP for Publish XSD; `.sch` / ZIP / `.xslt` and the mode for Publish Schematron / XSLT).
4. **Check**: nothing is written; the preview shows every file with SHA-256, whether it exists already, the WORM decision, the generated VES and every problem found (unresolved includes, compile errors, VES content check).
5. **Publish**: the resource is written first and the VES last; if something fails halfway, run it again - artefacts that already exist with the same content count as done.
6. Optionally pick a base VES (`requires`) from the same repository or, with phorm configured, a built-in VES (see "Optional fields" below).
7. If phorm is configured, reload it (automatic with `auto-reload`, otherwise the button) and check the `added` list.

### Optional fields

* **Release date:** a date picker; the date is shown in the format of the selected language and stored as `yyyy-MM-dd`.
  You can also type it.
* **License SPDX ID:** a searchable drop-down list of all SPDX licenses; "not applicable" (the default) writes no SPDX ID.
  The license name is taken from the SPDX list; without an SPDX ID you can enter the name yourself.
* **Base VES:** a searchable drop-down list, grouped into "this repository" and "built into phorm" (the latter needs a configured phorm).
  Type a part of the VESID to find it.
  Another VES that is not listed can be typed completely as `groupID:artifactID:version` and confirmed with Enter.

### ZIP files

Use a ZIP when an XSD or Schematron includes other files.
The `main` file is named in the form (or taken automatically if the ZIP contains exactly one candidate); all references must resolve inside the ZIP.
Limits: 10 MB per upload and 50 MB unzipped / 10,000 entries by default ([[Configuration]]).
A ZIP that was created on macOS contains the folder `__MACOSX/` with metadata files that have the name and extension of the real files (`__MACOSX/._schema.xsd`).
This folder is ignored: the entries are not taken as XML Schemas or Schematrons.
For Publish XSD they are also removed from the ZIP before it is checked and stored, so the stored ZIP, its SHA-256 in the preview and the audit record refer to the cleaned ZIP; the preview says how many entries were dropped.
Schematron includes inside a ZIP are not supported yet ([[Upstream Tasks\|Upstream-Tasks]] U9).

### Schematron modes

* As is: the Schematron is stored and the VES names the engine (ISO, SchXslt, SchXslt2; default SchXslt2).
* Transpile: the Schematron is converted to XSLT before the upload and only the XSLT (`-xslt`) is stored; the XSLT starts with a comment naming the input hash, the engine and the ph-schematron version.
* XSLT as is: single files only (no `xsl:include` / `xsl:import`).
