---
title: Make It Work, Make It Right, Make It Fast
description: Three passes, never one. Get a result, then refactor toward the right abstraction, then optimize where measurement says it matters, with why the order matters, how it applies to uc-controller's layers, and the trap in the second pass.
version: 0.1.0
status: provisional
date: 2026-11-30
language: en-CA
---

# Make It Work, Make It Right, Make It Fast

## Abstract

Build in three passes, never one. First make it work, then make it right, then make it fast. Each pass needs what the one before it reveals: the right abstraction shows itself only in a working concrete case, and the right optimization only in a measurement. The second pass has no natural end, so each change in it is held to one test: does it make the next change easier?

## Contents

- [Origin](#origin)
- [The three passes](#the-three-passes)
- [Why the order matters](#why-the-order-matters)
- [Applied to uc-controller's layers](#applied-to-uc-controllers-layers)
- [The trap](#the-trap)
- [References](#references)
- [Changelog](#changelog)

## Origin

The maxim is most often credited to Kent Beck, the creator of Extreme Programming, who carried it through the agile movement of the late 1990s. He still states it in his own words, as "make it run, make it right, make it fast" <a id="cite-beck-2016"></a>([Beck, 2016](#ref-beck-2016)).

The wording is older than Extreme Programming. In 1983, writing about C and systems programming, Stephen C. Johnson and Brian W. Kernighan put the strategy as first making it work, then making it right, and finally making it fast <a id="cite-johnson-kernighan-1983"></a>([Johnson & Kernighan, 1983](#ref-johnson-kernighan-1983)). Beck is the name most people attach to it, and Bell Labs is where it is first found in print.

## The three passes

### Make it work

Get a result. Ugly, hardcoded, the wrong abstraction, whatever it takes. The pass proves that the thing is possible.

### Make it right

Refactor toward the correct abstraction. Name things properly, remove duplication, and find the seam where the design actually wants to be cut.

### Make it fast

Optimize, only now, and only where profiling says it matters.

## Why the order matters

Most people reverse the order or collapse it. They try to get it right and fast on the first pass, and so never get it working at all. The perfect design stays hypothetical, and the optimization is premature, because they do not yet know where the bottleneck is. Donald Knuth's warning about premature optimization makes the same point about the last pass <a id="cite-knuth-1974"></a>([Knuth, 1974](#ref-knuth-1974)).

The first pass reveals what the problem actually looks like. You cannot abstract correctly before you have seen the concrete case, and you cannot optimize correctly before you have measured.

## Applied to uc-controller's layers

The specialize stage of uc-controller, `converge/playbooks/30_specialize.yml`, shows the three passes.

| Pass | What it looks like |
| :-- | :-- |
| Work | One `30_specialize.yml` with a `specialize_role` variable. It works, and it ships |
| Right | `specialize_role` turns out to be four different things wearing one name. Split it into layers, introduce the map, and make groups the interface |
| Fast | Every layer gathers facts on every normalized node, even when it does nothing. Set `gather_facts: false` with a quick reachability check, or gather facts once, in normalize |

At the time of writing, the work sits between the first and second passes. The single-role version worked. The map and the straight-line chart are the second pass. The third pass is probably not needed yet: at a scale of one operator to a small team, gathering facts on a handful of nodes costs seconds, not minutes.

## The trap

The second pass has no natural stopping point. There is always a more elegant abstraction to find. Keep it simple is the brake. At each step, ask whether the change makes the next change easier, or only makes the current code prettier. Make the first kind of change, and stop before the second.

## References

<a id="ref-beck-2016"></a>Beck, K. (2016, June 8). *Mastering programming* [Social media post]. Facebook. Copy retrieved November 30, 2026, from https://gist.github.com/furey/52722325dfe3473ab0f8b653c157d374
[Return to citation](#cite-beck-2016)

<a id="ref-johnson-kernighan-1983"></a>Johnson, S. C., & Kernighan, B. W. (1983, August). The C language and models for systems programming. *BYTE*, *8*(8), 48–60.
[Return to citation](#cite-johnson-kernighan-1983)

<a id="ref-knuth-1974"></a>Knuth, D. E. (1974). Structured programming with go to statements. *ACM Computing Surveys*, *6*(4), 261–301. https://doi.org/10.1145/356635.356640
[Return to citation](#cite-knuth-1974)

## Changelog

| Version | Date | Change |
| :-- | :-- | :-- |
| 0.1.0 | 2026-11-30 | First version, from the notes on Kent Beck's three passes and uc-controller's layers. The origin gives Johnson and Kernighan's 1983 wording as the earliest found in print, and Beck's own 2016 wording |
