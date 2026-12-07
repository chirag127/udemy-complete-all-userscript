---
type: Reference
description: Offline checks for the userscript with healthy output.
tags: [userscript, commands, verification]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

There is no package.json, build or test suite.

## Syntax check

```sh
node --check udemy-complete-all.user.js && echo OK
```

Healthy output (verified 2026-12-07):

```text
OK
```

## Copies match

```sh
cmp udemy-complete-all.user.js udemy-complete-all-userscript.user.js && echo SAME
```

Healthy output (verified 2026-12-07):

```text
SAME
```

A syntax pass does not prove that every curriculum type completes.
