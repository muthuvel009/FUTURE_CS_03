# FUTURE_CS_03 – API Security Risk Analysis

**Future Interns – Cybersecurity Internship (Task 3)**

## Student Details
- **Name:** R S Muthuvel
- **Course:** B.Tech Information Technology
- **Institution:** SRM Institute of Science and Technology
- **Domain:** Cyber Security

## Assessment Scope
This API security risk analysis was performed against **OWASP Juice Shop**, an intentionally vulnerable training application hosted locally on http://localhost:3000 (127.0.0.1:3000) via Docker. This is **not** a live public production API. All checks were limited to safe, read-only HTTP GET requests using curl.exe.

## Endpoints Analyzed
| Endpoint | Method | Status | Evidence File |
|---|---|---|---|
| /rest/admin/application-configuration | GET | 200 OK | evidence/endpoint_01_app_config.txt |
| /api/Products | GET | 200 OK | evidence/endpoint_02_products_api.txt |
| /rest/user/whoami | GET | 200 OK | evidence/endpoint_03_whoami.txt |

## Key API Security Risks Identified
1. **Unauthenticated Administrative Configuration Exposure** (OWASP API2 / API5) – /rest/admin/application-configuration returns 200 OK without authentication, exposing internal/dev redirect URIs, OAuth clientId, and internal application metadata.
2. **Permissive CORS Policy** (OWASP API8) – All three endpoints return Access-Control-Allow-Origin: *, allowing any origin to read responses.
3. **Missing Content-Security-Policy Header** (OWASP API8) – API responses include X-Content-Type-Options: nosniff and X-Frame-Options: SAMEORIGIN, but omit Content-Security-Policy.
4. **Permissive Unauthenticated Status Handling** (OWASP API2 / API8) – /rest/user/whoami returns HTTP 200 OK with {"user":{}} rather than enforcing a 401 Unauthorized response for unauthenticated callers.
5. **Custom Header Information Disclosure** (OWASP API8) – X-Recruiting: /#/jobs header returned across API responses; generally low risk but unnecessary in production APIs.
