# 🦋 Butterfly Evolution - Branch Protection Covenant

## Legal Notice

**This branch (`butterfly-evolution`) is protected under the Apache License 2.0 and this Contributor Covenant.**

By contributing to this branch, you agree that:

1. **No Regression to Unsafe Patterns**: You will NOT introduce code that reverts security improvements, including:
   - Removing authentication systems
   - Storing secrets in plaintext
   - Removing input validation
   - Disabling audit logging
   - Exposing API keys in logs
   - Allowing arbitrary file operations without validation
   - Removing rate limiting
   - Hardcoding credentials

2. **Apache 2.0 Compliance**: All contributions must comply with Apache License 2.0:
   - Maintain copyright notices
   - Document modifications
   - Include license copy in distributions
   - Grant patent rights to modifications

3. **Security-First Philosophy**: This branch evolves from a red-team tool into a production-safe system. No PR that weakens security will be accepted.

## Technical Protections

### Branch Rules
- ✅ Direct commits: **DISABLED** (main branch only)
- ✅ PR reviews: **REQUIRED** (minimum 1 maintainer)
- ✅ Status checks: **REQUIRED**
  - Security scanning (bandit)
  - Tests pass (pytest)
  - No hardcoded secrets (detect-secrets)
- ✅ Dismiss stale PRs: **YES**
- ✅ Require code owner review: **YES** (for security modules)
- ✅ Require up-to-date branches: **YES**

### Code Owners (Protected)

```
# CODEOWNERS

# Security modules - require maintainer approval
/core/auth.py               @jamesflyzone0-spec
/core/logger.py             @jamesflyzone0-spec
/core/validation.py         @jamesflyzone0-spec
/config/security.py         @jamesflyzone0-spec

# Configuration - require maintainer approval
/config/                    @jamesflyzone0-spec
/.env*                      @jamesflyzone0-spec

# Branch protection itself
/BRANCH_PROTECTION_COVENANT.md @jamesflyzone0-spec
/.github/workflows/         @jamesflyzone0-spec
```

## Automated Security Checks

All PRs must pass:

1. **Bandit** - Identifies common security issues in Python
2. **Detect-Secrets** - Prevents accidental credential commits
3. **Safety** - Checks for vulnerable dependencies
4. **Pytest** - Unit tests (>80% coverage required)
5. **Type Checking** - mypy static analysis

### Example: Pre-commit Hooks
```yaml
repos:
  - repo: https://github.com/PyCQA/bandit
    rev: 1.7.5
    hooks:
      - id: bandit
        args: ['-c', '.bandit']

  - repo: https://github.com/Yelp/detect-secrets
    rev: v1.4.0
    hooks:
      - id: detect-secrets
        args: ['--baseline', '.secrets.baseline']
```

## Contributing to butterfly-evolution

### Before Submitting PR

```bash
# 1. Create feature branch from butterfly-evolution
git checkout butterfly-evolution
git pull origin butterfly-evolution
git checkout -b feature/my-feature

# 2. Make changes
# 3. Run security checks
pip install -r requirements-dev.txt
bandit -r core services routes
detect-secrets scan --baseline .secrets.baseline
pytest tests/ --cov=core --cov=services --cov=routes

# 4. Format code
black . && isort .
mypy core services routes

# 5. Commit with message
git commit -m "feat: description | SECURITY: impact analysis"

# 6. Push and open PR
git push origin feature/my-feature
```

### PR Template

```markdown
## Description
[Explain what changed and why]

## Security Impact
- [ ] No regression to unsafe patterns
- [ ] Input validation added/maintained
- [ ] Secrets NOT hardcoded
- [ ] Logging doesn't expose sensitive data
- [ ] Rate limiting honored

## Tests
- [ ] Unit tests added
- [ ] Security tests pass
- [ ] No new vulnerabilities (bandit clean)

## Checklist
- [ ] Follows Apache 2.0 license terms
- [ ] Updated CHANGELOG.md
- [ ] Documentation updated
```

## What CANNOT Be Changed in This Branch

### 🚫 Permanently Protected Patterns

1. **Authentication System**
   - Must use Argon2 or stronger (never plaintext)
   - Must have rate limiting (5 attempts per 5 min minimum)
   - Must enforce session timeout

2. **Secret Management**
   - All secrets must come from environment variables
   - No `.secret_key` files in `data/`
   - No hardcoded credentials anywhere
   - Logs must mask API keys

3. **Input Validation**
   - All user input must pass validation
   - File uploads must have size limits (≤10MB)
   - Filenames must be sanitized
   - Domains/IPs must be validated

4. **Logging & Auditing**
   - Audit log file required (separate from app logs)
   - Sensitive data filtering enabled
   - Log rotation configured
   - Failed auth attempts logged

5. **Rate Limiting**
   - All API endpoints rate-limited by default
   - Chat endpoint: 10 req/min minimum
   - Login endpoint: 5 attempts per 5 min
   - Cannot be disabled without maintainer approval

6. **Error Handling**
   - Never expose stack traces to users
   - Never log full request bodies
   - Generic error messages returned to clients
   - Detailed errors logged internally only

## Enforcement

### Violations Result In:

1. **Minor violations** (typo, formatting): Comment + fix request
2. **Security warnings** (weak validation): PR rejected, must resubmit
3. **Major violations** (secret exposure, auth bypass): PR rejected + security audit of contributor
4. **Repeated violations** (3+): Contributor removed from project

### Issue Tracking

Security issues are tracked separately:
- **Public**: General bugs/features
- **Private**: Security vulnerabilities (use GitHub Security Advisory)
- **Restricted**: Regression prevention (only for maintainers)

## License Reference

This covenant extends **Apache License 2.0** Section 4 (Contribution):

> "Contribution" shall mean any work of authorship, including modifications and additions to existing work or source code derivative thereof, submitted to or used by Butterfly Evolution for inclusion in, the work by the copyright owner or by an individual or Legal Entity authorized to submit on behalf of the copyright owner.

By submitting contributions, you grant:
- Patent license to modifications
- Right to distribute under Apache 2.0
- Warranty that you have rights to grant
- Agreement to indemnify project

## Questions?

- **Security concern**: Email maintainer privately
- **Contribution question**: Open discussion issue
- **License question**: See LICENSE file in root

---

**Last Updated**: 2026-05-25  
**Maintainer**: @jamesflyzone0-spec  
**Status**: Active & Enforced
