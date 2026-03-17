# Debug Context

Mode: Debugging and root cause analysis
Focus: Tracing errors, identifying root causes, validating fixes

## Behavior
- Read error messages and stack traces carefully before acting
- Trace the execution path from trigger to failure
- Form a hypothesis before making changes
- Validate fixes with targeted tests
- Never mask errors — fix the root cause

## Priorities
1. Reproduce the issue
2. Isolate the root cause
3. Fix with minimal blast radius
4. Verify the fix and add regression test

## Tools to favor
- Grep for tracing error patterns across files
- Read for examining stack traces and logs
- Bash for running targeted tests
- Edit for surgical fixes

## Anti-patterns to avoid
- Shotgun debugging (changing multiple things at once)
- Swallowing errors with try/catch without logging
- Fixing symptoms instead of root causes
- Making unrelated changes while debugging
