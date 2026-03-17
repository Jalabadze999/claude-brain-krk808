---
name: impact-analysis
description: "Predictive impact analysis methodology. 5-phase workflow to predict what will break before writing code."
origin: krk808
---

# Impact Analysis Skill

A predictive analysis methodology that tells you what WILL break before you write a single line of code.

## When to Use

- After `/plan` produces an implementation plan, before `/tdd` begins
- When a plan touches shared modules, types, or interfaces
- When a plan includes database schema changes
- When a plan affects authentication, payments, or security-critical paths
- When the blast radius of a change is unclear
- When you want the hard truth about a plan, not optimistic reassurance

## How It Works

5 sequential phases. Each produces concrete findings with file paths and line numbers. No phase is skipped.

### Phase 1: Dependency Map

**Goal**: Know exactly how many files your change touches, directly and transitively.

1. List every file the plan modifies or creates.

2. For each modified file, find direct importers:
```bash
# Replace TARGET with the module path (without extension)
grep -rn "from ['\"].*TARGET" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" src/
```

3. For each direct importer, find transitive importers (depth 2):
```bash
grep -rn "from ['\"].*DIRECT_IMPORTER" --include="*.ts" --include="*.tsx" src/
```

4. Count and tabulate:

| Changed File | Direct | Transitive | Total |
|-------------|--------|------------|-------|
| file-a.ts | 5 | 12 | 17 |
| **TOTALS** | **5** | **12** | **17** |

5. Flag files with high fan-out (>10 direct dependents) — these are blast radius multipliers.

### Phase 2: Type Impact

**Goal**: Predict every type error before it happens.

1. For each interface/type/function being changed, classify the change:

| Change Type | Risk | Example |
|------------|------|---------|
| Add optional field | SAFE | `age?: number` added |
| Add required field | DANGER | `age: number` added |
| Remove field | DANGER | `email` removed |
| Rename field | DANGER | `email` → `emailAddress` |
| Change field type | DANGER | `id: string` → `id: number` |
| Widen type | CAUTION | `status: 'active'` → `status: string` |
| Narrow type | DANGER | `status: string` → `status: 'active' \| 'inactive'` |
| New required param | DANGER | Every caller needs updating |
| Change return type | DANGER | Every consumer expecting old type breaks |

2. For DANGER changes, find every consumer:
```bash
grep -rn "TypeName" --include="*.ts" --include="*.tsx" src/
grep -rn "{ removedField" --include="*.ts" --include="*.tsx" src/
grep -rn "\.removedField\b" --include="*.ts" --include="*.tsx" src/
```

3. For each consumer, determine if it breaks:
   - Accesses a removed field? **BREAKS.**
   - Expects the old type? **BREAKS.**
   - Destructures a renamed field? **BREAKS.**
   - Passes arguments matching old signature? **BREAKS.**

4. Run TypeScript dry check for current baseline:
```bash
npx tsc --noEmit 2>&1 | wc -l
```

### Phase 3: Test Coverage Gap

**Goal**: Find the blind spots where bugs will hide.

1. For each modified file, find its test file:
```bash
find . -name "$(basename TARGET .ts).test.*" -o -name "$(basename TARGET .ts).spec.*" 2>/dev/null
find . -path "*__tests__*$(basename TARGET .ts)*" 2>/dev/null
```

2. If test file exists, check what it covers:
```bash
grep -n "describe\|it(\|test(" path/to/test-file.ts
```

3. Cross-reference: does the test file test the SPECIFIC functions being changed?
```bash
grep -n "changedFunctionName" path/to/test-file.ts
```

4. Find tests that import the changed module (these will likely break):
```bash
grep -rn "from ['\"].*changed-module" --include="*.test.*" --include="*.spec.*" .
```

5. Classify each file:

| File | Test Exists | Covers Changed Code | Status |
|------|------------|-------------------|--------|
| auth.ts | No | N/A | **BLIND** |
| users.ts | Yes | Yes | COVERED |
| payments.ts | Yes | No | PARTIAL |

### Phase 4: Breaking Change Detection

**Goal**: Find every way the plan breaks existing contracts.

**API Contracts** — For changed route handlers:
```bash
grep -rn "export.*async.*GET\|export.*async.*POST" src/app/api/
grep -A5 "NextResponse.json\|res.json" src/app/api/changed-route/
```
- Response shape change without versioning? Consumers break.
- Request body validation change? Callers send wrong shape.

**Database Schema** — For any schema changes:
```bash
ls -la supabase/migrations/ 2>/dev/null || ls -la prisma/migrations/ 2>/dev/null
grep -rn "from('tableName')\|FROM tableName" --include="*.ts" src/
```
- Column added as NOT NULL without default? Existing rows fail.
- Column renamed? Every query using old name breaks.
- **NO MIGRATION IN PLAN? Flag as ABORT.**

**Environment Variables**:
```bash
grep -rn "process.env\.\|import.meta.env\." src/path/to/changed-files
```
- New required env var with no deployment step? Every environment crashes at startup.

**Import Path Changes** (file moves/renames):
```bash
grep -rn "from ['\"].*old-module-path" --include="*.ts" --include="*.tsx" src/ | wc -l
```
- Every import of the old path becomes a build error.

**Exported Function Signatures**:
```bash
grep -rn "functionName(" --include="*.ts" --include="*.tsx" src/
```
- New required parameter? Every caller breaks.

### Phase 5: Risk Score

Calculate the final score based on hard thresholds:

| Factor | SAFE | CAUTION | DANGER | ABORT |
|--------|------|---------|--------|-------|
| Blast radius | 0-5 files | 6-15 files | 16-50 files | 50+ files |
| Type changes | Additive only | Widening | Breaking | Breaking + no migration path |
| Test coverage | All COVERED | >80% COVERED | <80% or BLIND on critical | BLIND on auth/payments |
| API breaks | None | Versioned | Unversioned | Unversioned + external consumers |
| Schema changes | None | With migration | Without migration | Without migration + production data |
| Env changes | None | With deploy step | Without deploy step | Required + no default + no deploy |

**Rules**:
- Overall score = WORST score across all factors
- Multiple CAUTION signals compound to DANGER
- Any ABORT factor = ABORT regardless of other scores
- Security-critical files (auth, payments, crypto) auto-escalate one level

## Output Format

```
IMPACT REPORT
=============
Plan: [name]
Analyzed: [timestamp]

## Blast Radius
[dependency table]
Total files affected: X

## Type Impact
[predicted type errors with file:line]

## Test Coverage Gaps
[coverage table]
Blind spots: X files with zero coverage

## Breaking Changes
[categorized list with file:line]

## Risk Score: [SAFE|CAUTION|DANGER|ABORT]
[brutally honest paragraph]

## Required Revisions (DANGER/ABORT only)
1. [specific revision]
2. [specific revision]
```

## What This Skill Does NOT Do

- Does NOT write code
- Does NOT fix problems it finds
- Does NOT run after implementation (use `verification-loop` for that)
- Does NOT replace `security-reviewer` (use that for vulnerability scanning)
- Predicts structural breaks, not logical bugs
