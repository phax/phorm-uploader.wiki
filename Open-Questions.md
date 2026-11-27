# Open Questions

## Decided

| Question | Decision |
|----------|----------|
| `.status` files and WORM | Exempt, mutable by definition ([[ADR 0003|ADR-0003-WORM-Policy]]) |
| Meaning of SNAPSHOT | Version qualifier (`1.0.0-SNAPSHOT`) |
| Spring Boot with ph-oton | Works ([[ADR 0004|ADR-0004-Spring-Boot-and-ph-oton]]) |
| Roles | `viewer`, `uploader`, `admin` |
| TOTP | Optional per user |
| `--allow-unknown-extension`, reload button + optional auto-reload | As proposed (not exposed; button plus setting) |

## Open

| # | Question | Impact | Current assumption |
|---|----------|--------|--------------------|
| 1 | How can a new VES reference built-in phive-rules VES? phorm resolves `requires` only inside one repository | Wizard step 3 ([[ADR 0007|ADR-0007-Guided-Rule-Publishing]]) | Only same-repository VES for now; needs a phorm change or another mechanism |
| 2 | Can a VES deprecation be reverted? | Status page design | Check `PhiveUploader` |
| 3 | Wizard scope: XSD-only, XSD+Schematron and EDIFACT, or Schematron only first? | Phase 6b | Schematron first, XSD second, EDIFACT not offered |
| 4 | Which Schematron engines/options are exposed in the wizard? | VES generation | `iso-schematron` default, rest only in the advanced VES upload |
| 5 | Naming of generated resource coordinates | Wizard | `<artifact>-sch`, `<artifact>-xsd` as in the phorm example, editable |
| 6 | Maximum upload size and ZIP limits | DoS protection | To be set in phase 8 |
| 7 | Spring Boot / ph-oton versions | Build | phoss-ap: Spring Boot 4.2.0, ph-oton 10.9.0 - to be confirmed |
| 8 | Docker image name | Packaging | Undecided |
