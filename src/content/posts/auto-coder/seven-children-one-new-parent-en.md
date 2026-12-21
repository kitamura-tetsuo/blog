---
title: "Seven children, one new parent"
description: "I restored the missing GitHub links and expected an Auto-Coder plan to resume. The plan remembered a different family."
date: 2026-12-21
locale: en
project: auto-coder
slug: seven-children-one-new-parent
translationKey: seven-children-one-new-parent
draft: false
---

The last of the seven child issues appeared under [Outliner #6236](https://github.com/outliner-online/outliner/issues/6236), and I thought the repair was nearly done. I had checked the relationship from both ends in GitHub. Each child pointed back to the right parent. The checklist and the native links finally agreed. Then I checked Auto-Coder: it still had a plan with one member, the parent.

## The links were right, but the plan was different

The parent described a project in two phases, not a feature to implement on its own. Its checklist listed the seven implementation issues. The older intake route could [turn a child’s declaration into a native GitHub link](https://github.com/outliner-online/auto-coder/blob/c7ed650842b5136f4ed67bea8f2892c7cf070923/src/auto_coder/automation_engine.py#L1738-L1799). The newer [specification intake reads the native child list](https://github.com/outliner-online/auto-coder/blob/c7ed650842b5136f4ed67bea8f2892c7cf070923/src/auto_coder/managed_family.py#L546-L556). When it first read this parent, that list was empty. It recorded a standalone plan and registered work on a specification for the parent.

There was no specification pull request, but that did not mean nothing had started. [The existing recovery route](https://github.com/outliner-online/auto-coder/issues/3278) is for a root-only plan that has not yet claimed specification work. This plan had already crossed that line. Synchronizing the declared prerequisites in GitHub fixed the graph; it did not make the old claim disappear.

## A new parent, not seven new tasks

I moved the same seven children under [Outliner #6245](https://github.com/outliner-online/outliner/issues/6245). Their issue numbers, requirements and prerequisite links stayed put. I closed the old tracker with a link to its replacement, and only marked the new tracker ready after checking all seven parent links and all seven prerequisites. The close was an administrative handoff, not a report that the work was done.

The incident and the fix are separate. The new parent is ready for normal intake; that does not yet establish specification approval or implementation. [Auto-Coder #3362](https://github.com/outliner-online/auto-coder/issues/3362) tracks restoring automatic link creation before the newer route accepts work. The rule I want that fix to preserve is simple: if you can’t prove you have the whole family, don’t start drafting for the part you happened to see.
