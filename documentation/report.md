# Task 3 Report – API Security Risk Analysis

## Student Details
- **Name:** R S Muthuvel
- **Course:** B.Tech Information Technology
- **Institution:** SRM Institute of Science and Technology
- **Internship:** Future Interns – Cyber Security (Task 3)
- **Date:** December 30, 2026

## Executive Summary
A read-only API security risk analysis was conducted against three endpoints on a locally hosted OWASP Juice Shop training instance (http://localhost:3000): /rest/admin/application-configuration, /api/Products, and /rest/user/whoami. Using curl.exe, exact HTTP status codes, headers, and JSON payloads were captured and analyzed against the OWASP API Security Top 10.

## Verified Findings Summary
- **API-01 (High):** /rest/admin/application-configuration returned HTTP 200 OK without authentication, exposing internal/dev redirect URIs (192.168.99.100:3000, localhost:4200, penguin.termina.linux.test:3000), OAuth clientId, and internal chatbot configuration (gemma4:e4b).
- **API-02 (Medium):** All three endpoints returned Access-Control-Allow-Origin: *, allowing cross-origin reads from any website.
- **API-03 (Low):** Content-Security-Policy header was omitted across responses, even though X-Content-Type-Options: nosniff, X-Frame-Options: SAMEORIGIN, and Permissions-Policy: payment=(self) were present.
- **API-04 (Low):** /rest/user/whoami returned HTTP 200 OK with {"user":{}} for unauthenticated requests rather than HTTP 401 Unauthorized.
- **API-05 (Info):** Non-essential custom header X-Recruiting: /#/jobs was exposed across all three endpoints.

## Note on Training Scope
OWASP Juice Shop is an intentionally vulnerable training application. These findings reflect its local lab behavior and do not represent a live production system.
