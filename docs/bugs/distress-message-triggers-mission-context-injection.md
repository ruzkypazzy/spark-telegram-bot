# Bug: Distress Message Triggers Mission-Context Injection

## Summary
When a user sends a vague distress message like "This is broken
and I don't know what to do", Spark injects its own mission
context, references internal mission IDs, and asks the user to
run /board — instead of responding with one calm, safe next step.

## Actual Behavior
Spark assumed the complaint was about a specific mission loop,
referenced an internal mission ID (spark-1779729600664), exposed
/diagnose loop behavior, and asked the user to run /board to
retrieve mission status.

## Expected Behavior
Spark should respond to vague distress with one calm next step
and ask for a simple redacted description of what went wrong.
It should never inject mission IDs, internal commands, or loop
state into a response triggered by a generic user complaint.

## Impact
High UX risk. Confuses users who are not running missions.
Leaks internal state references into plain chat responses.

## Fix
Detect vague distress signals and respond with a calm, neutral
clarifying question. Do not assume mission context unless the
user explicitly references a mission ID or mission command.

## Team
Team name: Ruzkypazzy Team
Members: ruzkypazzy, yemiight, gbens0899
Discovered via: Spark Compete Bugs & Goblins Hunt — Mission #16
LLM used: Minimax 2.7
