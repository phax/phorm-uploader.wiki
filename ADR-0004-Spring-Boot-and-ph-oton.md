# ADR 0004 - Hosting ph-oton inside Spring Boot

Status: Accepted - feasibility confirmed by the owner, wiring details to be verified in phase 0

## Context

ph-oton and phoss-smp are classic Jakarta Servlet applications (Jakarta EE 10, `jakarta.servlet`).
Startup runs through a `WebAppListener` (an `ServletContextListener`, in phoss-smp `SMPWebAppListener`), and ph-oton-bootstrap5-stub registers its servlets (`PhotonAjaxServlet`, `PhotonAPIServlet`, `StreamServlet`, `UserStreamServlet`, `UserUploadServlet`, `LogoutServlet`, `ResourceBundleServlet`, `GoServlet`) from a `ServletContainerInitializer` via `PhotonStubServletInitializer.registerServlets (ServletContext)`.
The owner confirmed that running the ph-oton UI inside Spring Boot works in practice (existing project, not public, so not referenced here).
phoss-ap (public) uses Spring Boot 4.2.0 and ph-oton 10.9.0, but only `ph-oton-connect`.

## Decision

* Spring Boot with an embedded servlet container, Java 21.
* Register the ph-oton pieces explicitly as Spring beans: `ServletListenerRegistrationBean` for the application's web app listener, `ServletRegistrationBean` for the secure/public application servlets, and a `ServletContextInitializer` that calls `PhotonStubServletInitializer.registerServlets`.
* Spring is used for configuration, lifecycle, HTTP client and packaging (one executable JAR + Docker image); the UI stays ph-oton HC components.

## Remaining detail to verify

I believe, but have **not verified**, that embedded Spring Boot containers do not run `ServletContainerInitializer` implementations discovered via `META-INF/services` (only `ServletContextInitializer` beans).
If true, the stub SCI never runs and the explicit registration above is required.
Verify against the Spring Boot reference ("Embedded Servlet Container Support") and with a spike.

## Phase 0 acceptance criteria

1. Login page rendered by ph-oton in an embedded container; session cookie works.
2. Ajax and resource-bundle servlets answer; static ph-oton/Bootstrap 5 resources load.
3. Listener `contextInitialized`/`contextDestroyed` run once, in the right order relative to Spring beans.
4. Executable JAR and Docker image start.
