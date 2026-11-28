# ADR 0006 - Repository configuration via ph-diver repo config

Status: Proposed

## Context

The CLI selects repositories via `--basedir` or `--config` + `--repo`; the config is a ph-diver repository configuration XML (namespace `urn:fdc:com:helger:diver:repoconfig:v1.0`) with types `localfs`, `http` and `aws-s3`.
The factories are registered explicitly (`RepoStorageFactoryRegistry.createDefault ()` plus `RepoStorageFactoryHttp (IConfig)` and `RepoStorageFactoryS3`).
Secrets are never in the XML: only ph-config keys (`password-key`, `bearertoken-key`) or the AWS credential chain / `profile`.
Network URLs need `https://` unless `allow-insecure=true`.
Writing needs `writable="true"` in the definition.

## Decision

* The uploader reads one ph-diver repository configuration file (path via application configuration) and offers every writable repository in it to the user.
* v1 supports `localfs`, `http` and `aws-s3` (owner decision).
* Same handling as the CLI: `verifyHash(true)`, `deletable(false)`; `ConfiguredRepoStorage` is closed after use or at shutdown.
* Repository config is read-only in the UI (no editing of the XML in v1).
* The phorm reload target (URL + admin token, ADR 0001) is configured per repository in the application configuration, not in the ph-diver XML.

## Implementation (phase 3)

* Config key `phorm.uploader.repository.config`: path to the ph-diver repository configuration XML, resolved against the working directory.
* The registry loads on startup and on demand (admin reload button on the Repositories page, audit-logged).
* Each repository is opened separately, as the CLI does (`verifyHash (true)`, `deletable (false)`); a broken repository shows its error and the others stay open.
  No configuration, a missing file or an unparseable file does not stop the application.
* A missing `localfs` directory is reported as an error and never created.
* Readable / writable: `localfs` is checked against the operating system; `http` and `aws-s3` show "Not verified" (no network access while loading).
* No secrets in the UI or logs; URL locations are shown without user info, query and fragment.
* Open: a reload closes the old storages immediately; once uploads exist, the per-repository write lock must prevent closing a storage in use.
