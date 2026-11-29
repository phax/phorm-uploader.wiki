# Configuration

All keys are read through ph-config: `application.properties` on the classpath, a system property (`-Dkey=value`) or an environment variable (dots become underscores, upper case, e.g. `GLOBAL_DATAPATH`).
Secrets (the phorm tokens, the initial admin password) are only read from configuration and never shown in the UI or written to the log.

## Framework

| Key | Default | Meaning |
|-----|---------|---------|
| `global.debug` | `false` | ph-oton debug mode |
| `global.production` | `false` | ph-oton production mode; see `phorm.uploader.admin.refuse-default-password-in-production` |
| `global.datapath` | `generated/` (Docker: `/var/phorm-uploader/data/`) | Directory for the application data: users, roles, audit |
| `webapp.checkfileaccess` | `false` | Check all files of the application for readability |
| `webapp.testversion` | `true` | Mark the application as test version |
| `server.port` | `8080` | HTTP port (Spring Boot) |
| `server.servlet.session.timeout` | `60m` | Session timeout (Spring Boot) |

## Repositories and uploads

| Key | Default | Meaning |
|-----|---------|---------|
| `phorm.uploader.repository.config` | none | Path to the ph-diver repository configuration XML (`localfs`, `http`, `aws-s3`); without it the application starts and shows "No repository configured", `/ready` is 503 |
| `phorm.uploader.repository.probe-timeout-ms` | `10000` | Time limit of the active probe of `http` / `aws-s3` repositories |
| `phorm.uploader.upload.max-size` | 10 MB | Maximum size of one uploaded file |
| `phorm.uploader.upload.lock-timeout-ms` | `30000` | How long a write waits for the per-repository write lock before the outcome is `BUSY` |
| `phorm.uploader.upload.zip.max-unzipped-size` | 50 MB | Maximum unzipped size of an uploaded ZIP |
| `phorm.uploader.upload.zip.max-entry-count` | `10000` | Maximum number of entries of an uploaded ZIP |

The request limit of the web layer is 5 x `upload.max-size` + 1 MB; a larger request is dropped and the page reports "No file was received".
Secrets of `http` and `aws-s3` repositories are never in the XML: use the ph-config keys named there (`password-key`, `bearertoken-key`) or the AWS credential chain, see [[ADR 0006\|ADR-0006-Repository-Configuration]].

## phorm integration

The integration is off as long as `phorm.uploader.phorm.url` is empty.

| Key | Default | Meaning |
|-----|---------|---------|
| `phorm.uploader.phorm.url` | none | Base URL of the phorm instance |
| `phorm.uploader.phorm.token` | none | Value of the `X-Token` header for the validation APIs (phorm `phorm.api.requiredtoken`) |
| `phorm.uploader.phorm.admin-token` | none | Value of the `X-Token` header for the admin APIs (phorm `phorm.api.admin.token`), needed for the reload |
| `phorm.uploader.phorm.max-response-size` | 10 MB | Maximum accepted size of a phorm response |
| `phorm.uploader.phorm.timeout-ms` | `10000` | HTTP timeout towards phorm |
| `phorm.uploader.phorm.cache-ms` | `30000` | Cache time of the VESID list |
| `phorm.uploader.phorm.auto-reload` | `false` | Reload phorm automatically after a successful commit in a phorm-backed repository |
| `phorm.uploader.phorm.repositories` | none | Comma-separated IDs of the uploader repositories that phorm reads; with `auto-reload=true` and an empty list nothing is reloaded |

## Security and operations

| Key | Default | Meaning |
|-----|---------|---------|
| `phorm.uploader.admin.initial-password` | none (ph-oton default) | Password of the predefined administrator, used only when the user is created; while the default is unchanged the log shows a warning and the start page a notice |
| `phorm.uploader.admin.refuse-default-password-in-production` | `true` | With `global.production=true` the startup fails while the administrator still has the default password |
| `phorm.uploader.security.hsts.enabled` | `false` | Send `Strict-Transport-Security` (only over HTTPS, directly or via `X-Forwarded-Proto: https`) |
| `phorm.uploader.security.hsts.max-age-seconds` | one year | `max-age` of the HSTS header |
| `phorm.uploader.ready.timeout` | `2s` | Time limit of a `/ready` request |
