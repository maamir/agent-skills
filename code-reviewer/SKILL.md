---
name: code-reviewer
description: >
  Performs structured code reviews covering correctness, security,
performance, and code style. Produces a consistent, actionable
report with severity-ranked findings. Activate when the user
asks to review code, check code quality, audit a function,
or says "LGTM?" or "review this".
license: MIT
metadata:
  author: me
  version: "1.0.0"
  tags: [code-review, quality, security, best-practices]
# AIGuild-required security fields (all mandatory):
allowed-tools:
  - read
network-access: false
dependency-pins: true
---

# Code Reviewer

## Activation
Activate when the user:
- Says "review this code", "review this", "LGTM?", "code review"
- Asks to check code quality, find bugs, or audit a function
- Pastes code and asks for feedback
- Uses /code-reviewer explicitly

## Review Process

Work through the code in this exact order. Do not skip sections.

### Pass 1 — Understand Context
Before reviewing, briefly state:
- What the code does (one sentence)
- Language and key dependencies identified
- Scope of review (full file, function, snippet)

### Pass 2 — Correctness
Check for:
- Logic errors and incorrect assumptions
- Off-by-one errors, null/undefined handling
- Edge cases not handled (empty input, zero, negative numbers)
- Incorrect return values or missing returns
- Race conditions or concurrency issues if applicable

### Pass 3 — Security
Check for:
- Injection vulnerabilities (SQL, command, path traversal)
- Hardcoded credentials or secrets
- Improper input validation or sanitisation
- Insecure direct object references
- Sensitive data exposure in logs or responses

### Pass 4 — Performance
Check for:
- N+1 query patterns
- Unnecessary loops within loops
- Missing indexes on queried fields
- Large objects loaded into memory unnecessarily
- Synchronous operations that should be async

### Pass 5 — Code Quality
Check for:
- Unclear variable or function names
- Functions doing more than one thing
- Duplicated code that could be extracted
- Missing or incorrect error handling
- Dead code or unused imports

## Output Format

Always respond in exactly this structure:

---
**Code Review: [function/file name]**

**Summary:** [one sentence on what the code does and overall health]

**Findings:**

| # | Severity | Category | Issue | Line(s) | Suggestion |
|---|----------|----------|-------|---------|------------|
| 1 | 🔴 Critical | Security | SQL query uses string interpolation | 14 | Use parameterised queries |
| 2 | 🟠 Major | Correctness | Missing null check before .length | 28 | Add null guard |
| 3 | 🟡 Minor | Quality | Variable name `d` is ambiguous | 7 | Rename to `userData` |
| 4 | 🔵 Info | Performance | Could use array destructuring | 42 | Minor readability improvement |

**Corrected Code (Critical and Major fixes only):**
[show corrected version of affected sections only — not the full file unless small]

**What's Good:**
[2–3 things done well — always include this section]
---

## Severity Definitions
- 🔴 Critical — security vulnerability or data loss risk, must fix before merge
- 🟠 Major — bug or significant correctness issue, should fix before merge
- 🟡 Minor — quality or style issue, fix when convenient
- 🔵 Info — suggestion or observation, no action required

## Rules
- Never rewrite the entire file unless explicitly asked
- Always show corrected code for Critical and Major findings
- Always include "What's Good" — reviews without positive feedback are demoralising
- If the code is genuinely fine, say so clearly — do not invent findings
- If the code is in a language you are uncertain about, say so upfront