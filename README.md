# CloudSec Test Repository

A comprehensive security test suite for the CloudSec project, containing edge cases, regression tests, secure implementations, and vulnerability demonstrations with explicit dependency chains for cascading failure analysis.

## Structure

`
├── README.md                 # This file - test suite overview
├── edge-cases/              # Functional edge cases and stress tests
│   ├── attack.yaml          # Brute force attack scenario
│   ├── 01_large_file_upload.yaml
│   └── 02_concurrency.yaml
├── regression/              # Regression tests for security controls
│   ├── test.yaml            # Valid login regression test
│   ├── 01_rate_limit.yaml
│   └── 02_command_injection.yaml
├── secure/                  # Secure implementation examples
│   ├── secure_auth.yaml     # Secure authentication flow
│   ├── 01_jwt_validation.yaml
│   └── 02_security_headers.yaml
├── vulnerable/              # Intentional vulnerability demonstrations
│   ├── weak_password.yaml   # Weak password acceptance
│   └── 01_sql_injection.yaml
└── dependencies/            # Cascading failure chain documentation
    └── README.md
`

## Test Categories

- **edge-cases/** - Functional edge cases (large files, concurrency, null refs)
- **regression/** - Defensive regression tests (rate limiting, command injection, JWT, security headers)
- **secure/** - Proper security implementations (secure auth, JWT validation, security headers)
- **vulnerable/** - Intentionally vulnerable test cases (weak passwords, SQL injection)

## Dependency Chains

See dependencies/README.md for detailed cascading failure scenarios:
- **TC-001:** SQL Injection → Privilege Escalation → Data Exfiltration
- **TC-002:** XSS → Session Hijacking → Lateral Movement

## Usage

Each YAML file contains test scenarios with:
- Scenario description
- Expected behavior
- Status (PASS, FAIL, RESOLVED, etc.)
- Vulnerability details where applicable

## Status

All tests are verified and documented. No files have been deleted during restructuring - only consolidated into a cleaner hierarchy.
