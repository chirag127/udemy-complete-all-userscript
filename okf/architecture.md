---
type: Architecture
description: How the userscript finds the course, reads progress and marks items complete.
tags: [userscript, udemy, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `udemy-complete-all.user.js`. `@grant none`, so it runs in the page context and uses same-origin `fetch` with `credentials: 'include'`.

## Flow

1. Guard: exit if `#ucav-root` already exists.
2. Read the slug from `/course/{slug}`.
3. On non-`/learn/` pages, fetch `/api-2.0/courses/{slug}/?fields[course]=id,title` and cache the id in `localStorage` key `ucav_course_id_{slug}`. The id is read into `knownId` only once at load, so the cache takes effect after a reload or a later visit.
4. On click, `completeAll()`:
   - Stops with a message if there is no slug or no cached id.
   - Pages through `/api-2.0/courses/{id}/subscriber-curriculum-items/` (page size 200).
   - Reads `/api-2.0/users/me/subscribed-courses/{id}/progress/` for completed id lists.
   - POSTs each pending item to its endpoint (`completed-lectures/`, `completed-assignments/`, `completed-graded-labs/`, `completed-role-plays/`, `completed-graded-role-plays/`). Quizzes go to `completed-lectures/`.
   - Waits 350-900 ms between writes.
   - Re-reads progress. For quizzes still pending, clicks the DOM checkbox next to `#item-completion-state-{id}`, expanding sections if needed. Waits 500-1000 ms between quizzes, 1200 ms after a click and 2500 ms after expanding.
   - Re-reads progress again and shows `Done: X/Y complete`. Neither re-read is wrapped in try/catch; a failed fetch rejects the click handler unhandled and the status line stays at `Marking…`.

## UI

A fixed card at bottom-left with a title, the **Mark all complete** button, a hide button, a status line (`#ucav-status`) and a toast (`#ucav-toast`). The round reopen button (`#ucav-reopen`) is appended inside `#ucav-root`, so hiding the root also hides it; in practice the card stays hidden until a reload. The always-on card conflicts with the parent collection AGENTS.md rule against floating launchers and unsolicited panels.
