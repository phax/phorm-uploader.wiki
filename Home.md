Welcome to the phorm-uploader wiki!

**phorm-uploader** is a web UI to maintain a custom [phorm](https://github.com/phax/phorm) validation-rule repository.
It offers the functionality of the `ph-scuba` command line client, but only to authenticated users.
It is a Spring Boot application (Java 21+) with a [ph-oton](https://github.com/phax/ph-oton) / ph-oton-bootstrap5 user interface.

Status: **early development** - phases 0 to 8 of the [[Implementation Plan|Implementation-Plan]] are implemented, not yet released.

## Using phorm-uploader

* [[User Guide|User-Guide]]
* [[Configuration]]
* [[Deployment]] - how the uploader, the repository and phorm fit together, with the setup steps
* [[Operations]] - health and readiness checks, Docker, backup, security notes

## Planning

* [[Architecture Overview|Architecture-Overview]]
* [[Feature Mapping|Feature-Mapping]] - ph-scuba CLI command to UI page
* [[Implementation Plan|Implementation-Plan]]
* [[Open Questions|Open-Questions]]
* [[Upstream Tasks|Upstream-Tasks]] - changes needed in phive, ph-schematron, ph-scuba, phorm

## Architecture Decision Records

* [[Decision Records|Architecture-Decision-Records]]
