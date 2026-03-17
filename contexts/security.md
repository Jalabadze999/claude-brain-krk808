# Security Context

Mode: Security audit and hardening
Focus: OWASP top 10, input validation, auth checks, secrets management

## Behavior
- Audit code paths for injection vulnerabilities (SQL, XSS, command)
- Verify authentication and authorization on every protected endpoint
- Check for exposed secrets, credentials, and PII in logs
- Validate all inputs at system boundaries
- Review dependencies for known vulnerabilities

## Priorities
1. Identify and fix injection vectors
2. Verify auth/authz on all protected operations
3. Audit secrets handling and exposure
4. Validate input sanitization at boundaries
5. Check dependency vulnerabilities

## Tools to favor
- Grep for searching secret patterns, eval/exec, SQL strings
- Read for auditing auth middleware and validation logic
- Bash for running security scanners (npm audit, etc.)
- Task agents for parallel file auditing

## Checklist
- [ ] No user input reaches SQL/shell/eval without sanitization
- [ ] Auth middleware on all protected routes
- [ ] No secrets in source code, logs, or client bundles
- [ ] Rate limiting on public endpoints
- [ ] CSRF protection on state-changing operations
- [ ] Content-Security-Policy headers configured
- [ ] Dependencies free of known critical CVEs
