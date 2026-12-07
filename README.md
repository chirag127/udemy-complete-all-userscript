> Maintained in [chirag127/udemy-complete-all-userscript](https://github.com/chirag127/udemy-complete-all-userscript). [Install](https://raw.githubusercontent.com/chirag127/udemy-complete-all-userscript/main/udemy-complete-all.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# Udemy Complete All Lectures

One click marks every remaining lecture, quiz and lab in a Udemy course as complete — without
watching or downloading anything.

## How it works

On any `/course/{slug}` or `/course/{slug}/learn/…` page (also `tcsglobal.udemy.com`), a small
floating card appears at the bottom-left with a **Mark all complete** button. On landing pages
(not `/learn/`), page load looks up the course's numeric id from the slug and caches it in
`localStorage`. Clicking the button:

1. Reads the id cached on an earlier page load. If none is cached, it shows a message and stops.
2. Pulls the full curriculum list (`subscriber-curriculum-items`). The request asks for chapter,
   lecture, practice, quiz, role-play, graded-lab and graded-role-play items.
3. Reads your progress (`subscribed-courses/{id}/progress`) to skip what's already done.
4. Marks each remaining item complete through the same POST endpoints the course UI itself uses
   (`completed-lectures/`, `completed-assignments/`, `completed-graded-labs/`,
   `completed-role-plays/`, `completed-graded-role-plays/`), at a human-ish 350–900 ms cadence.
   Quizzes have no REST completion endpoint: the script first tries `completed-lectures/`, then
   falls back to clicking the quiz's checkbox in the course sidebar (DOM toggle). That fallback
   waits 500–1000 ms between quizzes, plus fixed waits of 1200 ms after each click and 2500 ms
   after expanding collapsed sections.
5. Re-reads progress and reports `Done: X/Y complete`. The two progress re-reads have no error
   handling. If either one fails, no result is shown and the status line stays at `Marking…`.

No external services, no video seeking, no adblock interaction. It only calls APIs your
browser is already authorised to call on your own enrolled courses.

## Limits

- Works on courses you are **enrolled** in (the completion endpoints belong to
  `users/me/subscribed-courses/`).
- Marking complete is a real, server-side state change: it counts towards course progress and
  certificate eligibility. Use it on courses you intend to finish.

## Documentation

See the [migration documentation](https://github.com/chirag127/userscripts/blob/main/docs/migration.md) for source provenance, installation migration, and verification commands.

## Install

Install a userscript manager such as Tampermonkey or Violentmonkey. Then open the
[raw install link](https://raw.githubusercontent.com/chirag127/udemy-complete-all-userscript/main/udemy-complete-all.user.js).
The script has no build step and no dependencies.

## Run

1. Open the public course page `https://www.udemy.com/course/{slug}/` once. The script caches the course id in `localStorage` under `ucav_course_id_{slug}`.
2. Reload that page, or open the course again. The id is read only at page load, so on the first visit the button still reports "No cached course id" and the status line still asks you to visit the course page.
3. Click **Mark all complete** in the bottom-left card (landing or `/learn/` page).
4. The close button hides the card. The round reopen button sits inside the same hidden container, so it does not appear. The card comes back only after a page reload.

## Test

There is no automated test suite. Check syntax with:

```sh
node --check udemy-complete-all.user.js
```

Real completion runs change server-side progress. Run them only on your own enrolled courses.

## Configuration

There are no settings. Behavior is fixed in the script: curriculum types (`TYPES`), pacing (350-900 ms between writes; quiz DOM fallback 500-1000 ms between quizzes plus fixed 1200 ms and 2500 ms waits) and match patterns (`www.udemy.com`, `tcsglobal.udemy.com`).

## Project layout

- `udemy-complete-all.user.js` - canonical userscript.
- `udemy-complete-all-userscript.user.js` - byte-identical copy.
- `AGENTS.md` - agent contracts.
- `okf/` - knowledge bundle.
- `LICENSE` - MIT.
