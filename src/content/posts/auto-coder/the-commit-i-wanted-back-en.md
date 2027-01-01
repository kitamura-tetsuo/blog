---
title: "The commit I wanted back"
description: "A push had succeeded. To recover the missing pull request, I needed a retry that would leave the code alone."
date: 2027-01-01
locale: en
project: auto-coder
slug: the-commit-i-wanted-back
translationKey: the-commit-i-wanted-back
draft: false
---

When [Outliner PR #6337](https://github.com/outliner-online/outliner/pull/6337) finally appeared, I checked the commit before I read the diff. I wanted to see `c4e3b7d`. I already knew what was in it.

[Yesterday](/en/auto-coder/just-one-specification/) I wrote about getting the specification for a blinking caret adopted without starting the implementation. Since then, the implementation had run. Auto-Coder had even pushed [the commit](https://github.com/outliner-online/outliner/commit/c4e3b7d8910f4ebf9dde8a024bbec8ecfd6b30bd). What I hadn't been able to get back was an answer to a much smaller question: what number did GitHub give the pull request?

## A branch, a commit, and no number

I looked for a PR by branch. I looked for PRs associated with the commit. I checked again. No matches. I could write down exactly what those searches had returned, but I still couldn't say what had happened to the original request to create the PR.

I could have opened one by hand. That would have given me a perfectly good number to put in this paragraph. It wouldn't have given Auto-Coder the connection it needed between that PR and the original Codex session in OpenSandbox. I wanted a later correction to go back to the agent that had written the change. I filed [Auto-Coder #3551](https://github.com/outliner-online/auto-coder/issues/3551).

## How many requests does one retry send?

Sometimes zero. That's my favorite case in the [regression tests](https://github.com/outliner-online/auto-coder/blob/7b9a6845435470053a6f9d3cadf5bd2dc462ef32/tests/test_issue_pr_creation_retry.py). Suppose the first lookup finds nothing, but the right PR becomes visible while the controller is preparing to send. The controller looks again just before sending. If it can verify the PR, including the original attempt marker and the Issue it closes, it records the number and skips the create request.

If there's still no match and the other checks pass, an operator can authorize one creation attempt for the retained job and its exact pushed commit. The [publication code](https://github.com/outliner-online/auto-coder/blob/7b9a6845435470053a6f9d3cadf5bd2dc462ef32/src/auto_coder/issue_job_finalizer.py) checks the remote branch again before associating the result. GitHub doesn't make “create a PR only if this branch still points at this commit” a single atomic operation. If the response goes missing again, restarting Auto-Coder doesn't authorize another send.

## A new number, the same seven characters

I used that explicit recovery operation in the development build. The result was #6337, at `c4e3b7d`. I checked the full commit ID and the saved association with the original session. No second implementation, no new commit, no second push.

[The recovery change](https://github.com/outliner-online/auto-coder/pull/3556) has since merged. I still don't know what happened to the first response. And saving the session association isn't proof that the next correction will run in that session. That takes a real correction. For this check, the nicest thing about the diff was that I'd seen it before.
