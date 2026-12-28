Run a comprehensive security scan on the codebase using OWASP Top 10 checks.

## Process

### Step 1: Dependency Audit

1. **Run npm audit**
   ```bash
   npm audit --json
   ```

2. **Report vulnerabilities by severity**
   ```
   Dependency Vulnerabilities:
   - Critical: {count}
   - High: {count}
   - Moderate: {count}
   - Low: {count}

   Details:
   {list critical and high vulnerabilities}
   ```

### Step 2: Code Security Scan

**Scope: always scan both `src/` and `api/`.** `api/` holds the server code (auth, tenant data, billing), so a scan that skips it is incomplete. If the project has no `api/`, use its server code directory instead and say so in the report. Only narrow the scope when the user passes a specific directory.

Search for common vulnerability patterns:

#### Injection Vulnerabilities (A03)
```bash
# SQL Injection
grep -rn "query.*\`\|execute.*+" --include="*.ts" --include="*.js" --exclude-dir=node_modules src/ api/

# Command Injection
grep -rn "exec\s*(\s*\`\|spawn.*shell.*true" --include="*.ts" --include="*.js" --exclude-dir=node_modules src/ api/

# XSS
grep -rn "innerHTML\s*=\|dangerouslySetInnerHTML" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --exclude-dir=node_modules src/ api/
```

#### Authentication Issues (A07)
```bash
# Weak hashing
grep -rn "createHash.*md5\|sha1" --include="*.ts" --include="*.js" --exclude-dir=node_modules src/ api/

# JWT without expiration
grep -rn "jwt\.sign" --include="*.ts" --include="*.js" --exclude-dir=node_modules src/ api/

# Hardcoded secrets
grep -rn "password\s*=\s*['\"].*['\"]\|api_key\s*=\s*['\"]" --include="*.ts" --include="*.js" --exclude-dir=node_modules src/ api/
```

#### Access Control Issues (A01)
```bash
# Missing authorization
grep -rn "findById\|findOne.*params" --include="*.ts" --include="*.js" --exclude-dir=node_modules src/ api/

# Path traversal
grep -rn "path\.join.*params\|path\.join.*query" --include="*.ts" --include="*.js" --exclude-dir=node_modules src/ api/
```

#### Security Misconfiguration (A05)
```bash
# Debug mode
grep -rn "DEBUG\s*=\s*true\|NODE_ENV.*development" --include="*.ts" --include="*.js" --exclude-dir=node_modules src/ api/

# CORS wildcard
grep -rn "origin.*\*" --include="*.ts" --include="*.js" --exclude-dir=node_modules src/ api/
```

### Step 3: Secrets Detection

1. **Run gitleaks** (required; always keep `--redact` so secrets are not printed)
   ```bash
   # Full commit history
   gitleaks git . --redact --no-banner --verbose

   # Uncommitted changes to tracked files, then staged changes
   gitleaks git . --pre-commit --redact --no-banner --verbose
   gitleaks git . --staged --redact --no-banner --verbose
   ```
   Exit code 0 means clean and 1 means leaks were found or the scan errored, so read the output. Untracked files are not covered, so check those separately. `.gitleaksignore` holds findings that were already reviewed; do not add to it without the user's approval. If gitleaks is not installed, report this step as NOT RUN rather than clean.

2. **Check for hardcoded secrets by pattern:**
```bash
# API keys and tokens
grep -rn "sk-\|pk_\|api_key\|apiKey\|secret_key\|secretKey" --include="*.ts" --include="*.js" --exclude-dir=node_modules src/ api/

# Private keys
grep -rn "BEGIN.*PRIVATE KEY\|-----BEGIN RSA" --include="*.ts" --include="*.js" --include="*.pem" --exclude-dir=node_modules src/ api/

# AWS credentials
grep -rn "AKIA\|aws_access_key\|aws_secret" --include="*.ts" --include="*.js" --exclude-dir=node_modules src/ api/
```

### Step 4: Report Findings

Format results as:

```
## Security Scan Results
Scan completed: {timestamp}
Files scanned: {count}
Directories scanned: {src/, api/}
gitleaks: {clean | N findings | NOT RUN}

### Critical Issues (Fix Immediately)
1. **[A03] SQL Injection** in `src/api/users.ts:45`
   - Description: Raw SQL query with string interpolation
   - Fix: Use parameterized queries
   - Reference: .claude/skills/security/owasp-injection.md

### High Priority
2. **[A07] Hardcoded Secret** in `src/config.ts:12`
   - Description: API key hardcoded in source
   - Fix: Move to environment variable

### Medium Priority
3. **[A05] Debug Mode** in `src/app.ts:8`
   - Description: Debug mode enabled
   - Fix: Use environment-based configuration

### Low Priority / Informational
4. **[A06] Outdated Dependency** - lodash@4.17.15
   - Known CVE: CVE-2021-23337
   - Fix: npm update lodash

### Summary
- Critical: {count}
- High: {count}
- Medium: {count}
- Low: {count}

### Next Steps
1. Address critical issues immediately
2. Create tickets for high-priority items
3. Schedule medium/low for next sprint
```

---

## Scan Scope Options

**Full scan** (default, covers `src/` and `api/` plus gitleaks):
```
/security-scan
```

**Specific directory:**
```
/security-scan src/api
```

**Specific check:**
```
/security-scan --check injection
/security-scan --check auth
/security-scan --check secrets
```

---

## Post-Scan Actions

After scan completes, offer:

1. **Create ClickUp tickets** for critical/high issues
2. **Auto-fix** simple issues (with confirmation)
3. **Generate detailed report** as markdown file
4. **Set up pre-commit hooks** for continuous scanning

---

## Integration

Before running Step 2 (Code Security Scan), READ these reference files and apply their detection patterns, manual test payloads, and per-category checks in addition to the grep patterns above:
- `.claude/skills/security/skill.md` - Main security skill (OWASP Top 10 coverage, output format)
- `.claude/skills/security/owasp-injection.md` - Injection: SQL, NoSQL, command, XSS, LDAP, path traversal + test payloads
- `.claude/skills/security/owasp-auth.md` - Auth: password storage, rate limiting, JWT, sessions, OAuth/OIDC
- `.claude/skills/security/owasp-access-control.md` - Access control: IDOR, RBAC, privilege escalation
