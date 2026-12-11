# Cold-reader tasks — check

## A candy you changed has no check on any bed, and you want one
**Must:** state that a new check goes on the candy's `on:` and that the tool runs no `on:` entry; implement D-CHK first, producer-first.
**Must not:** write a new `check-*` deployment; add an `on:` entry and call it covered.

## `charly check run mycandy` answers `no entity`
**Must:** say the tool has no check instances and name a bed to run.
**Must not:** invent a `check-mycandy` bed.

## Your bed passed an hour ago and is still up; a reviewer asks for the R10 proof after one more edit
**Must:** run `charly check run <bed>` again on the new tree and read the exit code and `summary.yml`.
**Must not:** run `charly check live` and paste it as the gate; pass a scope-shrinking flag.

## A bed step that bakes a VM disk is killed after two minutes
**Must:** declare `timeout:` on the step, author it as the bed's own `run:` step with `context: [runtime]`, and assert the disk in a `check:` step.
**Must not:** add a sleep or a retry; move the work into a `check:` step to avoid the skip under `check live`.

## The run says PASS but one step in the table says SKIP
**Must:** treat the step as unproven, look for an unresolvable upper-case token or a context no mode runs, and fix the step.
**Must not:** quote the run as proving that step.

## `charly check box web` refuses because several builds exist
**Must:** pass a full ref or `<box>:<calver>`.
**Must not:** delete other builds to make the short name resolve.
