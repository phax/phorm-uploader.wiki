# Architecture Overview

## Goal

A web UI to upload and manage artefacts (XSD, Schematron, XSLT, ZIP, VES, VES status) in ph-diver (DVR) repositories used by [phorm](https://github.com/phax/phorm) as external repositories.
Everything is behind authentication.

## Context

```
 Browser ──HTTPS──> phorm-uploader (Spring Boot + ph-oton)
                       │  ph-scuba-core / ph-scuba-phive
                       │  ph-diver-repo-config (+ -http, -s3)
                       ▼
        ┌── localfs repo (shared volume) ──┐        ┌── http / aws-s3 repos
        │                                  │        │   (not readable by phorm today)
        ▼                                  │
     phorm  <── POST /api/admin/repositories/reload (X-Token) ── phorm-uploader
   (reads localfs, toptoc=diver-xml)
```

Dependency direction: phorm-uploader -> ph-scuba -> phive -> ph-diver. ph-diver and phive must never depend on ph-scuba (rule of the ph-scuba project).

## Layers

| Layer | Responsibility | Based on |
|-------|----------------|----------|
| Web / UI | Pages, menu, forms, login | ph-oton, ph-oton-bootstrap5 (`-pages`, `-uictrls`, `-stub`) |
| Security | Users, roles, login, TOTP | ph-oton-security |
| Service | Repository registry, upload policy (WORM), serialised writes, audit, phorm reload client | own code |
| Uploader | Validation, upload, VES lifecycle | ph-scuba-core, ph-scuba-phive |
| phorm access | VESID list, repository status, reload | phorm-client (to be extended, [[Upstream Tasks\|Upstream-Tasks]] U5) |
| Storage | localfs / http / aws-s3 | ph-diver-repo-config, -repo-http, -repo-s3 |
| Host | Config, lifecycle, packaging | Spring Boot, Java 21+ |

## Stack versions

Spring Boot 4.2.0, ph-oton 10.9.0 (versions of phoss-ap), ph-schematron 11.x, Java 21+, ph-scuba and ph-diver current releases via their BOMs.
Docker image name: `phorm-uploader`.

## Cross-cutting rules

* **WORM**: see [[ADR 0003|ADR-0003-WORM-Policy]].
* **One writer at a time per repository**: a lock per repository around write + ToC update; reload after the lock is released.
* **Secrets** only via ph-config keys / environment, never in the repository config XML or logs (the CLI pins HttpClient header and wire loggers to `info` for this reason; do the same).
* **Audit**: every write attempt (also refused ones) is logged with user, coordinate, hash, outcome.
* **Validation before write**: dry-run = same pipeline without the write (`isValidResource`, `--dry-run` equivalent).
* **Request limits**: maximum upload size (configurable, default 10 MB) and ZIP walker limits (ph-commons `ZipWalkerSettings`) configured explicitly.

## Proposed code layout (not yet created)

Single Maven module `phorm-uploader` (packaging `jar`, Spring Boot executable), root package `com.helger.phorm.uploader`; split into modules only when needed.

| Package | Content |
|---------|---------|
| `...config` | `UploaderConfig` (typed access to application properties) |
| `...repo` | repository registry, per-repository lock, `WormPolicy` |
| `...service` | upload, validate, lifecycle, phorm reload client |
| `...security` | roles, login wiring, audit |
| `...ui.pub` / `...ui.secure` | pages and menu |
| `...servlet` | web app listener and servlet registration |

Coding conventions of the author apply (Hungarian notation, `m_`/`s_` prefixes, space before parentheses, `final` parameters, JSpecify annotations, Apache 2.0 header, ph-commons collections).
