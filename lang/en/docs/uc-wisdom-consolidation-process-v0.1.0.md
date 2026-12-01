---
dcterms:title: "UC Wisdom: Consolidation process"
dcterms:identifier: uc-wisdom-consolidation-process
dcterms:version: "0.1.0"
dcterms:created: 2026-11-27
dcterms:modified: 2026-11-27
dcterms:language: en-CA
sat:language_bcp47: en-CA
uc:status: draft
dcterms:rights: "Licence pending approval"
---

# UC Wisdom: Consolidation process

Merge knowledge without creating unnecessary work. This proposed process applies the [knowledge model](uc-wisdom-knowledge-model-v0.1.0.md) <a id="cite-model"></a>([Universal Cake, 2026](#ref-model)).

<a id="navigation"></a>
## Navigation

Read and merge the source material, verify the result, then publish.

~~~mermaid
flowchart TD
    accTitle: Document navigation
    accDescr: Read and merge the source material, verify the result, then publish.
    N0["Process"]
    N1["Completion check"]
    N0 --> N1
    N2["References"]
    N1 --> N2
    classDef blue fill:#dbeafe,stroke:#1d4ed8,color:#172554
    classDef green fill:#dcfce7,stroke:#166534,color:#14532d
    classDef gold fill:#fef3c7,stroke:#92400e,color:#451a03
    class N0 blue
    click N0 href "#process" "Process"
    class N1 green
    click N1 href "#check" "Completion check"
    class N2 gold
    click N2 href "#references" "References"
~~~

Text alternative and direct navigation:

- [Process](#process)
- [Completion check](#check)
- [References](#references)

<a id="process"></a>
## Process

~~~mermaid
flowchart LR
    accTitle: Simple consolidation process
    accDescr: Read all sources, merge unique knowledge, verify completeness and publish. Return to merge if verification fails.
    A[Read] --> B[Merge] --> C[Verify] --> D[Publish]
    C -.-> B
    classDef blue fill:#dbeafe,stroke:#1d4ed8,color:#172554
    classDef gold fill:#fef3c7,stroke:#92400e,color:#451a03
    classDef green fill:#dcfce7,stroke:#166534,color:#14532d
    class A,B blue
    class C gold
    class D green
~~~

1. **Read:** Open the existing and incoming documents. Identify their scope and sources.
2. **Merge:** Keep unique useful knowledge, remove repetition, retain context and attribution. Flag conflicts rather than inventing a resolution. Keep fast-changing catalogues separate if useful.
3. **Verify:** Compare the result against the originals. Check meaningful content, citations, links and uncertainty. Distinguish source claims from new recommendations.
4. **Publish:** Update the version and changelog; commit with Git after review. Do not delete originals until their meaningful content is accounted for.

If a source is missing, stop short of claiming a complete merge. If external verification is needed but not performed, say so.

[Return to navigation](#navigation)

<a id="check"></a>
## Completion check

A merge is ready for review when it is readable, no meaningful source content is knowingly lost, unresolved issues are visible, citations have return links, and the version is recorded.

Reusable instruction for humans and AI: Read the sources, merge into the appropriate subject document, preserve meaning and attribution, verify the result and publish a versioned draft. Keep it simple.

[Return to navigation](#navigation)

<a id="references"></a>
## References

<a id="ref-model"></a>
Universal Cake. (2026). *UC Wisdom: Knowledge model* (Version 0.1.0) [Internal draft]. [Source document](uc-wisdom-knowledge-model-v0.1.0.md).

[Return to citation](#cite-model)

[Return to navigation](#navigation)

<a id="licence"></a>
## Licence

Pending approval. Existing source rights are not changed.

[Return to navigation](#navigation)

<a id="changelog"></a>
## Changelog

**0.1.0 (2026-11-27):** Initial four-step process.

[Return to navigation](#navigation)

