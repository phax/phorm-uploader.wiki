# Feature Mapping: ph-scuba CLI to UI

Source: `ph-scuba-cli` commands and options (all of them except `generate-completion`, which has no UI meaning).
Selection of the repository is a dropdown instead of `--basedir` / `--config` / `--repo` (see [[ADR 0006|ADR-0006-Repository-Configuration]]).

| CLI | Options | UI page / action | Notes |
|-----|---------|------------------|-------|
| `upload COORDINATE FILE` | `--expected-sha256`, `--overwrite`, `--allow-unknown-extension`, `--dry-run` | Upload page: coordinate fields, file, optional expected hash, "check only" | `--overwrite` is not a user choice: derived from SNAPSHOT policy (ADR 0003). `--allow-unknown-extension`: admin-level setting, default off (to be confirmed) |
| `validate FILE...` | - | Validate page (multi-file) | Same validators as upload, no write |
| `exists COORDINATE EXT` | - | Repository browser: existence indicator | |
| `versions GROUP:ARTIFACT` | - | Repository browser: version list from ToC, ascending | |
| `ves add FILE` | `--expected-sha256`, `--overwrite`, `--dry-run` | VES page: upload `.ves`, coordinate from file | |
| `ves add-status FILE` | same | VES page: upload `.status` | See ADR 0003 open point |
| `ves deprecate` | `--reason`, `--replacement VESID` | VES detail: deprecate action | Replacement must exist in repo |
| `ves validity` | `--from`, `--to` (at least one) | VES detail: validity dates | ISO date-time, e.g. `2026-01-01T00:00:00Z` |
| `ves latest`, `latest-release`, `latest-active` | GROUP:ARTIFACT | VES overview: shows all three | |

Additions that the CLI does not have: login/user management, audit view, "reload phorm" action with the `added` / `removed` VESIDs shown, repository status page.

## Intentionally not offered

* Delete (WORM, ADR 0003).
* Editing the repository configuration (v1).
