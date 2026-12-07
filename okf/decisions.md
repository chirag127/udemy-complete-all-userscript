---
type: Reference
description: Design decisions visible in the userscript code.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- **Cache the course id on the landing page.** A code comment says the courses API is anonymous there, but on `/learn/` pages the same call would trip a bot-wall. So the id lookup never runs on `/learn/`.
- **No guessed API calls.** Without a cached id the script shows a message and stops.
- **Read progress before and after writes.** The final count comes from a fresh progress read, not from HTTP status codes.
- **Paced writes.** Random 350-900 ms delay between POSTs. The quiz DOM fallback uses its own 500-1000 ms delay between quizzes plus fixed 1200 ms and 2500 ms waits.
- **Quiz DOM fallback.** A code comment says quizzes have no REST completion endpoint, so the script clicks the page checkbox for quizzes still pending.
- **User-triggered only.** No account writes on page load; writes start from the button.
- **No dry-run gate yet.** AGENTS.md notes the planned review-before-apply flow is not implemented.
