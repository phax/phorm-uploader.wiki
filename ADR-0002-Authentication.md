# ADR 0002 - Authentication with ph-oton-security

Status: Accepted

## Context

All functionality must be available only after authentication.
phoss-smp uses ph-oton-security (`LoggedInUserManager`, users, roles, user groups) with a secure login filter and a TOTP second-factor page.

## Decision

* Use ph-oton-security and the ready-made user management pages of ph-oton-bootstrap5-pages.
* No Spring Security.
* Every page except the login is behind login; the secure servlet pattern of phoss-smp (`SecureApplicationServlet`, `SecureLoginFilter`) is the template.
* Evaluate adopting the TOTP second factor from phoss-smp (`PageSecureUserTotp`, `SMPSecondFactorHelper`) - see [[Open Questions|Open-Questions]].
* The logged-in user ID is passed to `PhiveUploader.setAuthor (...)`, so the VES status history shows who made a change.

## Consequences

* The user store is the ph-oton XML-DAO under the application data path; it must be on persistent storage and backed up.
* Spring Boot's own HTTP endpoints (e.g. actuator) are not covered by ph-oton login and must be disabled or secured separately.
