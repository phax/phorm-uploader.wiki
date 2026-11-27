# Open Questions

## Decided

| Question | Decision |
|----------|----------|
| `.status` files and WORM | Exempt, mutable by definition ([[ADR 0003|ADR-0003-WORM-Policy]]) |
| Meaning of SNAPSHOT | Version qualifier (`1.0.0-SNAPSHOT`) |
| Spring Boot with ph-oton | Works ([[ADR 0004|ADR-0004-Spring-Boot-and-ph-oton]]) |
| Versions | Spring Boot 4.2.0, ph-oton 10.9.0 (as phoss-ap), ph-schematron 11.x |
| Roles / TOTP | `viewer`, `uploader`, `admin` / optional per user |
| Wizards | Separate wizards for XSD and Schematron/XSLT, no EDIFACT, base VES via phorm API (resolution limit: open question 1), transpiler ISO / SchXslt / SchXslt2, default SchXslt2 ([[ADR 0007|ADR-0007-Guided-Rule-Publishing]]) |
| ZIP uploads | XSD and Schematron wizards accept ZIPs; includes/imports resolved in memory |
| Resource names | `<artifact>-xsd`, `<artifact>-sch`; `-xslt` when transpiled (then only the XSLT is uploaded, no source `.sch`) |
| `ves add FILE` | Later, no priority |
| Status operations | Only for VES of the selected repository, never built-in; deprecation is revertible |
| Upload limit | Configurable, starts at 10 MB; ZIP limits via ph-commons `ZipWalkerSettings` |
| `--allow-unknown-extension`, reload | Not exposed; reload as button plus optional auto-reload |
| Docker image name | `phorm-uploader` |

## Open

| # | Question | Impact | Current assumption |
|---|----------|--------|--------------------|
| 1 | Built-in phive-rules VES are listed via the phorm API, but `requires` resolves only inside one repository (phorm loader and ph-scuba VES validator) | Wizard base VES | Needs a phorm change and an accepted-requirement mechanism in the uploader; until then only same-repository VES |
| 2 | Is it acceptable that a Schematron ZIP is stored as one preprocessed `.sch` (includes **and abstract patterns** resolved)? | Wizard B, traceability | Yes; the original ZIP hash is written to the audit log |
| 3 | In-memory transpilation: `SchematronXsltCreator` converts files; is there an in-memory path in ph-schematron 11.x? | Wizard B | Read the source in phase 6c; fallback: temporary files in a private temp directory |
| 4 | Which `PhiveUploader` call reverts a deprecation? | Status page | Read in phase 6 |
| 5 | Do phorm's and the uploader's ZIP limits stay aligned? | Uploads that phorm cannot load | One shared configuration value, documented |
