# Zomboid Fixes to PZ Optimization: what is left

This file lives only on this fork's `master`. Upstream (xD3I/PZ_Optimization) has no such file. Pull request branches start
from `upstream/master`, never from this fork's `master`, so the file never ends up in a pull request.

Background: issue [#160](https://github.com/xD3I/PZ_Optimization/issues/160). The optimizations of Zomboid Fixes' Java add-on
move into PZ Optimization one pull request at a time; multiplayer and game fixes stay in Zomboid Fixes.

## Sent

- **Loading screen freeze** (`pzopt.LuaZombie.frameStart`): pull request
  [#165](https://github.com/xD3I/PZ_Optimization/pull/165), branch `loading-freeze`. Waiting for review.
- **An added craft ingredient is tested twice** (`CraftRecipeData.InputScriptData`): pull request
  [#166](https://github.com/xD3I/PZ_Optimization/pull/166), branch `craft-add-input`, a draft since 2026-12-21. Zomboid
  Fixes patch: `CraftAddInputOnce`.

## Open on what is sent

- #166, before it is marked ready for review: its description still says "RESULT PENDING" for the full test run. The result:
  `scripts/test.sh` passes except `GcChoiceTest` (it expects a 4096 MB heap; the WSL machine it ran on has 6 GB of RAM, and
  the heap is clamped to half). The first run also failed `LoopRoundTwelveTest`, which said K26 is the last id; fixed in the
  branch.
- #166 has no check run in the game (`devLoopCheck` while crafting a queued batch), only the unit test. Do one if the
  maintainer asks before the item stays in `exact`.
- #165 and #166 are not played in the game from these branches; the same two edits have run from Zomboid Fixes' agent.
- Issue #160: a line that links #165 and #166.

## Still to write

- **Recipe cache that only grows** (Zomboid Fixes patch `HandcraftRecipeCacheLeak`). `HandcraftLogic` shadows
  `BaseCraftingLogic`'s `cachedRecipeInfos`, clears its own empty list and fills the base one through
  `super.createCachedRecipeInfo`, so the base list gains about 670 entries per rebuild and is never cleared. Memory only.
  `HandcraftLogic` is not an override here yet: it has to become one (decompile, bytecode audit), then the edit.
- **Queued amount per item** (Zomboid Fixes patch `CraftQueuedAmount`). `CraftRecipeManager.itemGetQueuedAmount` walks the
  whole Lua action queue and every queued craft's manual inputs per call, and `setManualInputsFor` asks it per ingredient:
  100 to 600 ms frames when a batch of crafts starts. Zomboid Fixes indexes the queue once per state
  (`zfix.rt.QueuedAmount`: table, size, first and last action, current action and `craftStarted`) and keeps each item's answer
  for the length of one `setManualInputsFor`. To port into `src/pzopt` as a loop item with a check mode;
  `CraftRecipeManager` and `CraftRecipeData` are overrides already.

## Not planned as a pull request

- **Ownerless zombies checked every server update** (Zomboid Fixes patch `ZombieOwnerChecks`,
  `NetworkZombiePacker.updateAuth`): server side only, and PZ Optimization does not test multiplayer. Mention it in the
  issue if the maintainer wants it.
- `CraftInputItems`: PZ Optimization's own loop item B1097 already does it.

## For each pull request

- Branch from `upstream/master`. Every changed line of an override gets its `// pzopt:` marker, the edit goes into
  `docs/override-edits.md` in prose, a test goes into `tests/pzopt`.
- `scripts/build.sh` must end with 0 mismatches in the bytecode audit; then `scripts/test.sh`.
- The build rewrites `src/lua/client/pzopt/pzopt_optimizations_dates.lua`: put it back before committing.
- A loop item needs an entry in `LoopAb` (id, name, and `EXACT` if it is exact); the counts in `LoopExactTest`, the `loops`
  comment in `Config` and the options screen's text follow. The newest round's test says which id is the last one
  (`LoopAb.count()`): move that check to the new round's test.

## After the maintainer merges one

- In Zomboid Fixes, mark the matching patch as fixed for that PZ Optimization build (its `fixed:` fingerprint), run
  `java/check-pzopt.sh` against the new release, then ship a Zomboid Fixes release.
- Remove the entry from this file.

## Found on the way, not reported yet

Three things about PZ Optimization's agent that matter for other Java agents, not for its own players:

- `Agent.defineModOnly` loads game classes in premain, so an agent that registers later never sees them in its transformer.
- The transformer returns the override file whatever bytes it is given, so an agent registered before it loses its patches
  of replaced classes without an error. PZ Optimization's agent has to come first.
- `ModCompat` does not find an agent whose class and method names sit outside its transformer classes, so
  `mod-compat.txt` can say that no Java mod patches a replaced class when one does.
