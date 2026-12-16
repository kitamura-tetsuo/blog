---
title: "Eighteen seconds on a fifteen-second timer"
description: "A review of Outliner's test image found that a healthy package download could be mistaken for a stall. A signed APT fixture tested the difference."
date: 2026-12-16
locale: en
project: outliner
slug: eighteen-seconds-on-a-fifteen-second-timer
translationKey: eighteen-seconds-on-a-fifteen-second-timer
draft: false
---

The number I wanted to see in the CI log was greater than fifteen. In [Outliner PR #6178](https://github.com/outliner-online/outliner/pull/6178), fifteen seconds was the threshold for giving up on an unresponsive package download. If our test finished sooner, it couldn't tell me whether the installer would leave a slow but working mirror alone.

## When a slow mirror is still working

The change started with [Outliner #6173](https://github.com/outliner-online/outliner/issues/6173): a mirror can serve signed APT metadata and still stall later, while sending the package itself. The installer needed to be able to try the configured fallback within the existing overall deadline. The first candidate recovered from a stalled transfer, but [independent review](https://github.com/outliner-online/outliner/pull/6178#discussion_r4938835524) pointed out that a fixed fifteen-second cutoff could also interrupt a transfer that was steadily delivering bytes.

The revision measures inactivity instead. While new bytes arrive, the primary still has a chance to finish. The overall acquisition deadline remains in force, so a mirror cannot keep the build waiting indefinitely by dribbling out data.

## Let the package take its time

In the [GitHub Actions regression job](https://github.com/outliner-online/outliner/actions/runs/49694555469/job/153076424707), the primary streamed 645,312 bytes in just over 18 seconds. APT verified and installed the package, and the fixture recorded no request to the fallback. In a separate test the primary really did stall, and the fallback completed the installation. When neither source worked, the overall deadline stopped the build before it exported an image.

All five workflows passed for the revised PR. The signed APT fixture ran on the PR merged with its base for CI. That confirms how the candidate behaves in those three cases; it doesn't tell me why the original mirror stalled. At the time of writing, the PR was still a draft and the change had not been deployed.
