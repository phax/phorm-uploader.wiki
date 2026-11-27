# ADR 0003 - WORM archive: no delete, only SNAPSHOT overwrite

Status: Accepted, with one open point (`.status` files)

## Context

The repository is a write-once-read-many archive.
`IScubaUploader` has `deleteResource`, but `ph-scuba-cli` never deletes (it builds the storage with `deletable(false)`).
`ScubaUploaderSettings.allowOverwriteExisting` is a property of an uploader instance, not of a single call.
In ph-diver `SNAPSHOT` is a *version qualifier* (`1.0.0-SNAPSHOT`, represented as `1-SNAPSHOT`), not the optional 4th coordinate part called "classifier".

## Decision

* No delete anywhere: neither UI nor code path. Repositories are opened with `deletable=false`.
* An existing artefact may be overwritten only if the **version** of its coordinate carries the qualifier `SNAPSHOT` (`DVRVersion.QUALIFIER_SNAPSHOT`).
* Implementation: the overwrite flag is derived per request from the parsed coordinate; a `ScubaUploader` is created per request (or per policy) with `allowOverwriteExisting` set accordingly. Release versions always get `false`.
* The UI says so explicitly before an upload ("this overwrites an existing SNAPSHOT").
* Every write is audit-logged (user, coordinate, SHA-256, time, outcome).

## Open point - `.status` files

`PhiveUploader.addVESStatus`, `setVESDeprecated` and `setVESValidityDate` replace an existing `.status` file by writing directly to the repository, deliberately independent of the overwrite setting; the file keeps an appended history.
These operations are the lifecycle features of the CLI.
Proposal: `.status` files are mutable by design and exempt from the SNAPSHOT rule, because the history inside the file is append-only.
The `.ves` and all other artefacts stay strictly WORM.
This needs confirmation - see [[Open Questions|Open-Questions]].
