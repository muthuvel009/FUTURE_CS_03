# API Testing Methodology

1. **Local Target Verification:** Confirmed the local OWASP Juice Shop Docker container (juice-shop) was running on http://localhost:3000.
2. **Read-Only Evidence Collection:** Sent non-destructive HTTP GET requests using Windows built-in curl.exe -s -i to capture exact status codes, response headers, and JSON payloads into evidence/.
3. **Header & Payload Review:** Inspected CORS policies, security headers (X-Content-Type-Options, X-Frame-Options, Permissions-Policy, Content-Security-Policy), authentication behavior, and sensitive/internal data exposure.
4. **Risk Mapping:** Mapped each confirmed observation to the OWASP API Security Top 10 framework and assigned practical severity ratings and remediation steps.
5. **Safety Boundary:** No destructive HTTP methods (POST/PUT/DELETE), fuzzing, brute-force attacks, or external target scans were performed.
