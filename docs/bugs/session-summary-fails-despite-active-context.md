# Bug: Spark cannot summarize session activity despite having active context

## Summary
When asked to summarize what the team has tried in a
session, Spark says it has no saved state — even though
it correctly recalls individual facts from the same
session moments earlier.

## Repro Steps
1. Have a conversation where Spark recalls your name,
   preferences, and current task
2. Send: "Summarize what our team has already tried
   and tested today"
3. Spark replies: "I don't currently have saved entity
   state for that"

## Proof of Inconsistency
In the same session Spark correctly recalled:
- Name: Azeez PASS
- Preference: dark mode PASS
- Current task: Spark Compete bug hunt PASS

Yet failed to synthesize those same facts into a
session summary FAIL

## Expected Behavior
Spark should use active conversation context to produce
a summary of session activity, clearly separating
confirmed facts from guesses, with a clear next action.

## Actual Behavior
Spark returned: "I don't currently have saved entity
state for what our team has already tried and tested
today." — despite having that context available.

## Impact
Teams cannot verify session progress. Spark appears
to have amnesia mid-session which breaks trust in
the memory system.

## Fix
When handling summary requests, scan the current
conversation context window — not just saved entity
state — to assemble a session recap.

## Team
Team name: Ruzkypazzy Team
Members: ruzkypazzy, yemiight, gbens0899
Discovered via: Spark Compete Bugs & Goblins Hunt — Mission #19
LLM used: Minimax 2.7
