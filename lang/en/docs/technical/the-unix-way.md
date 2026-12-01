---
title: The Unix Way
description: Small, sharp tools with clean interfaces, composed rather than designed as a whole. Eric Raymond's rules of the Unix philosophy, the intuition underneath them, and why uc-controller's layered convergence follows them.
version: 0.1.0
status: provisional
date: 2026-11-30
language: en-CA
---

# The Unix Way

## Abstract

Write small parts that each do one job, give them the same clean interface, and let the combinations emerge. Eric Raymond named the rules of this tradition in *The Art of Unix Programming*. Applied to infrastructure, they favour a chain of stages that each do one thing, joined by groups, over a single role that configures everything.

## Contents

- [Origin](#origin)
- [The rules](#the-rules)
- [The core intuition](#the-core-intuition)
- [Applied to uc-controller's layers](#applied-to-uc-controllers-layers)
- [The opposite](#the-opposite)
- [References](#references)
- [Changelog](#changelog)

## Origin

The Unix philosophy grew at Bell Labs from the 1970s, in what Ken Thompson, Dennis Ritchie, Doug McIlroy and their colleagues built more than in what they wrote down. McIlroy gave its best-known short form in 1978: make each program do one thing well, and expect the output of every program to become the input to another <a id="cite-mcilroy-1978"></a>([McIlroy et al., 1978](#ref-mcilroy-1978)).

Eric Raymond gathered the tradition into named rules in *The Art of Unix Programming*, written over the late 1990s and early 2000s and published in 2003 <a id="cite-raymond-2003"></a>([Raymond, 2003](#ref-raymond-2003)). The book has seventeen rules.

## The rules

### From The Art of Unix Programming

Eleven of Raymond's seventeen rules, in short:

- Rule of Modularity: write simple parts connected by clean interfaces.
- Rule of Clarity: clarity is better than cleverness.
- Rule of Composition: design programs to be connected to other programs.
- Rule of Separation: separate policy from mechanism, and interfaces from engines.
- Rule of Simplicity: design for simplicity, and add complexity only where you must.
- Rule of Parsimony: write a big program only when it is clear by demonstration that nothing else will do.
- Rule of Transparency: make the workings visible, so the program can be inspected and debugged.
- Rule of Robustness: robustness is the child of transparency and simplicity.
- Rule of Representation: fold knowledge into data, so program logic can be stupid and robust.
- Rule of Optimization: prototype before polishing, and get it working before optimizing it.
- Rule of Diversity: distrust all claims for one true way.

The other six are the Rules of Least Surprise, Silence, Repair, Economy, Generation and Extensibility.

### From the web

- Rule of Least Power: use the least powerful language adequate to the problem.

This rule is not Raymond's. Tim Berners-Lee and Noah Mendelsohn wrote it for the W3C's Technical Architecture Group in 2006 <a id="cite-berners-lee-2006"></a>([Berners-Lee & Mendelsohn, 2006](#ref-berners-lee-2006)), about the choice of language for information on the web. It belongs beside the others: data over code, and a declarative file over a script, wherever the weaker form will do.

## The core intuition

Small, sharp tools that communicate through plain text on standard input and output, composable by anyone at the shell, each doing one job well enough that combinations emerge which the designer never anticipated.

The pipeline `grep | sort | uniq -c | sort -rn | head` was not designed as a unit. It works because each piece obeys the same interface contract.

## Applied to uc-controller's layers

uc-controller's layered convergence is the Unix Way applied to infrastructure:

- Each layer does one thing.
- The output of one stage is the input to the next.
- Groups are the pipe between them.
- A node that does not need a stage is simply not connected to it.
- No stage knows about any other.

The composition emerges from the ordering, not from a master plan.

## The opposite

A single monolithic configure-everything role, one that knows about servers, desktops, containers, firewalls and applications at once, breaks nearly every rule above. It is not modular, it cannot be composed, it mixes policy with mechanism, and its size is never justified by demonstration that nothing smaller would do.

## References

<a id="ref-berners-lee-2006"></a>Berners-Lee, T., & Mendelsohn, N. (Eds.). (2006). *The rule of least power* [TAG finding]. World Wide Web Consortium. https://www.w3.org/2001/tag/doc/leastPower.html
[Return to citation](#cite-berners-lee-2006)

<a id="ref-mcilroy-1978"></a>McIlroy, M. D., Pinson, E. N., & Tague, B. A. (1978). UNIX time-sharing system: Foreword. *The Bell System Technical Journal*, *57*(6), 1899–1904.
[Return to citation](#cite-mcilroy-1978)

<a id="ref-raymond-2003"></a>Raymond, E. S. (2003). *The art of Unix programming*. Addison-Wesley. http://www.catb.org/esr/writings/taoup/html/
[Return to citation](#cite-raymond-2003)

## Changelog

| Version | Date | Change |
| :-- | :-- | :-- |
| 0.1.0 | 2026-11-30 | First version, from the notes on Eric Raymond's rules and uc-controller's layers. The Rule of Least Power is credited to Berners-Lee and Mendelsohn's W3C finding rather than to Raymond, the Rule of Transparency is given as Raymond states it, about visibility, and the book's date is given as 2003 |
