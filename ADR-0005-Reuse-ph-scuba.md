# ADR 0005 - Use the ph-scuba libraries, not the CLI

Status: Proposed

## Context

ph-scuba 1.2.0-SNAPSHOT provides `ph-scuba-api` (`IScubaUploader`), `ph-scuba-core` (`ScubaUploader`, `ScubaUploaderSettings`, content validators for `.xsd`, `.sch`, `.xslt`/`.xsl`, `.zip`), `ph-scuba-phive` (`PhiveUploader`, `.ves` and `.status` validators) and `ph-scuba-cli`.
The CLI is picocli based and not meant as an API.

## Decision

* Depend on `ph-scuba-core` and `ph-scuba-phive` via `ph-scuba-bom`, never on `ph-scuba-cli`.
* Reuse validation as is: the UI offers the same checks as `scuba validate` and `--dry-run`.
* Anything the CLI does in `ph-scuba-cli` that is needed here (repository selection from config, the `--expected-sha256` check, version listing and VES resolve commands) is re-implemented in this project on top of the public APIs of ph-diver / ph-scuba-phive.
  Where this duplicates substantial logic, propose moving it into a ph-scuba library module instead of copying.
* Uploaded files are read once into memory by `ScubaUploader`; the upload size limit (configurable, starts at 10 MB) is enforced in the web layer, ZIP limits via `ZipWalkerSettings`.
