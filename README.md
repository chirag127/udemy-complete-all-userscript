> Maintained in [chirag127/udemy-complete-all-userscript](https://github.com/chirag127/udemy-complete-all-userscript). [Install](https://raw.githubusercontent.com/chirag127/udemy-complete-all-userscript/main/udemy-complete-all.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# Udemy Complete All Lectures

One click marks every remaining lecture, quiz and lab in a Udemy course as complete — without
watching or downloading anything.

## How it works

On any `/course/{slug}` or `/course/{slug}/learn/…` page (also `tcsglobal.udemy.com`), a small
floating card appears at the bottom-left with a **Mark all complete** button. Clicking it:

1. Resolves the course's numeric id from the slug.
2. Pulls the full curriculum list (`subscriber-curriculum-items`) — lectures, quizzes, practice
   and lab items.
3. Reads your progress (`subscribed-courses/{id}/progress`) to skip what's already done.
4. Marks each remaining item complete through the same POST endpoints the course UI itself uses
   (`completed-lectures/`, `completed-assignments/`, `completed-graded-labs/`,
   `completed-role-plays/`, `completed-graded-role-plays/`), at a human-ish 350–900 ms cadence.
   Quizzes have no REST completion endpoint: the script first tries `completed-lectures/`, then
   falls back to clicking the quiz's checkbox in the course sidebar (DOM toggle).
5. Re-reads progress and reports `X/Y complete`.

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
2. Open the course (landing or `/learn/` page). Click **Mark all complete** in the bottom-left card.
3. Use the close button to hide the card. The round button brings it back.

## Test

There is no automated test suite. Check syntax with:

```sh
node --check udemy-complete-all.user.js
```

Real completion runs change server-side progress. Run them only on your own enrolled courses.

## Configuration

There are no settings. Behavior is fixed in the script: curriculum types (`TYPES`), pacing (350-900 ms between writes) and match patterns (`www.udemy.com`, `tcsglobal.udemy.com`).

## Project layout

- `udemy-complete-all.user.js` - canonical userscript.
- `udemy-complete-all-userscript.user.js` - byte-identical copy.
- `AGENTS.md` - agent contracts.
- `okf/` - knowledge bundle.
- `LICENSE` - MIT.
