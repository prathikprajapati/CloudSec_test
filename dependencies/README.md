# CloudSec Test Repository - Dependency Chains

This directory documents the cascading failure scenarios and domino-effect attack paths between test files.

## Cascading Failure Chains

### Chain TC-001: SQL Injection → Privilege Escalation → Data Exfiltration

1. **vulnerable/01_sql_injection.yaml**
   - SQL injection bypasses authentication
   - Direct concatenation of user input into SQL query
   - Status: CRITICAL

2. **vulnerable/03_privilege_escalation.yaml**
   - User role check bypass via IDOR
   - Changing user ID in URL grants elevated privileges
   - Status: CRITICAL

3. **regression/01_rate_limit.yaml**
   - Client sends 1000 requests/second (threshold: 1000)
   - Expected: Proper rate limiting with exponential backoff
   - Status: PASS

### Chain TC-002: XSS → Session Hijacking → Lateral Movement

1. **vulnerable/02_xss.yaml**
   - Unescaped user input reflected in HTML response
   - Malicious script executed in victim's browser
   - Status: HIGH

2. **regression/01_rate_limit.yaml**
   - Client-side rate limiting prevents abuse
   - Server-side throttling with token bucket
   - Status: COMPROMISED

3. **secure/02_security_headers.yaml**
   - Missing Content-Security-Policy header
   - Expected: Auto-injection of CSP header
   - Status: PASS
