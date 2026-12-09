---
title: "The Repository Name We Already Had"
description: "Auto-Coder received both repository names from GitHub, then lost them before it could recognize the work it already owned."
date: 2026-12-09
locale: en
project: auto-coder
slug: the-repository-name-we-already-had
translationKey: the-repository-name-we-already-had
draft: false
---

I had already followed one stalled CI repair as far as the code that sends it back to the existing Codex task. [PR #3104](https://github.com/outliner-online/auto-coder/pull/3104) addressed an authorization problem on that path. When I checked the Outliner pull requests again, though, they were being stopped earlier. This time the worker couldn't establish who owned the pull request, so it never got as far as sending anything.

## The field that disappeared on the way in

I compared what GitHub returned with what Auto-Coder handed to its ownership check. GitHub had sent both full repository names: the one containing the proposed change (`head.repo.full_name`) and the one receiving it (`base.repo.full_name`). The formatter kept the branch and commit information but dropped both names. The check downstream was right to stop with what it had. A branch name alone doesn't establish which repository it belongs to.

[Issue #3105](https://github.com/outliner-online/auto-coder/issues/3105) records where the information was lost. The important part of the reproduction was keeping the ownership check unchanged. With the old formatter, an already-owned pull request was held back. With both native names preserved, the same path could recognize it after one GitHub read. If a name was missing or conflicted with the recorded ownership, the check still held it back. [The proposed patch in #3106](https://github.com/outliner-online/auto-coder/pull/3106/files) puts the fix where the names were being lost, rather than adding a second request or filling the gaps with guesses.

## What I put in the specification

I put those boundaries in [one specification file](https://github.com/outliner-online/auto-coder-spec/pull/1/files): preserve both names, use the existing response when the ownership evidence agrees, and continue to stop on missing or conflicting evidence. A reviewer can point to the exact revision of those requirements. The number of passing jobs belongs in the linked run, where it can be checked without rewriting the specification.

I read [Every's account of a much larger project](https://tech.every.tv/entry/2026/10/14/120000) while thinking about that split. Their design documents and implementation plans for one feature reached roughly 36,000 lines. They gave the design the closer read and checked the plans chiefly for scope, order, and the size of the proposed changes. The scale is different here, but I recognize the question: which parts need a reviewer's full attention, and which just need to be easy to find?

[The required CI run for #3106](https://github.com/outliner-online/auto-coder/actions/runs/48203337359) passed all 21 jobs. At the time of writing, the specification was still awaiting independent review and adoption, and the implementation was still a draft. The check I still want to see is a previously deferred pull request moving past that check in Beta, with the very same task still responsible for it.
