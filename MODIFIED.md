# This is a modified copy, not the official project

Unofficial copy of **Inventory Profiles Next** with one local change.

* Upstream: <https://codeberg.org/Inventory-Profiles-Next-Mod/IPN> — branch `all-in-one`, version 2.3.8, commit `bb3acc6`, licence AGPL-3.0
* Project page: <https://modrinth.com/mod/inventory-profiles-next>
* The history in this repository was **squashed on purpose**: `main` holds a single commit with
  the whole upstream source tree plus the change below. There is no upstream history here; use
  the Codeberg repository if you want it.
* Every line of code is the work of the Inventory Profiles Next authors, not mine. `LICENSE` is
  untouched. The only files that are not upstream are this one, `locked-slots-respawn.patch` and
  `platforms/shared-1.20.5+/src/main/java/org/anti_ad/mc/ipnext/event/LockedSlotKeeper.kt`.

## The change

`Restart the locked slots init delay after respawn`

With locked slots and the default "keep locked slots empty" setting, dying moved every stack
sitting in a locked hotbar slot into the main inventory, and threw the ones that did not fit on
the ground.

`LockedSlotKeeper` caches which locked slots are empty and reads "a cached empty locked slot that
now holds an item" as an item that was picked up, so `checkNewItems()` moves it out of the way —
and `ContainerClicker.qClick()` throws it on the ground when no free unlocked slot is left. The
server sends the whole player inventory again on respawn, while `init()` also runs when the death
screen closes, i.e. at a moment where the client inventory is still empty: the locked slots are
cached as empty and the inventory that arrives a moment later looks like a set of pick-ups into
locked slots.

`lock_slots.empty.locked_slots_delay_keeper_reinit_ticks` guards exactly this desync, but
`worldJoined` / `ticksAfterJoin` is only armed from `onJoinWorld()`, so a respawn is never covered.

The change makes `LockedSlotKeeper` watch the player entity: the client swaps it on respawn and on
a dimension change just like it does on world join, so the same initialisation delay is restarted
there and the cached slot lists are cleared instead of being applied to the incoming inventory.

The exact diff is attached as `locked-slots-respawn.patch`.

## Status

**Not compiled, not tested in game.** The build could not be set up locally (the repository asks
for dynamic plugin versions such as `version "1+"`, which Gradle 9.7.1 does not resolve, and the
dependency host `maven.ipn-mod.org` times out from here). This is a proposed patch, not a build
that has been verified to work — test it on a server with a throwaway inventory first.
