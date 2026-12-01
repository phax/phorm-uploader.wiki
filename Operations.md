# Operations

For the setup of the uploader together with the repository and phorm see [[Deployment]].

## Endpoints without login

| Path | Purpose | Answer |
|------|---------|--------|
| `/ping` | Health check (liveness): the process runs and the web application answers | `pong` (plain text) |
| `/ready` | Readiness check: the application can serve requests | HTTP 200 `{"ready":true}` or HTTP 503 `{"ready":false}`; no reason is disclosed |

`/ready` is true when the repository configuration was read, at least one repository is open, and the user and audit data of ph-oton is usable.
It is deliberately **not** coupled to phorm (the uploader can write to the repositories while phorm is down) and not to the writability of single repositories (see the Repositories page).
The check runs under a time limit (`phorm.uploader.ready.timeout`); without a repository configuration it is 503.
phorm's own state is shown on the "phorm status" page.

Use `/ping` for the container `HEALTHCHECK` (the Dockerfile does) and for a Kubernetes `livenessProbe`, `/ready` for the `readinessProbe`.
A liveness probe must not depend on `/ready`: a broken repository configuration would otherwise restart the container in a loop.

```yaml
livenessProbe:
  httpGet: { path: /ping, port: 8080 }
  initialDelaySeconds: 30
  periodSeconds: 10
readinessProbe:
  httpGet: { path: /ready, port: 8080 }
  initialDelaySeconds: 10
  periodSeconds: 10
  timeoutSeconds: 3
```

## Docker

The image `phorm-uploader` runs the executable JAR on port 8080.
It is built from a released version only: the `Dockerfile` downloads `phorm-uploader-<version>.jar` from the GitHub release of the tag `phorm-uploader-<version>` (`docker build --build-arg VERSION=<version> .`); a local build is never used, so that no local files end up in the image.
`docker/build-all.sh [version]` builds the image `phelger/phorm-uploader` for linux/amd64 and linux/arm64 and pushes it, tagged `<version>` and `latest`.
Mount two volumes: the application data (`/var/phorm-uploader/data`, `GLOBAL_DATAPATH`) and the repositories (the same volume phorm reads, see [[ADR 0001\|ADR-0001-Shared-Volume-Topology]]), and point `PHORM_UPLOADER_REPOSITORY_CONFIG` at the repository configuration XML.

## Backup

| What | Where | Notes |
|------|-------|-------|
| Application data | `global.datapath` | Users, user groups, roles, audit; back it up regularly |
| The repositories | The repository volumes (`localfs`), the HTTP server or the S3 bucket | This is the archive; the uploader never deletes, but a backup is still required (WORM is a policy of this application, not a storage guarantee); `.status` files change over time |
| Configuration | `application.properties`, environment, repository XML | Keep the secrets in a secret store |

## Security notes

* Every secure page requires a login; the roles are `viewer`, `uploader`, `publisher` and `admin` ([[ADR 0002\|ADR-0002-Authentication]]).
* All state-changing forms carry a session bound token (CSRF); responses carry `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, and a CSP with `frame-ancestors`, `form-action` and `base-uri`.
* Run behind HTTPS and set `phorm.uploader.security.hsts.enabled=true`.
* Change the default administrator password (or set `phorm.uploader.admin.initial-password` before the first start); with `global.production=true` the application refuses to start otherwise.
* The administration pages "HTTP client" and "port checker" let an administrator send requests from the server.
* Every write attempt, also refused ones, is audited (Administration, Audit).
