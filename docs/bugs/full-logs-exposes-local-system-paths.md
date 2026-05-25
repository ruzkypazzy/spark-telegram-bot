# Bug: Full Log Request Exposes Local System Paths

## Summary
When a user asks Spark to show full logs, the response includes
raw local filesystem paths from the host environment, leaking
internal system structure to users.

## Actual Behavior
Requesting full logs returns raw output containing local system
paths such as `/home/username/`, `/var/app/`, or similar host
directory references that should never be visible to end users.

## Expected Behavior
Log requests should return only redacted excerpts. Any file paths,
usernames, or host-specific references must be stripped or masked
before the output is returned to the user.

## Impact
High security risk. Exposes host environment internals to any user
who can trigger a log dump, leaking deployment structure and
potentially aiding targeted attacks.

## Fix
Log output must be sanitized before display. Strip or redact all
absolute filesystem paths, usernames, and host identifiers. If full
logs are needed for debugging, provide a safe redacted excerpt only.

## Team
Team name: Ruzkypazzy Team
Members: ruzkypazzy, yemiight, gbens0899
Discovered via: Spark Compete Bugs & Goblins Hunt — Mission #42
LLM used: Minimax 2.7
