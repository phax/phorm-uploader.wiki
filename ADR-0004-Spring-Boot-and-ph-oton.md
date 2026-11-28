# ADR 0004 - Hosting ph-oton inside Spring Boot

Status: Accepted - verified in phase 0 (2026-11-28)

## Context

ph-oton and phoss-smp are classic Jakarta Servlet applications (Jakarta EE 10, `jakarta.servlet`).
Startup runs through a `WebAppListener` (an `ServletContextListener`, in phoss-smp `SMPWebAppListener`), and ph-oton-bootstrap5-stub registers its servlets (`PhotonAjaxServlet`, `PhotonAPIServlet`, `StreamServlet`, `UserStreamServlet`, `UserUploadServlet`, `LogoutServlet`, `ResourceBundleServlet`, `GoServlet`) from a `ServletContainerInitializer` via `PhotonStubServletInitializer.registerServlets (ServletContext)`.
The owner confirmed that running the ph-oton UI inside Spring Boot works in practice (existing project, not public, so not referenced here).
phoss-ap (public) uses Spring Boot 4.2.0 and ph-oton 10.9.0, but only `ph-oton-connect`.

## Decision

* Spring Boot with an embedded servlet container, Java 21.
* Register the ph-oton pieces explicitly as Spring beans: `ServletListenerRegistrationBean` for the application's web app listener, `ServletRegistrationBean` for the secure/public application servlets, and a `ServletContextInitializer` that calls `PhotonStubServletInitializer.registerServlets`.
* Spring is used for configuration, lifecycle, HTTP client and packaging (one executable JAR + Docker image); the UI stays ph-oton HC components.

## Verified in phase 0

* The embedded Tomcat does **not** run the `ServletContainerInitializer` of the ph-oton stub: with the explicit call removed, no stub servlet was registered and `/stream` answered 404.
  The explicit `PhotonStubServletInitializer.registerServlets` call in a `ServletContextInitializer` is therefore required.
* The application listener must be registered before the stub, which adds its own listener as a side effect (`@Order`).
* ph-oton servlets need the global scope in their constructor, which the listener creates.
  They must not be created as Spring beans (Spring would instantiate them before the listener ran); register them by class in a `ServletContextInitializer` so that the container creates them lazily.
* Without `spring-web` on the classpath Spring Boot starts as a non-web application; `spring-boot-starter-web` is used.
* The log4j artefacts of `ph-oton-bootstrap5-stub` are excluded, Spring Boot's Logback is used.
* Unmapped URLs are answered by Spring MVC and redirect to `/public`; the `/error/403` and `/error/404` pages work through an error page registrar.

The implementation is `PhotonServletConfiguration` in the repository.

## Phase 0 acceptance criteria

1. Login page rendered by ph-oton in an embedded container; session cookie works.
2. Ajax and resource-bundle servlets answer; static ph-oton/Bootstrap 5 resources load.
3. Listener `contextInitialized`/`contextDestroyed` run once, in the right order relative to Spring beans.
4. Executable JAR and Docker image start.
