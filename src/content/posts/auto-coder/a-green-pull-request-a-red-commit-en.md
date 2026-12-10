---
title: "A Green Pull Request, a Red Commit"
description: "An older Docker test deliberately failed, and GitHub recorded that failure on the newer commit Auto-Coder was waiting to merge."
date: 2026-12-10
locale: en
project: auto-coder
slug: a-green-pull-request-a-red-commit
translationKey: a-green-pull-request-a-red-commit
draft: false
---

[Outliner #6098](https://github.com/outliner-online/outliner/pull/6098) was waiting to merge. Its [ordinary CI had passed on the second attempt](https://github.com/outliner-online/outliner/actions/runs/48066588369/attempts/2). Auto-Coder still reported that CI wasn't passing. I wrote down the commit from the green run and looked up the checks attached to that commit. The failure was there, just not in the pull request's check summary.

## The test that had to fail

The job I found was a [Docker diagnostic](https://github.com/outliner-online/outliner/actions/runs/48066654208/job/147478330964). It asks for a build that should fail and then checks that the failure really stops the build. The build failed, the assertion about that failure passed, and the diagnostic saved its evidence. A red native job was the expected result of that test.

The run's name pointed to a [parent CI job](https://github.com/outliner-online/outliner/actions/runs/48066413364/job/147478228391). Its commit was `4355a488`; the diagnostic had landed on `d09e8fb7`, the newer commit with the green ordinary CI. The [dispatch code](https://github.com/outliner-online/outliner/blob/39ad4b20d46ed9d5bb3b01d646a296fda7500a70/scripts/ci/verify-server-debug-image-negative-gates.mjs#L125-L153) starts the diagnostic by branch name and then looks for a child with the parent's original commit SHA. If the branch advances between those steps, the child can leave a red check on the new commit while the parent can't recognize it as its own. The recorded runs show that mismatch. They don't tell me the exact error the parent printed.

## What the next test has to prove

I opened [Outliner #6119](https://github.com/outliner-online/outliner/issues/6119) to fix the diagnostic's attribution. Skipping every failing diagnostic at the merge gate would get rid of this particular symptom, but it would also make it easier to miss a real build failure. I want the diagnostic to keep failing in the expected way, with the result attached to the right commit.

The [specification](https://github.com/outliner-online/outliner-spec/pull/8) has since been adopted. What I want to see from the implementation is a run where the branch moves and two pieces of evidence still agree: the commit the child actually checked out, and the commit GitHub attached its result to. An ordinary Docker failure should still block CI. I haven't verified that fix yet; the green run we started with doesn't exercise it.
