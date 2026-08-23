# Bisection

> **Design stage.** Nothing here is implemented.

## The problem with a crash

Booting 300 mods and being told "it crashed" is useless — it names no culprit. Booting every subset to find one is impossible: 2³⁰⁰ combinations, three minutes each.

The way through is **delta debugging** against a known-good baseline. It stays cheap for one reason: you rarely change 300 mods at once. You change six.

## The method

The last validated modset is the baseline **B**. What you actually changed is the delta **D**.

Since B is proven good, the fault lies in D, or in an interaction between D and B. So bisect D — which is small — instead of the whole set.

```
boot 1   B + {1,2,3,4,5,6}    FAIL     the change is bad
boot 2   B + {1,2,3}          PASS     first half is fine
boot 3   B + {4,5,6}          FAIL     culprit is in here
boot 4   B + {4}              PASS
boot 5   B + {5}              FAIL     ← mod 5
```

Five boots, about fifteen minutes. Then: quarantine mod 5, record the conflict edge, repropose the set without it.

## Cost model

| Situation | Boots | Wall clock |
|---|---|---|
| Delta of 6, one culprit | ~5 | ~15 min |
| Delta of 20, one culprit | ~7 | ~21 min |
| Two independent culprits in the delta | ~2× single | ~30–40 min |
| New mod conflicts with an existing baseline mod | ~5 + 9 | ~45 min |
| Cold build, 300 mods, nothing known | 1 if clean | ~3 min |

## Deferring the expensive search

The fourth row deserves attention. When a newly added mod fights something already in the baseline, isolating the newcomer takes the usual handful of boots — but finding *which* baseline mod it fights takes another nine, bisecting B itself.

Usually you do not care. Knowing the new mod cannot come in is enough to unblock the release.

So the design **defers** that search: quarantine the newcomer immediately and report it, and only hunt down the counterpart when explicitly asked. When you do ask, the resulting edge is worth recording permanently — it is knowledge that never has to be paid for again.

## Interaction with the conflict graph

Before proposing any set, known-bad pairs are excluded by lookup. This means bisection is only ever run on genuinely novel combinations, and the search space shrinks as the graph grows.

The relationship is worth stating plainly: **bisection is expensive and produces knowledge; the graph is free and consumes it.** Every hour spent bisecting buys permanent reductions in future bisection.

## Non-determinism

Mod load order in NeoForge is not guaranteed identical between runs, so a marginal conflict can pass once and fail the next time.

This matters especially during bisection, where a single false PASS sends the search down the wrong branch and produces a confidently wrong answer. Two protections:

- Any digest whose verdict flips between runs is marked `flaky` and never treated as validated.
- A bisection that terminates without reproducing the original failure is discarded, not reported — if removing the "culprit" does not actually fix the set, the search was wrong.
