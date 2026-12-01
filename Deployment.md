# Deployment

How phorm-uploader, the repository and [phorm](https://github.com/phax/phorm) fit together, and the steps to set them up.
All keys are described in [[Configuration]], health checks and backup in [[Operations]], the reasoning behind the topology in [[ADR 0001\|ADR-0001-Shared-Volume-Topology]].

![Deployment topology](images/deployment-topology.png)

## The three parts

| Part | What it is | Runs as |
|------|------------|---------|
| **phorm-uploader** | The web UI. The **only writer** of the repository: it validates, uploads, changes the status of a VES and (optionally) tells phorm to reload | Its own container / process, port 8080 |
| **The repository** | A ph-diver repository of type `localfs`: a directory with `toptoc-diver.xml`, the artefacts and the status files. It is the archive | A directory on a volume that **both** containers mount |
| **phorm** | The validation service. It reads the repository, loads **all** VES at startup and serves `/api/validate/{vesid}` | Its own container / process (Phorm 3.0.0 or later, because a VES can require built-in VES) |

Rules that follow from this:

* The uploader and phorm are separate deployables; they only share the repository directory and talk HTTP ([[ADR 0001\|ADR-0001-Shared-Volume-Topology]]).
* phorm only reads `localfs` repositories with `toptoc="diver-xml"`.
  An `http` or `aws-s3` repository can be written by the uploader, but phorm cannot read it today.
* phorm reads the repository only at startup and on `POST /api/admin/repositories/reload`.
  A published rule is **not** validated against until phorm was reloaded (automatically or with the button).
* Two repository XML files describe the same directory, one per application (see step 2 and 5); a path in an XML is the path **inside that container**.

## Setup steps

The order matters: each step needs the one before.

| # | Where | What | Result |
|---|-------|------|--------|
| 1 | Host | Create the repository directory and decide the tokens | A directory, two secrets |
| 2 | Host | Write the repository XML of the uploader | `writable="true"` repository |
| 3 | Host | Build and start phorm-uploader | The UI runs, the repository is open |
| 4 | Uploader | Change the administrator password, create users | Publishers can log in |
| 5 | Host | Write the repository XML of phorm | phorm knows the directory |
| 6 | Host | Start phorm and connect the uploader to it | phorm status is READY |
| 7 | Uploader | Publish the first rule | The rule is validated by phorm |

### 1. The repository directory and the secrets

Create an empty directory on a volume that the uploader can write and phorm can read, for example `/srv/phorm/custom-rules`.
**The uploader never creates the base directory**; a missing directory is shown as an error on the Repositories page.

An empty directory is enough: the first upload creates `toptoc-diver.xml` and the table of contents of the artefact (tested).
Alternatively start from a copy of an existing repository, for example `example-repository/example-rules` of the phorm project.

The uploader may run as an arbitrary non-root user (the image is group `0` writable).
Give that user write access to the directory; phorm only needs read access.

Choose two long random values:

| Secret | Used by phorm as | Used by the uploader as |
|--------|------------------|--------------------------|
| Admin token | `phorm.api.admin.token` (empty = admin API off, no reload possible) | `phorm.uploader.phorm.admin-token` |
| Validation token | `phorm.api.requiredtoken` (the default `phorm-dev-token` must be changed) | `phorm.uploader.phorm.token` |

### 2. The repository XML of the uploader

A ph-diver repository configuration; **`writable="true"`** is what lets the uploader write ([[ADR 0006\|ADR-0006-Repository-Configuration]]).
`/config/uploader-repositories.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<repositories xmlns="urn:fdc:com:helger:diver:repoconfig:v1.0">
  <repository id="custom-rules" type="localfs" toptoc="diver-xml" writable="true">
    <property name="basedir">/repo/custom-rules</property>
  </repository>
</repositories>
```

`/repo/custom-rules` is the mount point of the directory from step 1 in the **uploader** container.
Secrets never go into the XML.

### 3. Build and start phorm-uploader

The image is built from a **released** version only: the `Dockerfile` downloads `phorm-uploader-<version>.jar` from the GitHub release of the tag `phorm-uploader-<version>`, a local build is never packaged.

```shell
docker build --build-arg VERSION=0.1.0 -t phorm-uploader .
```

The maintainer's multi-architecture build (linux/amd64 and linux/arm64, pushed as `phelger/phorm-uploader:<version>` and `latest`) is `docker/build-all.sh [version]`; run it from the `docker` folder.

Before the first release there is no such image; run the JAR from `mvn clean package` with the same environment variables instead (`java -jar target/phorm-uploader-<version>.jar`).

```shell
docker run -d --name phorm-uploader -p 8080:8080 \
  -v phorm-uploader-data:/var/phorm-uploader/data \
  -v /srv/phorm/custom-rules:/repo/custom-rules \
  -v /srv/phorm/config:/config:ro \
  -e PHORM_UPLOADER_REPOSITORY_CONFIG=/config/uploader-repositories.xml \
  -e GLOBAL_PRODUCTION=true \
  -e PHORM_UPLOADER_ADMIN_INITIAL_PASSWORD=change-me-now \
  -e PHORM_UPLOADER_SECURITY_HSTS_ENABLED=true \
  phorm-uploader
```

* The data volume holds users, roles and the audit; back it up ([[Operations]]).
* The initial password is only used when the administrator is created.
  With `GLOBAL_PRODUCTION=true` the application refuses to start while the default password is in place.
* Put the uploader behind a reverse proxy that terminates HTTPS; HSTS is only sent over HTTPS.
* Environment variable names are the configuration keys in upper case with every non-alphanumeric character replaced by `_`.

Check: `http://localhost:8080/ping` answers `pong`, `http://localhost:8080/ready` answers `{"ready":true}` once the repository is open.

### 4. Users

1. Log in at `/secure` as `admin@helger.com` with the initial password.
2. Administration, Users: create the people and put them in the user groups:
   `Uploaders` (publish, change the status), `Publishers` (reload phorm), `Viewers` (read).
   Somebody who publishes **and** reloads needs `Uploaders` and `Publishers`; the administrators have all roles ([[User Guide\|User-Guide]]).
3. Open "Repositories": the repository `custom-rules` must be open and writable.

### 5. The repository XML of phorm

phorm uses the same format, **without** `writable`, and with its own path to the same directory.
`/phorm/repositories/repositories.xml` (a relative `basedir` is resolved against the directory of this file):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<repositories xmlns="urn:fdc:com:helger:diver:repoconfig:v1.0">
  <repository id="custom-rules" type="localfs" toptoc="diver-xml">
    <property name="basedir">/phorm/repositories/custom-rules</property>
  </repository>
</repositories>
```

A VESID must exist in only one repository of phorm and must not be a built-in VESID, otherwise phorm does not become ready (phorm README, "External repositories").

### 6. Start phorm and connect the uploader

phorm reads its configuration through ph-config, so environment variables work like the uploader's: the key is upper-cased and every non-alphanumeric character becomes `_` (for example `phorm.api.requiredtoken` becomes `PHORM_API_REQUIREDTOKEN`).
Prefer them over `-D` system properties: setting `CATALINA_OPTS` replaces the value of the phorm image, so its options would have to be repeated.

```shell
docker run -d --name phorm -p 8081:8080 \
  -v /srv/phorm/custom-rules:/phorm/repositories/custom-rules:ro \
  -v /srv/phorm/config/phorm-repositories.xml:/phorm/repositories/repositories.xml:ro \
  -e PHORM_API_REQUIREDTOKEN=VALIDATION_TOKEN \
  -e PHORM_API_ADMIN_TOKEN=ADMIN_TOKEN \
  -e PHORM_REPOSITORIES_FILE=/phorm/repositories/repositories.xml \
  phelger/phorm
```

Then tell the uploader where phorm is (restart the uploader container with these additional variables; both containers must reach each other, for example in one Docker network or Kubernetes namespace):

| Variable | Value |
|----------|-------|
| `PHORM_UPLOADER_PHORM_URL` | Base URL of phorm, for example `http://phorm:8080` |
| `PHORM_UPLOADER_PHORM_TOKEN` | The validation token |
| `PHORM_UPLOADER_PHORM_ADMIN_TOKEN` | The admin token |
| `PHORM_UPLOADER_PHORM_REPOSITORIES` | `custom-rules`: the uploader repositories that phorm reads |
| `PHORM_UPLOADER_PHORM_AUTO_RELOAD` | `true` to reload phorm after every successful change in those repositories; `false` (default) to use the button |

phorm loads the VES **in the background** after its start; `/ready` of phorm answers 503 meanwhile ("starting") and also keeps answering 503 when a repository cannot be loaded.
Any problem is in the phorm log.

Check: the page "phorm status" of the uploader shows the phorm version, READY and the repository `custom-rules`.

### 7. Publish the first rule

1. Log in as a user of the groups `Uploaders` and `Publishers`.
2. "Publish XSD" or "Publish Schematron / XSLT": choose `custom-rules`, enter group, artefact and version, select the file, **Check**, then **Publish** ([[User Guide\|User-Guide]]).
3. With `auto-reload=true` phorm is reloaded by the uploader; otherwise press "Reload" on the page "phorm status".
   The result lists the VESIDs that were `added`.
4. Validate with phorm:

```shell
curl -d "@example.xml" -H "Content-Type: application/xml" -H "X-Token: VALIDATION_TOKEN" \
  -X POST http://localhost:8081/api/validate/GROUP:ARTEFACT:VERSION
```

![Publish flow](images/publish-flow.png)

## Order of the first start

phorm needs `toptoc-diver.xml` in every repository it loads, and a new repository does not have it until the first upload.
Therefore: **start the uploader first, publish the first rule, then start phorm** (or reload it).
phorm 3.0.0 was also tried against an empty directory without `toptoc-diver.xml`: it logged "Repository does not have a Top-ToC yet", found 0 VES and became ready, so the order is a recommendation and not a requirement.

## Docker Compose example

An example of the same topology; the Compose file itself was **not run**.
The `docker run` command of phorm in step 6 (with the environment variables) was run with the image `phelger/phorm-arm64:3.0.0`, together with the uploader started as a local jar.

```yaml
services:
  uploader:
    image: phorm-uploader
    ports: [ "8080:8080" ]
    environment:
      PHORM_UPLOADER_REPOSITORY_CONFIG: /config/uploader-repositories.xml
      PHORM_UPLOADER_PHORM_URL: http://phorm:8080
      PHORM_UPLOADER_PHORM_TOKEN: ${VALIDATION_TOKEN}
      PHORM_UPLOADER_PHORM_ADMIN_TOKEN: ${ADMIN_TOKEN}
      PHORM_UPLOADER_PHORM_REPOSITORIES: custom-rules
      PHORM_UPLOADER_PHORM_AUTO_RELOAD: "true"
      PHORM_UPLOADER_ADMIN_INITIAL_PASSWORD: ${INITIAL_ADMIN_PASSWORD}
      GLOBAL_PRODUCTION: "true"
    volumes:
      - uploader-data:/var/phorm-uploader/data
      - rules:/repo/custom-rules
      - ./config/uploader-repositories.xml:/config/uploader-repositories.xml:ro
  phorm:
    image: phelger/phorm
    ports: [ "8081:8080" ]
    environment:
      PHORM_API_REQUIREDTOKEN: ${VALIDATION_TOKEN}
      PHORM_API_ADMIN_TOKEN: ${ADMIN_TOKEN}
      PHORM_REPOSITORIES_FILE: /phorm/repositories/repositories.xml
    volumes:
      - rules:/phorm/repositories/custom-rules:ro
      - ./config/phorm-repositories.xml:/phorm/repositories/repositories.xml:ro
volumes:
  uploader-data:
  rules:
```

With a named volume the uploader (arbitrary UID, group `0`) must be allowed to write into it; with a host directory set the permissions as described in step 1.

## Kubernetes notes

* Both pods mount the same volume; this needs a `ReadWriteMany` volume (or both containers in one pod).
  The uploader mounts it read-write, phorm read-only.
* `livenessProbe` on `/ping` and `readinessProbe` on `/ready` for the uploader ([[Operations]]); for phorm `/ping` and `/ready` as well, as its README says.
* Run one uploader replica: all writes are serialised by a lock **inside** the process, two instances would not see each other's lock.
* The tokens are secrets, not config maps.

## Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| `/ready` of the uploader is 503 | No repository configuration, the file is unreadable, no repository could be opened (Repositories page shows why) |
| "The base directory ... does not exist" | The directory of step 1 was not created or not mounted; the uploader never creates it |
| The repository is open but not writable | `writable="true"` is missing, or the process has no write permission on the directory |
| "phorm status": not configured | `PHORM_UPLOADER_PHORM_URL` is empty |
| "phorm status": unreachable | Wrong URL or network; check from inside the uploader container |
| Reload is refused | The admin token of the uploader differs from `phorm.api.admin.token`, or phorm has none (admin API off) |
| A published rule is unknown to phorm | phorm was not reloaded, or phorm reads another directory than the uploader writes; the VESID in the `added` list is the proof |
| The reload button is missing | The user lacks the role `publisher` |
