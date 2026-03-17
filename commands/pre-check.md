---
description: Run predictive impact analysis on the current plan. Shows what WILL break BEFORE you write code. Use after /plan, before /tdd.
---

# Pre-Check Command

This command invokes the **impact-analyzer** agent to predict what will break before you write a single line of code.

## What This Command Does

1. **Reads the current plan** — Finds the most recent implementation plan in context
2. **Runs 5-phase impact analysis** — Dependency map, type impact, test gaps, breaking changes, risk score
3. **Produces an Impact Report** — File-level detail on what WILL break
4. **Scores risk** — SAFE / CAUTION / DANGER / ABORT
5. **Suggests revisions** — If DANGER or ABORT, tells you exactly how to fix the plan

## When to Use

Use `/pre-check` when:
- You have just run `/plan` and have an implementation plan
- The plan touches shared modules or types
- The plan includes database schema changes
- The plan affects authentication, payments, or security
- You want the hard truth about whether the plan will work
- You are about to implement something you are not 100% confident about

**Always use `/pre-check` after `/plan` and before `/tdd`.**

## How It Works

The impact-analyzer agent will:

1. **Parse the plan** to identify all files being modified or created
2. **Map dependencies** — find every file that imports the changed files, and every file that imports THOSE files
3. **Analyze type impact** — classify each change as SAFE, CAUTION, or DANGER; predict exact type errors with file:line
4. **Find test gaps** — check test coverage for every modified file; flag BLIND spots with zero coverage
5. **Detect breaking changes** — API contract changes, schema without migrations, new env vars without deployment steps, import path breaks
6. **Calculate risk score** — single honest assessment: SAFE, CAUTION, DANGER, or ABORT

## Example Usage

```
User: /pre-check

Agent (impact-analyzer):

IMPACT ANALYSIS REPORT
======================
Plan: Add Stripe Subscription Billing
Analyzed: 2026-01-15T10:30:00Z

BLAST RADIUS
------------
Files directly modified:     5
Files with broken imports:   0 (all new files)
Files with broken types:     3
Files with failing tests:    2
Total affected files:        10

DEPENDENCY MAP
--------------
| Changed File | Direct | Transitive | Total |
|-------------|--------|------------|-------|
| src/lib/stripe.ts (new) | 0 | 0 | 0 |
| src/app/api/checkout/route.ts (new) | 0 | 0 | 0 |
| src/middleware.ts (modified) | 12 | 23 | 35 |
| src/types/user.ts (modified) | 18 | 42 | 60 |

WARNING: src/types/user.ts has 60 total dependents.

TYPE IMPACT
-----------
Plan adds required field `subscriptionTier: 'free' | 'pro' | 'enterprise'`
to UserProfile interface.

This is a NARROWING change (new required field). These files create
UserProfile objects WITHOUT this field and WILL produce type errors:

1. src/lib/auth.ts:34 — createUser() returns UserProfile without subscriptionTier
2. src/lib/test-helpers.ts:12 — createMockUser() missing subscriptionTier
3. src/components/Profile.tsx:56 — builds UserProfile from form data, missing field

TEST COVERAGE GAPS
------------------
| File | Test Exists | Covers Changed Code | Status |
|------|------------|-------------------|--------|
| src/middleware.ts | Yes | No (tier check is new) | PARTIAL |
| src/types/user.ts | No | N/A | BLIND |
| src/lib/stripe.ts | No (new) | N/A | BLIND |

The plan adds tier-checking middleware with NO test coverage.
If the tier check has a bug, paid users will be blocked from
features they paid for.

BREAKING CHANGES
----------------
1. [DANGER] Adding required `subscriptionTier` field to UserProfile.
   18 files create UserProfile objects. Plan accounts for 3. The other 15 will break.

2. [CAUTION] New env vars: STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET.
   No deployment step in plan. Webhook handler will crash on first deploy.

RISK SCORE: DANGER
==================
This plan WILL break 15 files that create UserProfile objects.
The blast radius is 60+ files through src/types/user.ts. The new
middleware logic has zero test coverage. Two required environment
variables have no deployment step.

REQUIRED PLAN REVISIONS:
1. Make subscriptionTier OPTIONAL with default 'free'. Eliminates 15 type errors.
2. Add Phase 0: "Configure environment variables in all environments."
3. Add test coverage for tier-checking middleware BEFORE deployment.
4. Add src/lib/test-helpers.ts to Phase 1 to update mock factories.
```

## Interpreting Results

| Risk Score | What It Means | What To Do |
|-----------|---------------|------------|
| **SAFE** | Low blast radius, good coverage | Proceed to `/tdd` |
| **CAUTION** | Some risks, manageable | Proceed to `/tdd`, monitor flagged areas |
| **DANGER** | Plan WILL cause breakage | Go back to `/plan` with suggested revisions |
| **ABORT** | Plan is fundamentally flawed | Stop. Rethink the approach entirely. |

## Important Notes

**This is a PRE-implementation check.** For post-implementation verification, use `/verify`.

**The analyzer is deliberately pessimistic.** It tells you what WILL break, not what might be fine. False positives are better than missed breaks.

**DANGER does not mean "give up."** It means "revise the plan before writing code." The revisions section tells you exactly what to change.

**ABORT is rare but serious.** Examples: schema change with no migration, rewriting auth with zero test coverage, changing a type used by 100+ files.

## Integration with Other Commands

The recommended workflow:

```
/plan       → Create the implementation plan
/pre-check  → Predict what will break (YOU ARE HERE)
/tdd        → Implement with test-driven development
/verify     → Post-implementation verification
/code-review → Final quality check
```

If `/pre-check` returns DANGER:
```
/pre-check  → DANGER found
/plan       → Revise the plan with suggested changes
/pre-check  → Re-check the revised plan
/tdd        → Proceed when SAFE or CAUTION
```

## Arguments

- *(none)* — Full 5-phase analysis on the current plan
- `quick` — Phases 1, 2, and 5 only (skip test gaps and breaking changes)
- `deep` — Full analysis plus real `tsc --noEmit` run and depth-3 transitive tracing
- `focus:types` — Phase 2 only (type impact)
- `focus:deps` — Phase 1 only (dependency map)
- `focus:tests` — Phase 3 only (test coverage gaps)

## Related Agents

This command invokes the `impact-analyzer` agent provided by krk808.

The related `impact-analysis` skill provides the detailed methodology.

Source files:
- `agents/impact-analyzer.md`
- `skills/impact-analysis/SKILL.md`
