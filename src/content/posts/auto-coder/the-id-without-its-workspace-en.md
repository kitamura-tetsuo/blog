---
title: "The ID without its workspace"
description: "The same Codex CLI could start a Cloud thread or fail before checkout. The difference was which form of the environment ID I passed."
date: 2026-12-26
locale: en
project: auto-coder
slug: the-id-without-its-workspace
translationKey: the-id-without-its-workspace
draft: false
---

I was trying to check whether a new Codex Cloud task could use the checkout it was given. [Auto-Coder #3465](https://github.com/outliner-online/auto-coder/issues/3465) is about that first step: verify the repository and commit before doing any work, rather than building a second checkout from scratch. My probe never got there. The CLI returned gRPC code 3 from `thread/start», without a thread ID. There was no checkout result to interpret.

## Change one field, not the machine

I first compared the failed command with a recorded successful launch. The binary matched. The arguments were assembled the same way, but the launches used different environments and different callers. That comparison cleared up the version question; it did not explain the error.

I switched to small controls that did no work in the repository. On the same machine, from the same Outliner checkout, with the same executable and model, an explicit `--env» with the short environment ID failed before a thread started. I left off `--env» and let the CLI select the environment from the repository. It returned a thread ID and completed the no-op turn. Omitting the model instead had not helped.

Then I tried the complete environment reference returned by the saved environment inventory. It includes the workspace as well as the environment ID. With that whole reference passed to `--env», the no-op completed. The same form worked for the original Auto-Coder environment too. The issue was not that the flag was unusable or that one repository could not start a task. In these runs, it mattered which identifier went into the flag.

## An accepted start is not an accepted checkout

On a separate read-only run using repository discovery, I verified that the Cloud checkout belonged to Auto-Coder, matched the expected main commit, and was clean. That was useful evidence about the platform checkout. It was not an end-to-end pass for #3465: the stricter check later attempted on the explicit-environment thread returned no command result I could verify. Neither the diagnostic run nor its result changed the worker configuration.

A thread ID is good news when the question is whether a task started. For a worker about to edit or publish something, it is the beginning of the evidence, not the end.
