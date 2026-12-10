# ADR 0003 - WORM archive: no delete, only SNAPSHOT overwrite

Status: Accepted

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

## `.status` files are exempt

`PhiveUploader.setVESDeprecated` and `setVESValidityDate` replace an existing `.status` file by writing directly to the repository, deliberately independent of the overwrite setting; the file keeps an appended history.
Since ph-scuba 2.0.0, `PhiveUploader.addVESStatus` replaces an existing `.status` file only if overwriting is enabled (phorm-uploader enables it when a status exists) and the history of the uploaded status starts with the unchanged history of the existing one (otherwise `HISTORY_MODIFIED`, shown as "Refused"): history items may only be added.
Decision (owner): `.status` files are mutable by definition and exempt from the SNAPSHOT rule.
The `.ves` and all other artefacts stay strictly WORM.
"SNAPSHOT" means the version qualifier (`1.0.0-SNAPSHOT`), not the 4th coordinate part (confirmed by the owner).

## Implementation (phase 5)

* `WormPolicy` is a pure class: delete is never allowed; overwrite only if `DVRVersion.isStaticSnapshotVersion` is true (case-insensitive in ph-diver 4.5.0; the classifier `SNAPSHOT` and pseudo versions do not count); `.status` is exempt.
* `UploadService` derives the ph-scuba overwrite flag per request and writes through `ScubaUploader.uploadResource`, so bytes and `.sha256` equal the CLI result (tested).
* Check order, as in the CLI: size, coordinate, extension, expected SHA-256, writable repository, check available for the extension, WORM decision, content validity, write.
* An identical existing artefact is no special case (as in the CLI): it is refused as a conflict unless the policy allows the overwrite.
* Outcomes: `UPLOADED`, `WOULD_UPLOAD`, `REFUSED_WORM`, `HASH_MISMATCH`, `INVALID`, `NOT_WRITABLE`, `TOO_LARGE`, `ERROR`, `BUSY` (write lock not acquired in time).
* Every non-dry-run attempt is audited (repository, coordinate, extension, SHA-256, size, outcome; no content); "check only" is not audited.
* Locking: `RepositoryRegistry.withReadAccess` / `withWriteAccess` hold a shared lifecycle lock; a reload takes it exclusively and therefore waits for running actions.
  Writes to one repository are serialised by a lock that survives reloads (timeout `phorm.uploader.upload.lock-timeout-ms`, default 30000).
  The Browse page does not take the lock yet.
* Limit `phorm.uploader.upload.max-size` (default 10 MB): the announced size is checked first, the real size after reading; the request limit is 5 x max-size + 1 MB, a larger request is dropped and the page reports "No file was received".
* A SNAPSHOT overwrite needs a confirmation checkbox on the Upload page.
