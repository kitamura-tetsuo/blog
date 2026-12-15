---
title: "The Next Test Inherited the Umask"
description: "Three older Auto-Coder tests failed after a new daemon test. The clue was a file permission setting the next test inherited."
date: 2026-12-12
locale: en
project: auto-coder
slug: the-next-test-inherited-the-umask
translationKey: the-next-test-inherited-the-umask
draft: false
---

I opened the failed source-test job for [Auto-Coder #3179](https://github.com/outliner-online/auto-coder/pull/3179) to see what had broken after adding the development daemon. [The job log](https://github.com/outliner-online/auto-coder/actions/runs/48907421110/job/150414835851) named three older tests for preparing a local pull-request repair. One reported that the checked-out source did not match the tree the test had retained. It was a reasonable clue to follow, but the checkout code wasn’t where the fix ended up.

## The next test started with a different default

The new daemon needed its state files to be private, so its Python entry function set `os.umask(0o077)`. A umask removes permission bits from newly created files. For example, if a program requests `0o666`, a mask of `0o022` leaves `0o644`; a mask of `0o077` leaves `0o600`. Existing files aren’t changed.

The tests called that entry function directly instead of always launching a separate Python process. When the function returned, it left the new umask in effect for the whole test process. The later tests were exercising the same checkout code as before, but they were creating files under a different default. Checking the order of the failing tests was more useful here than retrying each one alone.

## Keep the restriction where it belongs

[The fix](https://github.com/outliner-online/auto-coder/commit/04df1b46a84057ad1a5a1ed630e6c0b75b382961) moved the umask change to the standalone command’s `__main__` entry point. The daemon still starts with restrictive permissions when launched on its own. A caller that invokes `main()` as a function keeps its own settings. No checkout checks were relaxed.

The regression tests cover both routes: call the function and check that the caller’s mask survives; run the standalone entry in a child process and check that it chooses the restrictive mask. The [source-test run on the corrected commit](https://github.com/outliner-online/auto-coder/actions/runs/48909701789) passed. The PR is still a draft. That run verifies the candidate, not a rollout.

I’ll remember the order of this failure: the earlier test ran successfully and left the room a little different for the tests that followed. A temporary directory had already separated the files. The setting that governed how they were created needed a process boundary.
