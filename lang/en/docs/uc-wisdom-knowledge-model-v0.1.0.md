---
dcterms:title: "UC Wisdom: Knowledge model"
dcterms:identifier: uc-wisdom-knowledge-model
dcterms:version: "0.1.0"
dcterms:created: 2026-11-27
dcterms:modified: 2026-11-27
dcterms:language: en-CA
sat:language_bcp47: en-CA
uc:status: draft
dcterms:rights: "Licence pending approval"
---

# UC Wisdom: Knowledge model

Keep useful knowledge in coherent Markdown documents. A heading and its associated content are a sufficient unit of wisdom. This is a deliberately lightweight proposal derived from the [foundational framework](uc-wisdom-foundation-v0.1.0.md) <a id="cite-foundation"></a>([Universal Cake, 2026](#ref-foundation)).

<a id="navigation"></a>
## Navigation

Choose a simple format, see an example, and consult the source.

~~~mermaid
flowchart TD
    accTitle: Document navigation
    accDescr: Choose a simple format, see an example, and consult the source.
    N0["Format"]
    N1["Example"]
    N0 --> N1
    N2["References"]
    N1 --> N2
    classDef blue fill:#dbeafe,stroke:#1d4ed8,color:#172554
    classDef green fill:#dcfce7,stroke:#166534,color:#14532d
    classDef gold fill:#fef3c7,stroke:#92400e,color:#451a03
    class N0 blue
    click N0 href "#format" "Format"
    class N1 green
    click N1 href "#example" "Example"
    class N2 gold
    click N2 href "#references" "References"
~~~

Text alternative and direct navigation:

- [Format](#format)
- [Example](#example)
- [References](#references)

<a id="format"></a>
## Format

Use one document per coherent subject, under `lang/<language-tag>/content/`. Use `lang/<language-tag>/docs/` for documentation about UC Wisdom. Add folders only when useful.

Use UTF-8 Markdown, minimal YAML metadata (title, identifier, version, language and modification date), meaningful headings and links. Include concepts, facts, principles and procedures only where useful. For procedures, state when, steps and done when if these clarify the work.

Preserve context, sources, uncertainty and limitations. Use a stable anchor when another document needs to link to a section. No per-unit schema, mandatory taxonomy, database or fixed chunk size is required. Git preserves history; versioned filenames identify releases. Keep volatile catalogues separate when they change independently.

[Return to navigation](#navigation)

<a id="example"></a>
## Example

~~~markdown
---
dcterms:title: Ansible Roles
dcterms:identifier: ansible-roles
dcterms:version: "0.1.0"
dcterms:language: en-CA
dcterms:modified: 2026-11-27
---

# Ansible Roles

## Consult before you create

Consult existing roles before writing a new one. Verify the candidate against the actual requirement and record the result, including negative findings.

## References

## Changelog
~~~

Use descriptive links, logical heading levels and text equivalents for diagrams. Add reciprocal citation links when citing sources. See [consolidation process](uc-wisdom-consolidation-process-v0.1.0.md).

[Return to navigation](#navigation)

<a id="references"></a>
## References

<a id="ref-foundation"></a>
Universal Cake. (2026). *UC Wisdom: Foundational framework* (Version 0.1.0) [Internal draft]. [Source document](uc-wisdom-foundation-v0.1.0.md).

[Return to citation](#cite-foundation)

[Return to navigation](#navigation)

<a id="licence"></a>
## Licence

Pending approval. Existing source rights are not changed.

[Return to navigation](#navigation)

<a id="changelog"></a>
## Changelog

**0.1.0 (2026-11-27):** Initial lightweight model; internal attribution uses the project name as organizational author.

[Return to navigation](#navigation)

