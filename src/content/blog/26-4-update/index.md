---
title: Canvas 26.4
description: The 26.4 update recap from the CanvasMC team!
date: 2026-12-25
image: ./cover.png
author: Dueris
tags: [Announcement, Update, Minecraft]
---

:::severe

As usual, backups are **absolutely mandatory!**

:::

MERRY CHRISTMAS! It's update day again! Canvas is now on **Minecraft 26.4.1**. Thank you to
everyone who worked on this update, reported bugs, etc.

## Overview

The update itself went pretty smoothly. We started on 26.4-rc-1 on December 6th, went
through the release candidates, and landed on 26.4.1 on December 17th. Since we upstream
from Paper directly, we didn't have to wait for Folia to update first as usual.

The big stuff this time around:

- **Amethyst**, our brand-new profiler, replaces the Spark-based profiler we had before wholesale.
- **Random teleportation was rewritten** to be properly safe for region threading.
- **Packet processing was rewritten** to match Vanilla's packet ordering.
- A whole pile of performance work and bug fixes.

### Amethyst profiler

Amethyst is our new profiler, built for region threading from the ground up. Instead of
profiling the whole server and trying to untangle which region did what, you tell it what
you care about SPECIFICALLY.

```
/profiler start all              # everything
/profiler start global-tick      # just the global tick
/profiler start here [radius]    # the area around you (radius is in blocks, default 32)
/profiler start area <world> <from> [<to>]
/profiler stop | cancel | status
```

Area profiles are basically what we had before with our Spark workarounds. Reports are always
saved to the `profiles/` folder in the server dir, and if the server crashes or shuts down during
an active profiling session, then the next startup will recover it from whatever it saved.

You can turn off parts of the profile with options like `--no-sampler`, `--no-alloc` and
`--no-lock`, or set a time limit with `--timeout 30m`(this arg must be LAST).

![profiler.png](profiler.png)

### Packet processing rewrite

Folia has always processed packets 1 player at a time,
processing the first packet in each players queue. Vanilla
processes every packet in order of arrival, so if a player
sent like 5 packets in a row and then another player sent 1
packet, it would be processed in that order. However, on Folia,
it would process 1 player at a time, so 1 of player A, then 1 of player B,
then back to player A, when player A sent 5 packets in a row already. That is not correct! Canvas fixes that in this update, restoring back to Vanilla ordering

## Performance

- Batch connection packet writes
- Further optimize flush calls and consolidation in region threading
- Optimize the nearest POI search, and reuse the acquire POI trigger
- Use a cheaper nearest-player check for spawning
- Only process ticket updates when chunk tasks run
- Reduce redundant world data lookups
- Reduce unnecessary `getCurrentTick` calls in region threading
- Only copy tracked entity viewers when removing them
- Optimize Minecraft2Bukkit entity type conversion caching
- Optimize collision thread checks
- Dont block on village distance updates when there are none
- Remove a duplicate `isPushable` call in the pushable selector

## Bugs Fixed

Fixes made during the 26.4 update:
- Fix a component leak with sword blocking config
- Fix experience orb merging bug
- Keep the priority of scheduled ticks when regions merge
- Use the root locale for TPS numbers

There are a lot of other 26.3 fixes that have been made since the 26.3 post, like usual

## Changes for server owners
- **The Spark region profiler is gone.** Use `/profiler` (Amethyst) instead. It needs the
  `canvas.command.profiler` permission.
- New option `profiler.max-area-chunks` in `config/canvas-server.yml`(default `256`): the
  most chunks an area profile can force-load.
- The `persist` argument was removed from `/canvas setmaxplayers`. This is always `true` now to conform to Vanilla changes
- The tick rate is now bound to Vanilla min/max bounds

## Changes for plugin developers
- **`EntityTeleportAsyncEvent#setTo` and `EntityPortalAsyncEvent#setTo` were removed.**
  Changing the destination of an in-progress teleport had too many risks. If you need to send the entity somewhere else, cancel the
  event and teleport it yourself on the entity scheduler.
- New `LivingEntity#randomTeleportAsync(...)` and a new cancellable
  `EntityRandomTeleportAsyncEvent`, which lets you see the origin and cause, and swap the
  `PositionGenerator`.
  - Random teleports now also fire `EntityTeleportAsyncEvent` to match upstream
  - The old `randomTeleport` overloads now throw `UnsupportedOperationException`. Switch
    to `randomTeleportAsync` if using internals for this

---

Thank you very much to everyone who helped with this update, happy holidays :)

:::info

Download 26.4 at our [downloads page](https://canvasmc.io/downloads/canvas)

:::

*- The CanvasMC Team*
