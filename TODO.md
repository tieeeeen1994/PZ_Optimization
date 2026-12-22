# Zomboid Fixes to PZ Optimization: what is left

This file lives only on this fork's `master`. Upstream (xD3I/PZ_Optimization) has no such file. Pull request branches start
from `upstream/master`, never from this fork's `master`, so the file never ends up in a pull request.

Background: issue [#160](https://github.com/xD3I/PZ_Optimization/issues/160). The optimizations of Zomboid Fixes' Java add-on
move into PZ Optimization one pull request at a time; multiplayer and game fixes stay in Zomboid Fixes.

## Sent

- **Loading screen freeze** (`pzopt.LuaZombie.frameStart`): pull request
  [#165](https://github.com/xD3I/PZ_Optimization/pull/165), branch `loading-freeze`. Waiting for review.
- **An added craft ingredient is tested twice** (`CraftRecipeData.InputScriptData`): pull request
  [#166](https://github.com/xD3I/PZ_Optimization/pull/166), branch `craft-add-input`, ready for review since 2026-12-21
  (its description has the full `scripts/test.sh` result). Zomboid Fixes patch: `CraftAddInputOnce`.
- **Recipe cache that only grows** (`HandcraftLogic`, new override): pull request
  [#168](https://github.com/xD3I/PZ_Optimization/pull/168), branch `recipe-cache`, loop item Z2, opened 2026-12-21 (before
  the review of #165 / #166: the user's call). Zomboid Fixes patch: `HandcraftRecipeCacheLeak`.
- **Queued amount per item** (`CraftRecipeManager.itemGetQueuedAmount`, `pzopt.QueuedAmount`): pull request
  [#169](https://github.com/xD3I/PZ_Optimization/pull/169), branch `queued-amount`, loop item Z3, opened 2026-12-21. Zomboid
  Fixes patch: `CraftQueuedAmount` (both patches).

#166, #168 and #169 each have a "Conflicts" section (from `git merge-tree` between the branches): `LoopAb` (all take index
245), `docs/override-edits.md` (all append), the `LoopRoundTwelveTest` line (#166 against the other two),
`pzopt_optimizations_classes.lua` (#168 against #169, build output), and the exact counts, which merge without a conflict
but stay 241 where they must become 242 / 243 (`LoopExactTest` fails). Whichever is merged first, rebase the others onto it,
renumber (next index 246), raise the counts, rebuild, run `scripts/test.sh`, force-push the branch.

Issue #160 lists both as cross-references (each pull request names #160), so no separate comment was posted. On
2026-12-22 all four branches were rebased onto upstream 619ae5d1 (release 2585ec6a): upstream's GPU pass appended to
`docs/override-edits.md`, which conflicted with every branch's own append; both texts kept, code unchanged (`git range-diff`),
not rebuilt. GitHub shows all four mergeable. No review on any yet.

## Open on what is sent

- #166 has no check run in the game (`devLoopCheck` while crafting a queued batch), only the unit test. Do one if the
  maintainer asks before the item stays in `exact`.
- #165 and #166 are not played in the game from these branches; the same two edits have run from Zomboid Fixes' agent.
- `GcChoiceTest` failed only because the old WSL machine had 6 GB of RAM. The Windows PC's WSL has 15 GB: a full
  `scripts/test.sh` there should pass it, if the maintainer asks for a clean run.

## Next, in order

1. Wait for the maintainer's review of #165, #166, #168 and #169; change what he asks for on the same branches
   (`git fetch upstream` and rebase first if upstream has moved past them).
2. After each merge, rebase the remaining round-13 branches as above.

## Details of #168 and #169

- **Recipe cache that only grows** (Zomboid Fixes patch `HandcraftRecipeCacheLeak`): branch `recipe-cache` (from
  `upstream/master` 62155e89), commit 7e59418e, loop item **Z2** (index 245), in `exact`: pull request #168.
  - New override `HandcraftLogic` (Vineflower of 42.23.0, added to `OVERRIDES` in `scripts/build.sh` and
    `scripts/regen-overrides.sh`). `rebuildCachedRecipeInfo` also clears the base class's `cachedRecipeInfos` where it clears
    its own. The base map is left alone (`getCachedRecipeInfo` reads it); dropped entries go to the garbage collector, not
    the base pool, because the map can still answer with some of them.
  - No `devLoopCheck` mode, against the first plan: the item changes no value anything reads (the base list is read only by
    `BaseCraftingLogic.rebuildCachedRecipeInfo`, which `HandcraftLogic` never calls). Say so in the pull request.
  - Test `LoopRecipeCacheTest` (own name: #166 has `LoopRoundThirteenTest`): a `HandcraftLogic` subclass made with
    `Unsafe.allocateInstance`, 20 rebuilds of 50 recipes: base list 50 with Z2, 1000 without (the "without" half is the
    broken-on-purpose check). `LoopRoundTwelveTest` now checks `count() > I_K26` (as #166 does).
  - `docs/override-edits.md` entry, `pzopt_optimizations_classes.lua` regenerated (HandcraftLogic under `loops`), counts 241.
  - Checked 2026-12-21 on the Windows PC: `scripts/build.sh` in WSL 6 min, bytecode audit 0 mismatches; the three loop tests
    pass. Full `scripts/test.sh` in WSL (30 min): every test passes, `GcChoiceTest` too (15 GB in WSL here). Not played in
    the game.
  - Conflicts with #166 by design: both are round 13 and change the same count lines (`LoopExactTest`, `Config`, the options
    note, `LoopAb.EXACT`), the same `LoopAb` id slot (245) and the `LoopRoundTwelveTest` line. Whichever is merged second:
    rebase, Z2 takes the next index, the counts go to 242.
- **Queued amount per item** (Zomboid Fixes patch `CraftQueuedAmount`): branch `queued-amount` (from `upstream/master`
  62155e89), commit 0a235e83, loop item **Z3** (index 245), in `exact`: pull request #169.
  - `pzopt.QueuedAmount` (port of `zfix.rt.QueuedAmount`, 42.23 only: the consume-from-item script's amount): the queue read
    once per state (table, size, first and last action, current action, `craftStarted`) into item -> reserving input lines,
    summed with the game's arithmetic in the game's order. Hook at the top of `CraftRecipeManager.itemGetQueuedAmount` (the
    game's walk below it unchanged). `CraftRecipeData.setManualInputsFor` wraps the game's body, moved unchanged into
    `pzoptSetManualInputsFor`, in `QueuedAmount.enter` / `exit`: each item's answer kept for that call.
  - Check mode: with `devLoopCheck` every call also runs the game's walk (`QueuedAmount.inStock` lets it past the hook) and
    compares.
  - Test `LoopQueuedAmountTest`: 300 random queues changed between questions the ways the game changes them, with and without
    a ratio, inside and outside the scope: 43200 answers, 0 different. Broken on purpose (`craftStarted` dropped from the
    state): 330 different, fails.
  - Checked 2026-12-21: build 0 mismatches; `LoopQueuedAmountTest`, `LoopExactTest`, `LoopRoundTwelveTest` pass. Full
    `scripts/test.sh` in WSL: every test passes, `GcChoiceTest` too. Not played in the game: a queued batch craft with `devLoopCheck=true` would compare every
    call in play.
  - Same round-13 conflicts as above (id slot 245, the counts, the `LoopRoundTwelveTest` line), with #166 and `recipe-cache`.
  - After the maintainer merges it, Zomboid Fixes' `CraftQueuedAmount` (both patches) skips on pzopt's changed code: mark
    it fixed for that build (see "After the maintainer merges one").

## Still to write

Nothing: every optimization planned for a pull request is written.

## Not planned as a pull request

- **Ownerless zombies checked every server update** (Zomboid Fixes patch `ZombieOwnerChecks`,
  `NetworkZombiePacker.updateAuth`): server side only, and PZ Optimization does not test multiplayer. Mention it in the
  issue if the maintainer wants it.
- `CraftInputItems`: PZ Optimization's own loop item B1097 already does it.

## Setting up on another computer

Nothing of this work exists only on one machine: the branches (`recipe-cache` too, before its pull request) and this file
are pushed. A new machine needs:

- A clone of this fork with `upstream` = xD3I/PZ_Optimization (`git remote add upstream ...`, `git fetch upstream`). On
  Windows set `core.autocrlf=false` in the clone before the first checkout, or bash fails on the scripts.
- JDK 25 on PATH and `PZ_DIR` = the folder that holds `projectzomboid.jar` of game build 42.23.0; `ZOMBOID` = any scratch
  folder (the scripts must not write into the real one). On the Windows PC (clone `D:\PZ_Optimization`, set up
  2026-12-21) `local/wsl-env.sh` (kept out of git by `.git/info/exclude`) sets all three: the Linux JDK in the modding hub
  (`D:\Zomboid\tools\linux`) and the hub's `42.23` folder. Some tests read game files beside the jar (`stdlib.lua`,
  `media/shaders/`): the hub's `42.23` has copies from the game folder (without pzopt's own `pzopt_*` shaders). In WSL: `cd /mnt/d/PZ_Optimization && source local/wsl-env.sh`.
- Windows: the scripts are Linux ones. In Git Bash `scripts/build.sh` stops at the first `javac` ("Argument list too long"),
  so build in WSL with a Linux JDK 25; call `wsl` from PowerShell, Git Bash rewrites `/mnt/c/...` arguments.
  Not tried on macOS yet.
- No commit here carries a `Co-Authored-By` line and no pull request text a "Generated with" line.

Times in WSL on a Windows drive: `scripts/build.sh` 8 to 13 minutes, `scripts/test.sh` about 33 minutes.

One test without the whole suite (after a build; from the repository root):

    javac --release 25 -nowarn -cp "build/classes:build/classes/pzopt/overrides:$PZ_DIR/projectzomboid.jar" -d build/tests \
      tests/pzopt/Check.java tests/pzopt/LoopWorld.java tests/pzopt/LoopRoundThirteenTest.java
    java -javaagent:build/classes/pzopt/agent/pzopt-agent.jar -XX:-OmitStackTraceInFastThrow \
      --add-exports=java.base/jdk.internal.misc=ALL-UNNAMED -Dpzopt.dev=true -Dpzopt.repo="$PWD" \
      -Dpzopt.userOptionsFile=build/tests/no-user-options.ini \
      -cp "build/tests:build/classes:$PZ_DIR/projectzomboid.jar:build/classes/pzopt/overrides" pzopt.LoopRoundThirteenTest

One override recompiled for a quick test run (the bytecode audit still needs `scripts/build.sh` before a push):

    javac --release 25 -nowarn -Xlint:-options -parameters -g \
      -cp "build/classes:build/classes/pzopt/overrides:$PZ_DIR/projectzomboid.jar" -d build/classes/pzopt/overrides <file>

A class of `src/pzopt` alone goes to `-d build/classes` the same way.

## For each pull request

- Branch from `upstream/master`. Every changed line of an override gets its `// pzopt:` marker, the edit goes into
  `docs/override-edits.md` in prose, a test goes into `tests/pzopt`.
- `scripts/build.sh` must end with 0 mismatches in the bytecode audit; then `scripts/test.sh`.
  `GcChoiceTest` fails on a machine with little RAM (it expects a 4096 MB heap, the heap is clamped to half the RAM): not ours.
- Check a new test by breaking the edit on purpose once: it has to fail.
- `git fetch upstream` first; a branch that upstream has moved past is rebased before the push.
- The build rewrites `src/lua/client/pzopt/pzopt_optimizations_dates.lua`: put it back before committing.
- A loop item needs an entry in `LoopAb` (id, name, and `EXACT` if it is exact); the counts in `LoopExactTest`, the `loops`
  comment in `Config` and the options screen's text follow. The newest round's test says which id is the last one
  (`LoopAb.count()`): move that check to the new round's test.

## After the maintainer merges one

- In Zomboid Fixes, mark the matching patch as fixed for that PZ Optimization build (its `fixed:` fingerprint), run
  `java/check-pzopt.sh` against the new release, then ship a Zomboid Fixes release.
- Remove the entry from this file.
- This fork's `master`: bring it up to upstream's (GitHub's "Sync fork", or a merge of `upstream/master`); this file stays.

## Found on the way, not reported yet

Three things about PZ Optimization's agent that matter for other Java agents, not for its own players:

- `Agent.defineModOnly` loads game classes in premain, so an agent that registers later never sees them in its transformer.
- The transformer returns the override file whatever bytes it is given, so an agent registered before it loses its patches
  of replaced classes without an error. PZ Optimization's agent has to come first.
- `ModCompat` does not find an agent whose class and method names sit outside its transformer classes, so
  `mod-compat.txt` can say that no Java mod patches a replaced class when one does.
