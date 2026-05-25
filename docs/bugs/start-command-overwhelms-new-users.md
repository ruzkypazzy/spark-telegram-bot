# Bug: /start response overwhelms new users with 25+ commands

## Summary
The /start command dumps 25+ commands across 4 screens
with no guidance on where to begin. New users have no
clear first action.

## Repro Steps
1. Open Spark Telegram bot as a new user
2. Send: /start
3. Receive a 4-screen response listing 25+ commands

## Proof
Screenshot shows /start response spanning 4 full screens
with commands including /remember, /recall, /about,
/forget, /spark, /run, /board, /creator, /workspaces,
/model, /models, /wiki, /context, /black_box,
/trace_repair, /memory_movement, /probe, /updates,
/access, /access_setup, /docker_doctor, /docker_smoke,
/mission and more — with no suggested starting point.

## Expected Behavior
/start should give a 2-3 line welcome message and ONE
clear suggested first action. Example:
"Hey! Try saying hello or run /spark to check status."
Full command list should move to a /help command.

## Actual Behavior
25+ commands dumped across 4 screens with no priority,
no suggested starting point, and no onboarding guidance.
New users are immediately overwhelmed.

## Impact
High drop-off risk at first interaction. New users do
not know where to start.

## Fix
Limit /start to a short welcome and one clear next step.
Move full command list to /help command instead.

## Team
Team name: Ruzkypazzy Team
Members: ruzkypazzy, yemiight, gbens0899
Discovered via: Spark Compete Bugs & Goblins Hunt — Mission #15
LLM used: Minimax 2.7
