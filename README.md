# mark-sweep — a GC teaching playground

Sample code for [Baby's First Garbage Collector][article], grown into a
twelve-stage tour. For a guided walk through the algorithms themselves —
what problem each stage inherits, how the invariant lands in code, and
which killer test disproves which shortcut — read
[docs/algorithms.md](docs/algorithms.md). Each `gcN.c` is one
self-contained, runnable collector; read them in order and diff each
against its predecessor — the diff *is* the lesson.

[article]: http://journal.stuffwithstuff.com/2013/12/08/babys-first-garbage-collector/

| Stage | Concept introduced | Where it shows up in production |
|---|---|---|
| `main.c` / `gc0_baseline.c` | mark-sweep, root set, adaptive threshold | the classic baseline |
| `gc1_iterative.c` | explicit worklist instead of recursion | every production collector |
| `gc2_incremental.c` | tricolor abstraction, incremental marking, Yuasa write barrier, mutator interleaving | Go's GC, JVM concurrent markers |
| `gc3_copying.c` | Cheney semispace copy, bump-pointer allocation, forwarding pointers, root rewriting | JVM young gen, every moving GC |
| `gc4_generational.c` | weak generational hypothesis, promotion, remembered set, minor/major split | JVM G1, .NET's generational GC |
| `gc4_survivor.c` | age thresholds, eden/survivor space swap, promote on AGE_MAX — gc4's promotion bug fixed | HotSpot young gen (survivor spaces + tenuring) |
| `gc5_compact.c` | Lisp2 mark-compact: three passes, sliding compaction, dedicated forward word, 100% heap usable | JVM full-GC compaction, .NET's compacting GC |
| `gc6_hybrid.c` | Go-style hybrid write barrier (insertion + deletion halves), unbarriered root writes, simulated concurrent marking | Go 1.8+ runtime write barrier |
| `gc7_regions.c` | regionized heap, slot-level per-region remembered sets, per-region evacuation, garbage-first mixed pauses under a CSET budget | JVM G1 |
| `gc8_zgc.c` | colored pointers (view bit), load barrier with in-place healing, lazy relocation, old space as forwarding table | ZGC (load barriers, concurrent relocation) |
| `gc9_refcount.c` | reference counting: strong-reference stack, cascading immediate death, the three-step store idiom, cycles leak (pinned) | Swift/ObjC ARC, Python's everyday layer |
| `gc10_cycles.c` | cycle collector: candidate buffering, trial deletion, scan-black rescue, white collection — the hybrid that fixes RC's cycles | Python's gc (Bacon's trial deletion) |

Build and test everything (nine expected-fail binaries prove the
barriers actually matter — compile them out and the killer tests
catch the loss):

    make test

Every stage also has a self-contained interactive animation in
`docs/` — open the file in a browser (no build, no server). Each page
replays that stage's tests frame by frame, exposes the expected-fail
builds as switches, and cites its C binary in every outcome banner:

| Animation | Stage(s) | What it replays |
|---|---|---|
| [`marksweep-animation.html`](docs/marksweep-animation.html) | gc0 / gc1 | recursive vs. worklist marking, the deep chain, the adaptive threshold |
| [`tricolor-animation.html`](docs/tricolor-animation.html) | gc2 / gc6 | the killer tests under all four barrier settings |
| [`copying-animation.html`](docs/copying-animation.html) | gc3 | Cheney scan, forwarding husks, stale C pointers, heap overflow |
| [`generational-animation.html`](docs/generational-animation.html) | gc4 / gc4s | promotion, remembered set, age thresholds, `REMSET_OFF` |
| [`compact-animation.html`](docs/compact-animation.html) | gc5 | the three Lisp2 passes, the order-preserving slide |
| [`regions-animation.html`](docs/regions-animation.html) | gc7 | the region grid, slot-level rssets, Garbage-First, the CSET budget |
| [`zgc-animation.html`](docs/zgc-animation.html) | gc8 | colored pointers, the load barrier's fast/slow path, lazy healing |
| [`refcount-animation.html`](docs/refcount-animation.html) | gc9 / gc10 | the three-step store idiom, the cycle leak, trial deletion, scan-black |

Appending `?selftest` to any of them (e.g.
`docs/zgc-animation.html?selftest`) replaces the player with a
self-check that replays the page's model against the transcribed
output of the C binaries.

Suggested reading order: each file's header comment, then its diff
against the stage it was built from, then the tests at the bottom.
gc3 and gc4 are built from **gc0**, not their numeric predecessor —
copying collection and generational promotion discard mark/sweep
wholesale, so diffing them against gc2 would be noise:

    diff gc0_baseline.c   gc1_iterative.c    # iterative marking
    diff gc1_iterative.c  gc2_incremental.c  # tricolor + write barrier
    diff gc0_baseline.c   gc3_copying.c      # semispace copy (no mark bits)
    diff gc0_baseline.c   gc4_generational.c # gc3's nursery + gc0's old gen
    diff gc4_generational.c gc4_survivor.c  # aging: survivor spaces + AGE_MAX
    diff gc3_copying.c   gc5_compact.c      # mark-compact (single space, in place)
    diff gc2_incremental.c gc6_hybrid.c     # hybrid barrier + pushRoot
    diff gc3_copying.c   gc7_regions.c     # regions + rssets + mixed selection
    diff gc3_copying.c   gc8_zgc.c       # colored pointers + load barrier
    diff gc0_baseline.c  gc9_refcount.c   # the paradigm swap: counting vs tracing
    diff gc9_refcount.c gc10_cycles.c    # the hybrid: cycle collection on RC

The killer tests (`test7` in gc2, `test5` in gc4, `test8` and
`test9` in gc6, `test8` in gc7, `test5` in gc8, `test8` in gc10)
are the ones whose
failure the barriers exist to prevent — each barrier half has its
own killer test and its own expected-fail build that removes it.
