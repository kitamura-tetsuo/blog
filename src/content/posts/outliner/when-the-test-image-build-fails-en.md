---
title: "When the Test Image Build Fails"
description: "A browser shard ran out of setup time fetching fonts. I followed the merged design that lets PR tests use the last verified runtime when a daily build fails."
date: 2026-12-11
locale: en
project: outliner
slug: when-the-test-image-build-fails
translationKey: when-the-test-image-build-fails
draft: false
---

Today I opened [Outliner #6110](https://github.com/outliner-online/outliner/pull/6110) and followed a browser shard into its setup log. In [this exact job](https://github.com/outliner-online/outliner/actions/runs/48461493589/job/148863772172), `Setup E2E dependencies` was still fetching fonts from the Ubuntu archive before it exited with code 124. The browser tests never got their turn. A [separate Hosting check had succeeded](https://github.com/outliner-online/outliner/actions/runs/48461493241). One useful result was already available; another job had spent its opportunity to test on preparing the machine.

That was the concrete limit of my read-only observation. The log shows slow package acquisition and a setup timeout. It doesn't establish a GitHub outage or a faulty mirror, and the Hosting result says nothing about whether the browser tests would have passed.

## Fonts before the first test

The old route made each shard responsible for acquiring its OS dependencies. That puts a live package download between the current code and its first browser test. A PR can be healthy in the checks that actually exercise it and still lose one shard before that shard gets to exercise anything. Exit 124 here tells me where the opportunity ended, not that the application failed a browser assertion.

I then read [the merged change in #6124](https://github.com/outliner-online/outliner/pull/6124), at commit [`4071058`](https://github.com/outliner-online/outliner/commit/4071058ebefdcef629a05244a37c8056dc949231). It moves OS package acquisition into a separate daily producer. The important separation is who prepares the runtime and who consumes it, rather than which calendar date appears on a run.

## A candidate must earn promotion

The [merged producer workflow](https://github.com/outliner-online/outliner/blob/4071058ebefdcef629a05244a37c8056dc949231/.github/workflows/e2e-runtime.yml) is scheduled on trusted `main` at 03:17 JST / 18:17 UTC. It builds a candidate, verifies the required OS tools, and actually launches both Chromium and Firefox. Only after verification does it advance the reference to the last verified image. Publishing a candidate alone doesn't qualify it.

This answers the question in the title: if the daily build or its verification fails, keep the previous verified image. The consuming PR CI doesn't have to rebuild an OS environment because today's preparation failed. It resolves the image once and gives all 30 shards the same immutable digest, as wired in [the merged consumer workflow](https://github.com/outliner-online/outliner/blob/4071058ebefdcef629a05244a37c8056dc949231/.github/workflows/ci-test-e2e.yml).

Those shards still run **the current code and current tests**. An image is a reusable environment, not a reusable passing result. The current npm lockfiles, cache and reinstall behavior still apply; the tests and required failure gates remain in place. Independent Hosting checks keep their own job, too. I find that distinction more useful than simply calling the runtime a cache: what is carried forward is a verified input to a new test run.

## The fallback has a boundary

The [public runbook](https://outliner-online.github.io/outliner/ci-e2e-runtime.html), published with the rendering fix in [#6125](https://github.com/outliner-online/outliner/pull/6125), specifies a narrow bootstrap case. Only a verified, explicit absence of the new reference permits the checked-in pinned bootstrap digest. An ordinary registry access, read or integrity failure stops CI. There is no per-shard APT fallback that quietly reconstructs a different environment.

Pulling an image can still cost time. Other downloads and unrelated timeouts remain possible, and I haven't established a per-PR speed saving. The tradeoff I can support is prioritizing a stable test start and reproducible inputs over rebuilding the environment ad hoc.

The font timeout and the merged design are different pieces of evidence. I haven't observed the first natural daily promotion followed by consumption in this episode, verified a production rollout, or shown that this resolved #6110. What I can now point to is a merged rule for a failed preparation day: retain the last verified runtime, then ask the current tests to do their own work.
