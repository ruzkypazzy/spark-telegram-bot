# Bug: /board Exposes Localhost Inspect URLs to Users

## Summary
The /board command returns internal localhost URLs
(http://127.0.0.1:3333/...) in its Inspect section, leaking
host infrastructure details into public Telegram chat.

## Actual Behavior
Running /board returns an Inspect section containing:
- http://127.0.0.1:3333/missions/<mission-id>
- http://127.0.0.1:3333/kanban?mission=<mission-id>
- http://127.0.0.1:3333/trace?missionId=<mission-id>

These URLs point to the bot's own local server and are
completely unusable by the end user, while exposing
internal port and routing structure.

## Expected Behavior
The Inspect section should either be omitted from Telegram
output entirely, or replaced with a note that inspect views
are only available locally to the operator. No localhost
URLs should ever appear in public chat responses.

## Impact
High security risk. Exposes internal server port, routing
paths, and mission ID structure to any user who runs /board.

## Fix
Strip or suppress localhost URLs from all Telegram-facing
/board output. If inspect links are needed, gate them behind
an operator-only flag or omit them entirely from chat output.

## Team
Team name: Ruzkypazzy Team
Members: ruzkypazzy, yemiight, gbens0899
Discovered via: Spark Compete Bugs & Goblins Hunt — Mission #22
LLM used: Minimax 2.7
