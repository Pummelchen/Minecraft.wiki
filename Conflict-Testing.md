# Conflict Testing

> **Design stage.** Nothing here is implemented.

With one memory slot, a boot is the scarcest resource in the system — roughly three minutes, and it cannot run while anyone is playing. Everything below is arranged to make boots rare.

## Three tiers

| Tier | Catches | Cost |
|---|---|---|
| **Known conflicts** | Every pair previously proven incompatible on this Minecraft version | 0 s — graph lookup |
| **Metadata scan** | Missing required dependencies · duplicate mod IDs · Minecraft or NeoForge range mismatch · explicitly declared incompatible pairs · the same mod present twice at different versions | ~2 s, no JVM |
| **Boot + idle soak** | Mixin injection collisions · duplicate registry registration · load-order faults · datapack and tag errors · anything that only appears when classes actually load together | ~3 min per attempt, needs the slot |

## The metadata tier

Each jar carries `META-INF/neoforge.mods.toml`, which declares its mod ID, version, and its dependencies with a `type` of `required`, `optional`, `incompatible` or `discouraged`, plus a `versionRange`.

That `incompatible` type is a free win — a mod author telling you directly that their mod cannot coexist with another. Parsing it costs a zip entry read.

The scan also catches the deterministic failures that never need a JVM to confirm:

- a required dependency absent from the set
- two jars declaring the same mod ID
- a mod whose declared Minecraft or NeoForge range excludes this server
- the same mod present twice at different versions

Every one of these caught statically is three minutes of slot time saved.

What the metadata tier **cannot** see is the interesting case: two mods that declare nothing about each other and still collide at class-load time. That is what the boot tier is for.

## The boot tier: session lifecycle

1. **Materialize.** Build a scratch server from a template into `/var/minecraftai/test/<run-id>/` — hardlinked mods, superflat world, view-distance 4, offline mode, a port nobody else uses.
2. **Launch** under `systemd-run --scope` with `MemoryMax` set and a raised `oom_score_adj`, so a runaway test is killed by the kernel *before* anything else on the host.
3. **Wait for readiness.** Watch the log for `Done (…)! For help, type "help"`. No such line inside the timeout is a failure.
4. **Hold.** Keep the server idle for several minutes. Some conflicts only surface after the first few ticks.
5. **Stop cleanly** and capture the log.
6. **Judge**, then delete the directory.

## Failure conditions

A run fails on any of:

- a file appearing in `crash-reports/`
- a `FATAL` line in the log
- a mixin apply or injection error
- a duplicate registry registration error
- a loaded-mod count that does not match the modset
- readiness timeout
- non-zero exit before the hold period completes

The verdict and the log are retained; the scratch directory is not.

## Safety boundary

> The test runner may only ever write beneath `/var/minecraftai/test/`, validated by path before anything starts.

Three rules, all of which matter more on a 16 GB host than they would on a large one:

- **Never touch a live world directory.** Every run gets a fresh throwaway world.
- **Never bind a public port.** Test servers are loopback-only and offline-mode.
- **The memory cap is enforced by cgroup, not by convention.** An unbounded test JVM is precisely how the live server gets taken out by the OOM killer. `MemoryMax` plus a raised `oom_score_adj` makes the test the first thing the kernel reclaims.

## Scheduling

Tests prefer a quiet window (03:00–07:00) but will take the slot any time it is genuinely free. They are always preemptible: a player waking a server aborts the run and requeues it.

This means a large validation campaign is a background activity measured in hours, not a synchronous operation. The pipeline is built around that — proposals queue, and results arrive when they arrive.
