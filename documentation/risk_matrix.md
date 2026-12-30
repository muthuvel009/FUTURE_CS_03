# OWASP API Security Risk Matrix

| ID | Risk Title | Affected Endpoint(s) | OWASP API Top 10 Category | Severity | Remediation |
|---|---|---|---|---|---|
| API-01 | Unauthenticated Admin Config Exposure | /rest/admin/application-configuration | API5:2023 Broken Function Level Authorization | High | Enforce authentication and role-based access control on all /rest/admin/* routes; strip internal/dev URIs and metadata from responses. |
| API-02 | Wildcard CORS Policy (Access-Control-Allow-Origin: *) | All 3 endpoints | API8:2023 Security Misconfiguration | Medium | Restrict Access-Control-Allow-Origin to explicit trusted origins rather than wildcard *. |
| API-03 | Missing Content-Security-Policy Header | All 3 endpoints | API8:2023 Security Misconfiguration | Low | Configure a consistent Content-Security-Policy header alongside existing security headers. |
| API-04 | Unauthenticated 200 OK on Identity Endpoint | /rest/user/whoami | API2:2023 Broken Authentication | Low | Return HTTP 401 Unauthorized (or clearly scoped public status) when no valid session/token is provided. |
| API-05 | Minor Header Metadata Disclosure (X-Recruiting) | All 3 endpoints | API8:2023 Security Misconfiguration | Informational | Remove unnecessary custom response headers from production APIs. |
