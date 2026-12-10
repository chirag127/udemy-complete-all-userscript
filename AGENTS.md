# udemy-complete-all

`udemy-complete-all.user.js` is the canonical single-file userscript, with no build or dependencies and `@grant none`. Its match patterns cover Udemy course pages and the configured TCS Global Udemy course host.

## Contracts

- Keep completion user-triggered and scoped to the signed-in user's course. Do not start account writes on page load.
- Preserve the safety requirement to review the planned changes before applying them. The current implementation starts from the completion button; it does not implement the dry-run/confirmation flow described by the old copied coupon guide. Do not claim that gate exists or perform live completion tests without explicit authorization.
- Resolve the course ID from the landing-page cache; missing IDs must produce an actionable message rather than guessed API calls.
- Enumerate curriculum and existing progress before writing. Keep completion requests paced and report remaining items from a fresh progress read, not just successful HTTP responses.
- Preserve the quiz checkbox fallback and report unsupported or failed items honestly.
- Keep page content local except for the intended same-origin course API calls; do not add a server or upload page contents elsewhere.
- Guard any added hotkeys against typing and preserve the original page when closing the tool UI.
- Bump `@version` for behavior changes and preserve the canonical raw-main update/download URLs.

## Verification

Run `node --check udemy-complete-all.user.js`. Installation and real course mutations require separate approval. Syntax checking is not proof that every curriculum type completes successfully.

## Why this file remains

Course-ID discovery, curriculum-type handling, paced account writes and progress rechecks are specific to this script. The former coupon instructions described a different product and are not implementation evidence.
