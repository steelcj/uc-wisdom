---
title: Do One Thing Well
description: Doug McIlroy's four maxims from the 1978 foreword to the Bell System Technical Journal's Unix issue, the most cited formulation of the Unix philosophy, with the later three-line summary and how the maxims relate to the other uc-wisdom documents.
version: 0.1.0
status: provisional
date: 2026-11-30
language: en-CA
---

# Do One Thing Well

## Abstract

In 1978, Doug McIlroy and his co-authors set out the style behind Unix in four maxims: do one thing well, expect your output to be someone else's input, try things early and rebuild what is clumsy, and build tools rather than lean on labour. It remains the most cited formulation of the Unix philosophy, and the source of much that came after it.

## Contents

- [Origin](#origin)
- [The four maxims](#the-four-maxims)
- [The short form](#the-short-form)
- [Related documents](#related-documents)
- [References](#references)
- [Changelog](#changelog)

## Origin

The maxims come from the foreword to the July–August 1978 issue of *The Bell System Technical Journal*, a special issue on the UNIX time-sharing system, written by M. D. McIlroy, E. N. Pinson and B. A. Tague of Bell Labs <a id="cite-mcilroy-1978"></a>([McIlroy et al., 1978](#ref-mcilroy-1978)). McIlroy, who invented the Unix pipe, was then head of the Computing Sciences Research Center at Bell Labs. The foreword set out to convey the style of program design that Unix software showed and encouraged, and the maxims are its summary of that style.

## The four maxims

1. Make each program do one thing well. To do a new job, build afresh rather than complicate old programs by adding new features.
2. Expect the output of every program to become the input to another, as yet unknown, program. Don't clutter output with extraneous information. Avoid stringently columnar or binary input formats. Don't insist on interactive input.
3. Design and build software, even operating systems, to be tried early, ideally within weeks. Don't hesitate to throw away the clumsy parts and rebuild them.
4. Use tools in preference to unskilled help to lighten a programming task, even if you have to detour to build the tools.

## The short form

The version most often quoted today is shorter. McIlroy later summarized the philosophy in three lines, as quoted by Peter Salus in *A Quarter Century of UNIX* <a id="cite-salus-1994"></a>([Salus, 1994](#ref-salus-1994)): write programs that do one thing and do it well, write programs to work together, and write programs to handle text streams, because text is a universal interface. Eric Raymond opens his own rules of the Unix philosophy with it <a id="cite-raymond-2003"></a>([Raymond, 2003](#ref-raymond-2003)).

## Related documents

- [The Unix Way](the-unix-way.md): Raymond's later rules, which expand the first two maxims into modularity, composition and separation.
- [Make It Work, Make It Right, Make It Fast](make-it-work-make-it-right-make-it-fast.md): the third maxim, try early and rebuild the clumsy parts, is the first two passes of Beck's three.

## References

<a id="ref-mcilroy-1978"></a>McIlroy, M. D., Pinson, E. N., & Tague, B. A. (1978). UNIX time-sharing system: Foreword. *The Bell System Technical Journal*, *57*(6), 1899–1904. https://archive.org/details/bstj57-6-1899
[Return to citation](#cite-mcilroy-1978)

<a id="ref-raymond-2003"></a>Raymond, E. S. (2003). *The art of Unix programming*. Addison-Wesley. http://www.catb.org/esr/writings/taoup/html/
[Return to citation](#cite-raymond-2003)

<a id="ref-salus-1994"></a>Salus, P. H. (1994). *A quarter century of UNIX*. Addison-Wesley.
[Return to citation](#cite-salus-1994)

## Changelog

| Version | Date | Change |
| :-- | :-- | :-- |
| 0.1.0 | 2026-11-30 | First version, from the notes on McIlroy's maxims. The source is given as the foreword to the Bell System Technical Journal's 1978 Unix issue, not a book, and the second maxim's third sentence as the foreword has it: stringently columnar or binary input formats |
