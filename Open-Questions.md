# Open Questions

## Decided

| Question | Decision |
|----------|----------|
| `.status` files and WORM | Exempt, mutable by definition ([[ADR 0003|ADR-0003-WORM-Policy]]) |
| Meaning of SNAPSHOT | Version qualifier (`1.0.0-SNAPSHOT`) |
| Spring Boot with ph-oton | Works ([[ADR 0004|ADR-0004-Spring-Boot-and-ph-oton]]) |
| Roles | `viewer`, `uploader`, `admin` |
| TOTP | Optional per user |
| Wizards | Separate wizards for XSD and Schematron/XSLT, no EDIFACT, base VES via phorm API (resolution limit: open question 1), transpiler choice ISO / SchXslt / SchXslt2 with SchXslt2 default |
| `--allow-unknown-extension`, reload button + optional auto-reload | As proposed (not exposed; button plus setting) |

## Open

| # | Question | Impact | Current assumption |
|---|----------|--------|--------------------|
| 1 | Built-in phive-rules VES are listed via the phorm API, but `requires` resolves only inside one repository (phorm loader and ph-scuba VES validator) | Wizard base VES | Needs a phorm change and an accepted-requirement mechanism in the uploader; until then only same-repository VES |
| 2 | Can a VES deprecation be reverted? | Status page design | Check `PhiveUploader` |
| 3 | Exact API of `SchematronXsltCreator` / `SchematronEngineSettings` for transpiling | Wizard B | Read the source in phase 6c |
| 4 | Naming of generated resource coordinates | Wizards | `<artifact>-sch`, `<artifact>-xsd`, editable |
| 5 | When transpiling, also store the source `.sch`? | Provenance vs. repository size | Yes, as a second artefact, switchable |
| 6 | Maximum upload size and ZIP limits | DoS protection | To be set in phase 8 |
| 7 | Spring Boot / ph-oton versions | Build | phoss-ap: Spring Boot 4.2.0, ph-oton 10.9.0 - to be confirmed |
| 8 | Docker image name | Packaging | Undecided |
