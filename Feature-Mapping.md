# Feature Mapping: ph-scuba CLI to UI

Source: `ph-scuba-cli` commands and options (all of them except `generate-completion`, which has no UI meaning).
Selection of the repository is a dropdown instead of `--basedir` / `--config` / `--repo` (see [[ADR 0006|ADR-0006-Repository-Configuration]]).

The UI has three layers: the guided wizard for the common case, a single VES status page, and raw file operations for advanced users (see [[ADR 0007|ADR-0007-Guided-Rule-Publishing]]).

| CLI | Options | UI | Notes |
|-----|---------|----|-------|
| `upload` + `ves add` (combined) | - | **Two wizards**: *Publish XSD* and *Publish Schematron/XSLT* (optional transpilation with ISO, SchXslt or SchXslt2, default SchXslt2); the VES is generated and uploaded last | Primary path; the user never writes VES XML. No EDIFACT |
| `upload COORDINATE FILE` | `--expected-sha256`, `--overwrite`, `--allow-unknown-extension`, `--dry-run` | Raw upload page (advanced): coordinate, file, optional expected hash, "check only" | `--overwrite` is derived from the SNAPSHOT policy (ADR 0003); unknown extensions not offered; the file extension is lowercased in the repository key |
| `validate FILE...` | - | Validate page (multi-file) and the dry-run step of every upload | Same validators, no write |
| `exists`, `versions` | - | Repository browser | Versions from the ToC, ascending |
| `ves add FILE` | `--expected-sha256`, `--overwrite`, `--dry-run` | Postponed, no priority | Raw upload of a hand-written `.ves`, coordinate taken from the file |
| `ves add-status FILE`, `ves deprecate`, `ves validity` | `--reason`, `--replacement`, `--from`, `--to` | **VES status page** (one page per VES, one form) | Raw `.status` upload as advanced action; an existing status is only replaced if the uploaded history starts with the existing one. Only VES of the selected repository, never built-in rules. Replacement must exist in the repository. Deprecation is revertible. Dates like `2026-01-01T00:00:00Z` |
| `ves latest`, `latest-release`, `latest-active` | GROUP:ARTIFACT | Shown on the VES status page and in the VES list | |

Additions that the CLI does not have: login/user management, audit view, "reload phorm" action with the `added` / `removed` VESIDs shown (also automatically after a commit), repository status page, deprecation view, version suggestion and form prefill in the wizards, `/ping` (health) and `/ready` (readiness).

## Intentionally not offered

* Delete (WORM, ADR 0003).
* Editing the repository configuration (v1).
