# Open Questions

| # | Question | Impact | Current assumption |
|---|----------|--------|--------------------|
| 1 | Are `.status` files exempt from the SNAPSHOT-only overwrite rule? ([[ADR 0003|ADR-0003-WORM-Policy]]) | Without the exemption `ves add-status`, `deprecate` and `validity` cannot work | Yes, exempt: append-only history inside the file |
| 2 | "SNAPSHOT" = version qualifier (`1.0.0-SNAPSHOT`), not the 4th coordinate "classifier"? | WORM check | Version qualifier (ph-diver README) |
| 3 | Roles: which split? | Authorisation | `viewer` (browse), `uploader` (validate/upload/VES lifecycle), `admin` (users, reload, settings) |
| 4 | TOTP second factor required, optional or absent? | Login flow | Optional, as in phoss-smp |
| 5 | Is `--allow-unknown-extension` offered at all? | Policy | Off, not exposed in v1 |
| 6 | Is the phorm reload automatic after each write or an explicit button? | Operational | Button plus optional auto-reload setting |
| 7 | Hosting: does the embedded container run ph-oton's `ServletContainerInitializer`? | ADR 0004 | Believed no - spike |
| 8 | Maximum upload size and ZIP limits | DoS protection | To be set in phase 8 |
| 9 | Which Spring Boot / ph-oton versions? | Build | phoss-ap uses Spring Boot 4.2.0 and ph-oton 10.9.0 - to be confirmed |
| 10 | Git/Docker image name and license of this project | Packaging | Repo has a LICENSE file; image name undecided |
