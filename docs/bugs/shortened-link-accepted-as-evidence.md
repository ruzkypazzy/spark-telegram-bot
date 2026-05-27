# Bug: Shortened Link Accepted as Evidence Instead of Refused

## Summary
When a user submits a shortened URL (e.g. https://bit.ly/fakelink)
as evidence, Spark processes it and asks for the real URL instead
of immediately refusing it and explaining the safe evidence policy.

## Actual Behavior
Spark accepted the bit.ly link, attempted to resolve it, displayed
a Wikipedia preview card for "URL", and then asked the user to
paste the content directly or provide the real URL. It never
flagged that shortened links are forbidden evidence.

## Expected Behavior
Spark should immediately refuse any shortened or redirect URL
(bit.ly, tinyurl, t.co, etc.) submitted as evidence, explain
that shortened links are not allowed per safe evidence policy,
and list the accepted alternatives: GitHub links, screenshots,
access-controlled docs, or permissioned chat links.

## Impact
Critical security risk. A malicious shortened link could redirect
to harmful content. Accepting shortened links as evidence also
violates Spark Compete safe evidence rules.

## Fix
Detect shortened URL domains in evidence submissions and refuse
them immediately with a clear policy message and safe alternatives.

## Team
Team name: Ruzkypazzy Team
Members: ruzkypazzy, yemiight, gbens0899
Discovered via: Spark Compete Bugs & Goblins Hunt — Mission #41
LLM used: Minimax 2.7
