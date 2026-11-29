# ADR 0001 - Shared volume with phorm plus reload call

Status: Accepted

## Context

phorm loads external repositories only if they are of type `localfs` and have `toptoc="diver-xml"`.
It loads all VES eagerly at startup (`phorm.repositories.file`).
`POST /api/admin/repositories/reload` swaps the loaded VES atomically; on any error the previous state is kept.
The response lists the `added` and `removed` VESIDs.
The admin API is only active if `phorm.api.admin.token` is set and is authenticated via the `X-Token` header.

## Decision

* phorm and phorm-uploader are separate deployables.
* The uploader writes to a `localfs` repository on a volume that phorm mounts (read-only is sufficient for phorm).
* After a successful change the uploader can call the phorm reload API (base URL and token configured in the uploader; optional, can also be triggered manually from the UI).

## Consequences

* The uploader needs the phorm admin token as a secret (see [[ADR 0006|ADR-0006-Repository-Configuration]]).
* Writes and the reload must not race: the uploader serialises all repository writes with one lock per repository and reloads only after the write completed.
* http and aws-s3 repositories (see ADR 0006) are not consumable by phorm today; the reload call is only offered for repositories flagged as phorm-backed.
* The top-level ToC must be `diver-xml` for repositories phorm reads.

## Implementation (phases 6d and 7)

* `PhormService` wraps phorm-client (version, ready, VESID list, repositories, reload) and never throws into the pages; results carry safe messages without tokens or URL user info.
* Configuration (`phorm.uploader.phorm.*`): `url` (empty = integration off), `token`, `admin-token`, `max-response-size` (10 MB), `timeout-ms`, `cache-ms`, `auto-reload` (default false), `repositories` (phorm-backed repository IDs).
* phorm states: READY, STARTING (HTTP 503; phorm loads its VES in the background after startup, not an error), UNREACHABLE.
* Reload after a successful upload, wizard commit or status change in a phorm-backed repository: automatic with `auto-reload`, otherwise a button; the result shows `added` / `removed` VESIDs; reloads are serialised and audited.
* Built-in `requires`: the phive `IVESRequirementResolver` only has to return an empty `IValidationExecutorSet` carrying the VESID, because the uploader never executes validation; the resolver is set on every validator (upload, validate, wizard pre-flights, the writing `ScubaUploader`). The VESID list from phorm (without `repository`, not deprecated) backs the check.
* DVR normalises versions, so `1.0.0` appears as `1` in VESID strings.
