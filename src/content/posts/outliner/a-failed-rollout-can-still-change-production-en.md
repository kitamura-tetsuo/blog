---
title: "A failed rollout can still change production"
description: "A Firebase deploy stopped halfway. The run, the rollout receipt, and the live service each answered a different question."
date: 2026-12-23
locale: en
project: outliner
slug: a-failed-rollout-can-still-change-production
translationKey: a-failed-rollout-can-still-change-production
draft: false
---

The checks for the commit that merged [Outliner #6229](https://github.com/outliner-online/outliner/pull/6229) finished successfully. The separate [Firebase deployment](https://github.com/outliner-online/outliner/actions/runs/51229698444) ended in red. I wanted to know what the red result actually meant before suggesting that we run it again.

## The receipt stops at the next question

The [serial deploy script](https://github.com/outliner-online/outliner/blob/0032d351dc27b82dfff94679be0cb34f8919aa36/scripts/deploy-firebase-serial.py) deploys one function at a time. Before calling the CLI, it records that the request *may have been sent*. It only checks off the function after verifying the ready revision, traffic, and source. Hosting, Firestore rules, and Storage come after the functions.

The [rollout receipt](https://github.com/outliner-online/outliner/actions/runs/51229698444/artifacts/17620413885) had nine verified functions and one entry that still said the request might have been sent. The CLI exited with an error at that tenth function. That told me why the script stopped, but not whether the cloud had applied the request.

## Read the service before pressing retry

I checked the tenth function without invoking it or changing it. Its new revision was ready and receiving all traffic, and all six files recorded in the receipt matched the immutable deployed source. The next function still showed its previous revision. The deploy had changed production and still had not finished. Those facts aren't contradictory.

The script didn't reach Hosting, rules, or Storage in that run, and the exit code alone doesn't explain why the CLI reported failure. I did not rerun or roll back the deployment. A CI result tells me how the process ended; a receipt tells me where it lost certainty. To decide what to do next, I needed to read the thing the process actually changed.
