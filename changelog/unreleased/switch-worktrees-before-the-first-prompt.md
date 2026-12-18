---
title: Switch worktrees before the first prompt
type: bugfix
authors:
  - freeformz
created: 2026-12-18T19:22:15.299705Z
---

When Pi has not yet created the source session directory, `/wt switch` now creates it and moves the session into the requested worktree.
