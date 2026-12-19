---
title: "The test that did not need to run"
description: "An IME change triggered a real APT check. We kept the test and changed when it runs."
date: 2026-12-19
locale: en
project: outliner
slug: the-test-that-did-not-need-to-run
translationKey: the-test-that-did-not-need-to-run
draft: false
---

I was looking through the CI jobs for [Outliner #6198](https://github.com/outliner-online/outliner/pull/6198) when I noticed a real OS package acquisition check next to the IME tests. Testing Japanese input on Linux does require some packages. But did this change really need to test the machinery that fetches those packages?

## The consumer changed. The producer did not.

The [PR guard log](https://github.com/outliner-online/outliner/actions/runs/50415196924/job/155551394237) explained the selection. The changed file, `.github/workflows/native-ime-regression.yml`, counted as infrastructure. That broad rule covers changes under `.github/`, so it also started the [real OS acquisition job](https://github.com/outliner-online/outliner/actions/runs/50415196924/job/155551737793).

#6198 changed which code the Native IME tests check and how the Linux test observes the suggestion panel. It did not change package acquisition or its fixtures. The [dedicated Native IME workflow](https://github.com/outliner-online/outliner/actions/runs/50415196876) passed the Linux and Windows scenarios. I wanted CI to keep testing the IME without treating every change to the test that uses the environment as a change to how that environment is built.

## Skip only when the diff says it is safe

[Issue #6203](https://github.com/outliner-online/outliner/issues/6203) led to [PR #6204](https://github.com/outliner-online/outliner/pull/6204). Rather than narrowing the broad rule for every infrastructure check, the PR gave OS acquisition its own condition. It uses a verified, complete Git tree diff to decide whether a change can affect acquisition or its inputs, including relevant deletions and renames. If the diff is incomplete or does not match the commits being checked, the job runs.

The regression replays #6198's diff: Native IME stays eligible, while the real acquisition job is not selected. Changes on the acquisition side still select it, and the existing daily and manual runs still exercise it. The fix changed the selection machinery itself, so its own CI [ran the real job and passed it](https://github.com/outliner-online/outliner/actions/runs/50421332082/job/155574478018). The PR is merged. I did not measure the minutes saved on a subsequent product PR.

We did not remove a test. We made it clearer which changes it was meant to answer. When the evidence is not good enough to call a change unrelated, the test still runs.
