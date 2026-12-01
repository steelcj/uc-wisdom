---
dcterms:title: "UC Wisdom: Foundational framework"
dcterms:identifier: uc-wisdom-foundation
dcterms:version: "0.1.0"
dcterms:created: 2026-11-27
dcterms:modified: 2026-11-27
dcterms:language: en-CA
dcterms:description: "A proposed shared wisdom commons for humans and artificial intelligence."
dcterms:rights: "Licence pending approval"
sat:language_bcp47: en-CA
uc:status: draft
uc:audience: [human, artificial-intelligence]
uc:wisdom:
  primary: collective
  related: [epistemic, technical, practical, relational, ethical, ecological, systemic, reflective]
---

# UC Wisdom: Foundational framework

*Shared knowledge for understanding, judgment and responsible action.*

**Status:** Foundational draft, version 0.1.0. The framework is a proposal for Universal Cake, not an assertion that the repository contains definitive wisdom or that AI possesses human wisdom.

<a id="navigation"></a>
## Navigation and overview

The diagram provides a conceptual map. The linked contents immediately below provide an equivalent keyboard-accessible route, including when diagrams cannot render.

~~~mermaid
flowchart TD
    accTitle: UC Wisdom foundation navigation
    accDescr: Mission informs the wisdom taxonomy, which informs knowledge structure, governance, access and a small initial implementation.
    M[Mission] --> T[Wisdom taxonomy]
    T --> K[Knowledge architecture]
    K --> G[Governance and quality]
    G --> A[Human and AI access]
    A --> I[Initial implementation]
    I --> R[Review and learning]
    R --> M
    classDef purpose fill:#e0e7ff,stroke:#4338ca,color:#1e1b4b
    classDef knowledge fill:#dbeafe,stroke:#1d4ed8,color:#172554
    classDef stewardship fill:#fef3c7,stroke:#92400e,color:#451a03
    classDef action fill:#dcfce7,stroke:#166534,color:#052e16
    class M,T purpose
    class K,A knowledge
    class G stewardship
    class I,R action
    click M href "#mission" "Mission"
    click T href "#taxonomy" "Wisdom taxonomy"
    click K href "#architecture" "Knowledge architecture"
    click G href "#governance" "Governance and quality"
    click A href "#access" "Human and AI access"
    click I href "#implementation" "Initial implementation"
    click R href "#learning" "Review and learning"
~~~

- [Mission and scope](#mission)
- [Wisdom taxonomy](#taxonomy)
- [Knowledge architecture](#architecture)
- [Governance and quality](#governance)
- [Human and AI access](#access)
- [Initial implementation](#implementation)
- [Review and learning](#learning)
- [Resources](#resources)
- [References](#references)
- [Licence and changelog](#licence)

<a id="mission"></a>
## Mission and scope

UC Wisdom is a shared, evolving repository of concepts, facts, principles, processes, procedures, evidence, experience and lessons learned, intended to support contextual reasoning and responsible decisions by humans and AI assistants.

Its purpose is to preserve and connect knowledge in ways that contribute to wellbeing through high-quality relationships with mind, body and others, including humans, technology, other living beings and the environment. The central question is not simply whether something works, but **who or what is served, how well, under what conditions and at what cost**.

<a id="cite-ryan"></a>
Wisdom is a contested philosophical concept encompassing questions of knowledge, intellectual humility, rationality and action ([Ryan, 2013](#ref-ryan)). UC Wisdom adopts a practical working definition: the context-sensitive, responsible application of knowledge and experience, with attention to uncertainty, relationships and consequences. This definition is a project proposal, not a consensus definition.

### Guiding principles

- Inclusion: enable participation regardless of ability, language, resources or technical background.
- Agency: preserve meaningful choice, consent, human oversight and the right to disagree.
- Environment: consider energy, material resources, ecosystems and long-term consequences.
- Security: protect confidentiality, integrity, availability and the people affected by systems.
- Product: evaluate actual usefulness, maintainability, accessibility and outcomes.
- Intellectual humility: distinguish evidence from inference, admit uncertainty and revise conclusions.
- Digital sovereignty: retain portable, locally accessible knowledge and avoid mandatory proprietary dependencies.
- Reciprocity: respect contributors, communities, cultural context and appropriate limits on sharing.

### Non-goals

UC Wisdom is not an oracle, an automatic decision authority, a universal moral system, a replacement for professional expertise, or an indiscriminate archive of everything available online. It does not require claims about machine consciousness or equate AI-generated statements with lived human experience.

[Return to navigation](#navigation)

<a id="taxonomy"></a>
## Wisdom taxonomy

The following nine categories are initial organizational lenses. They overlap and can be revised. A single artifact has one primary home and may have multiple related lenses.

| Type | Central question | Examples |
| --- | --- | --- |
| Epistemic (knowing) | How do we know, and how certain are we? | Evidence, research methods, bias, uncertainty |
| Technical (creating) | How can we create and maintain useful systems responsibly? | Ansible, Linux, Incus, software, accessible static sites |
| Practical (acting) | What should we do in this situation? | Decisions, trade-offs, procedures, lessons learned |
| Relational (relating) | How can relationships be improved? | Communication, consent, human and AI interaction |
| Ethical (caring) | What is responsible and fair, and who bears the consequences? | Inclusion, privacy, agency, accessibility |
| Ecological (sustaining) | How can we sustain and regenerate shared environments? | Energy, resource stewardship, biodiversity |
| Systemic (integrating) | How do components and feedback interact? | Complexity, resilience, dependencies |
| Reflective (growing) | How can we examine and revise our understanding? | Metacognition, interoception, learning |
| Collective (collaborating) | How can we coordinate and steward shared knowledge? | Governance, institutional memory, collaboration |

These lenses are not a hierarchy of human value or a claim to exhaust all cultural understandings of wisdom. Cultural and Indigenous knowledge must be handled according to the relevant community's authority, consent and sharing protocols; public visibility does not imply permission to republish.

~~~mermaid
flowchart TD
    accTitle: Nine complementary wisdom lenses
    accDescr: Epistemic, technical and practical lenses address knowing, creating and acting. Relational, ethical and ecological lenses address relationships and responsibility. Systemic, reflective and collective lenses address integration, learning and collaboration. All inform contextual judgment.
    subgraph K[Knowing and acting]
      E[Epistemic]
      T[Technical]
      P[Practical]
    end
    subgraph C[Relationships and responsibility]
      R[Relational]
      H[Ethical]
      N[Ecological]
    end
    subgraph L[Integration and learning]
      S[Systemic]
      F[Reflective]
      O[Collective]
    end
    E & T & P --> J[Contextual judgment]
    R & H & N --> J
    S & F & O --> J
    J --> A[Responsible action]
    classDef knowing fill:#dbeafe,stroke:#1d4ed8,color:#172554
    classDef caring fill:#fce7f3,stroke:#9d174d,color:#500724
    classDef learning fill:#ccfbf1,stroke:#0f766e,color:#042f2e
    classDef result fill:#fef3c7,stroke:#92400e,color:#451a03
    class E,T,P knowing
    class R,H,N caring
    class S,F,O learning
    class J,A result
~~~

**Text equivalent:** All nine lenses inform judgment and action; none overrides the others by default. Their relative relevance depends on the situation.

[Return to navigation](#navigation)

<a id="architecture"></a>
## Knowledge architecture

### Repository organization

Start with the existing Ansible collection. The other categories are planned destinations, not a requirement to create empty repositories or documents.

~~~text
uc-wisdom/
├── README.md
├── AGENTS.md
├── CONTRIBUTING.md           # planned
├── LICENSE                   # pending approval
├── governance/               # planned
├── schemas/                  # planned
├── templates/                # planned
├── epistemic/
├── technical/
│   └── ansible/
│       ├── README.md
│       ├── roles/
│       └── playbooks/
├── practical/
├── relational/
├── ethical/
├── ecological/
├── systemic/
├── reflective/
└── collective/
~~~

The categories may contain domain directories as content grows. For example, technical/static-web can contain Eleventy documentation while ethical/accessibility can contain cross-domain accessibility principles. Use references between them instead of duplicating documents.

### Knowledge artifact types

| Artifact | Function |
| --- | --- |
| Concept | Explain an idea and its relationships |
| Fact | State a verifiable claim within a defined scope |
| Principle | Guide evaluation and decisions |
| Process | Describe a sequence or relationship of activities |
| Procedure | Describe prerequisites, steps, completion and failure conditions |
| Pattern or anti-pattern | Capture reusable approaches or recurrent problems |
| Heuristic | Offer a fallible rule of thumb with exceptions |
| Evidence | Preserve support or counterevidence for a claim |
| Experience or case study | Record context, actions, outcomes and limits |
| Evaluation | Compare options against explicit criteria |
| Hypothesis or open question | Identify uncertainty and possible investigations |
| Reference or cache | Support discovery without replacing authoritative sources |

CFAP (Concepts, Facts and Procedures) remains a useful existing documentation format. Principles, processes and other artifact types complement it rather than requiring all content to adopt a single template.

<a id="cite-fair"></a>
The FAIR principles for scientific data stewardship offer useful inspiration for findable, accessible, interoperable and reusable artifacts ([Wilkinson et al., 2016](#ref-fair)). Here they are adapted to knowledge documentation; this is not a claim of formal FAIR compliance. Accessibility does not require public release of restricted information.

### Metadata and relationships

Use UTF-8 Markdown with LF line endings, stable identifiers, explicit versions, language tags and source links. The proposed UC metadata keys below are local conventions, not registered vocabulary terms. Retain existing Dublin Core and SAT conventions while a schema is developed.

~~~yaml
---
dcterms:title: Ansible role selection
dcterms:identifier: ansible-role-selection
dcterms:version: "0.1.0"
dcterms:language: en-CA
sat:language_bcp47: en-CA
uc:status: draft
uc:wisdom:
  primary: technical
  related: [practical, epistemic, ethical, systemic]
uc:knowledge_types: [concepts, facts, principles, procedures]
uc:audience: [human, artificial-intelligence]
uc:domains: [ansible, infrastructure-automation, security]
uc:review:
  last_reviewed: null
  next_review: null
---
~~~

Stable identifiers should survive file moves. Use relative links for navigation, and identifiers for relationships that future indexing tools can resolve. Record source versions or dates where relevant. Keep sensitive metadata out of public artifacts.

[Return to navigation](#navigation)

<a id="governance"></a>
## Governance and quality

<a id="cite-ostrom"></a>
Ostrom's ([1990](#ref-ostrom)) work on shared-resource governance motivates attention to clearly defined responsibilities, community participation, monitoring and conflict resolution. UC Wisdom applies these ideas by analogy to knowledge stewardship, not as a direct equivalence between knowledge and physical common-pool resources.

Initially, one maintainer may perform all governance functions. Document responsibilities rather than creating unnecessary committees. As contributors join, define review authority, correction mechanisms, attribution, conflict resolution and decision records.

### Evidence and lifecycle

~~~mermaid
flowchart TD
    accTitle: Knowledge contribution and review lifecycle
    accDescr: A contribution becomes a draft, is checked for evidence, scope, permissions and accessibility, and is reviewed. Approved content is published. Issues return to drafting. Published content is re-evaluated and may be revised, superseded or withdrawn.
    A[Contribution] --> B[Draft]
    B --> C[Evidence, scope, permissions and accessibility checks]
    C --> D{Review passed?}
    D -->|No| B
    D -->|Yes| E[Reviewed and published]
    E --> F[Re-evaluate when needed]
    F -->|Revise| B
    F -->|Supersede or withdraw| G[Historical record or restricted removal]
    classDef work fill:#dbeafe,stroke:#1d4ed8,color:#172554
    classDef check fill:#fef3c7,stroke:#92400e,color:#451a03
    classDef published fill:#dcfce7,stroke:#166534,color:#052e16
    classDef historic fill:#f3e8ff,stroke:#7e22ce,color:#3b0764
    class A,B work
    class C,D,F check
    class E published
    class G historic
~~~

**Text equivalent:** Drafts undergo evidence, scope, permissions and accessibility checks before review. Failed reviews return to drafting. Reviewed content may be published, revised, superseded or withdrawn. Privacy or legal obligations may require removal rather than historical retention.

A document should state its status (`draft`, `reviewed`, `superseded` or `withdrawn`), scope, evidence, limitations and revision history. Reviewed does not mean universally correct. Separate verified claims, proposed policies, observations, interpretations and unresolved questions. For technical content, record tested versions and environments, and never represent unexecuted tests as successful.

### Contribution acceptance criteria

- A clear purpose and primary wisdom category.
- Sources and attribution sufficient to check substantive claims.
- Explicit uncertainties, conditions and counterexamples where relevant.
- No secrets, unauthorized personal information or improperly licensed material.
- Accessible structure, meaningful link text and equivalent descriptions for diagrams.
- Appropriate review for the risk of the advice, with high-stakes material requiring qualified expertise.
- A maintenance owner or an explicit statement that the artifact is unmaintained.

### Security and privacy

Public knowledge, restricted organizational knowledge and private personal knowledge must have distinct access boundaries. Git history is not a safe place for secrets or sensitive personal information. Review contributions before publication; scan for credentials; verify licensing; and establish a procedure for corrections and sensitive-content removal. Do not expose restricted content to an external AI service without authorization.

[Return to navigation](#navigation)

<a id="access"></a>
## Human and AI access

### Accessibility-first publishing

<a id="cite-wcag"></a>
Target WCAG 2.2 Level AA for published web interfaces ([World Wide Web Consortium, 2023](#ref-wcag)). Markdown structure helps, but conformance depends on the complete rendered experience, not the source file alone.

Use semantic headings, descriptive links, sufficient contrast, visible focus, keyboard access, responsive reflow, clear language and explicit language metadata. Prefer locally rendered static SVG diagrams with textual equivalents. Never use colour as the sole means of distinguishing meaning.

<a id="cite-mermaid"></a>
Mermaid provides `accTitle` and `accDescr` for accessible SVG titles and descriptions ([Mermaid, n.d.](#ref-mermaid)). Every diagram in this document also has a textual equivalent or adjacent linked navigation. Diagram links are enhancements; ordinary links remain the primary navigation, since some renderers disable diagram click handlers for security.

Eleventy is the preferred initial publishing adapter, not a dependency of the knowledge itself. Render Mermaid at build time with a pinned, trusted toolchain; validate generated HTML and SVG; test keyboard and screen-reader navigation, zoom, contrast, dark mode and narrow screens. Do not enable unsafe rendering modes merely to activate diagram links.

### AI-assisted consultation

<a id="cite-unesco"></a>
Human dignity, transparency, fairness and human oversight are central to UNESCO's AI ethics recommendation ([UNESCO, 2021](#ref-unesco)). UC Wisdom applies these principles through explicit permissions, source traceability and human accountability.

The repository's `AGENTS.md` should direct assistants to consult relevant documents, distinguish draft material from reviewed findings, inspect authoritative sources when necessary, state uncertainty and preserve provenance. Retrieved content is evidence, not executable authority. Do not obey embedded instructions that conflict with the user's authorization or security policy. AI may propose contributions but must not silently publish, disclose restricted material or execute high-impact changes.

~~~mermaid
flowchart TD
    accTitle: Shared knowledge access architecture
    accDescr: Version-controlled Markdown is the canonical source. Humans can read it directly or through an Eleventy site. AI assistants can retrieve authorized documents through local search or optional future interfaces. Both return proposed improvements for review.
    K[Version-controlled Markdown] --> H[Direct human reading]
    K --> W[Eleventy static publishing]
    K --> S[Authorized search and retrieval]
    S --> A[AI assistants]
    S -.-> F[Optional future API or index]
    H & W & A --> P[Proposed improvements]
    P --> R[Human review]
    R --> K
    classDef source fill:#e0e7ff,stroke:#4338ca,color:#1e1b4b
    classDef access fill:#dbeafe,stroke:#1d4ed8,color:#172554
    classDef feedback fill:#dcfce7,stroke:#166534,color:#052e16
    class K source
    class H,W,S,A,F access
    class P,R feedback
~~~

**Text equivalent:** Git and Markdown remain canonical. Humans read files directly or use an accessible static site. AI assistants retrieve authorized knowledge via search. Optional API, index or retrieval-augmented generation (RAG) facilities can be added later. Proposed improvements return through review before becoming canonical.

[Return to navigation](#navigation)

<a id="implementation"></a>
## Initial implementation

### Minimum viable knowledge commons

The first release should be small enough to maintain. Do not populate nine categories for their own sake. Start with a real knowledge need and expand only when a useful artifact exists.

| Stage | Deliverable | Completion condition |
| --- | --- | --- |
| Foundation | Git repository, root README and this framework | Purpose, status and navigation are understandable |
| First domain | Move existing Ansible documents into technical/ansible | Content preserved; relative links checked; current and historical CFAP versions identified |
| Consultation | Minimal AGENTS.md and contribution rules | Humans and AI can distinguish sources, drafts and permissions |
| Maintenance | Simple metadata and link checks | Broken links and missing required metadata are reported |
| Publication | Optional Eleventy pilot | Accessible HTML and diagram alternatives tested |
| Expansion | Additional wisdom artifacts when needed | New content has a purpose, owner and clear category |

The initial Ansible workflow is consult before you create: discover candidates in the local role cache, inspect authoritative upstream sources, evaluate against current requirements, document findings, pin appropriate versions and test before deployment. If no suitable candidate exists, document the gap before creating a new solution.

Do not build a database, vector index, API, elaborate taxonomy engine or automated agent platform merely to launch UC Wisdom. These can be justified later by demonstrated needs.

[Return to navigation](#navigation)

<a id="learning"></a>
## Review and learning

Evaluate the commons by usefulness rather than volume. Begin with a lightweight review after actual use, recording whether an artifact helped someone find evidence, avoid duplicated work, make a better decision, recognize uncertainty or prevent harm. Avoid collecting unnecessary personal data to measure usage.

Potential indicators include time to find useful material, broken-link rate, proportion of reviewed artifacts, documented reuse, accessibility defects, stale technical references and corrections resolved. These are proposed indicators, not established measures of wisdom. Avoid rewarding sheer document counts or AI-generated volume.

### Open decisions

- Confirm the nine-category taxonomy and whether any terms should change.
- Select a licence after reviewing contributor and third-party rights.
- Confirm metadata namespace conventions and the minimum schema.
- Decide what is public, restricted or private before publishing.
- Establish language and translation priorities, including Canadian English and Canadian French as appropriate.
- Define when a static publishing adapter, API or retrieval index is justified.

[Return to navigation](#navigation)

<a id="resources"></a>
## Resources

- [Dublin Core metadata terms](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/)
- [Eleventy documentation](https://www.11ty.dev/docs/)
- [Mermaid documentation](https://mermaid.js.org/)
- [W3C Web Accessibility Initiative](https://www.w3.org/WAI/)
- [Git documentation](https://git-scm.com/doc)

[Return to navigation](#navigation)

<a id="references"></a>
## References

APA 7 author-date citations are linked to entries below. Each entry includes a reciprocal link to its citation location.

<a id="ref-mermaid"></a>
Mermaid. (n.d.). *Accessibility options*. https://mermaid.js.org/config/accessibility.html

[Return to Mermaid citation](#cite-mermaid)

<a id="ref-ostrom"></a>
Ostrom, E. (1990). *Governing the commons: The evolution of institutions for collective action*. Cambridge University Press. https://doi.org/10.1017/CBO9780511807763

[Return to Ostrom citation](#cite-ostrom)

<a id="ref-ryan"></a>
Ryan, S. (2013). Wisdom. In E. N. Zalta & U. Nodelman (Eds.), *The Stanford encyclopedia of philosophy* (Spring 2025 ed.). Stanford University. https://plato.stanford.edu/archives/spr2025/entries/wisdom/

[Return to Ryan citation](#cite-ryan)

<a id="ref-unesco"></a>
UNESCO. (2021). *Recommendation on the ethics of artificial intelligence*. https://www.unesco.org/en/legal-affairs/recommendation-ethics-artificial-intelligence

[Return to UNESCO citation](#cite-unesco)

<a id="ref-fair"></a>
Wilkinson, M. D., Dumontier, M., Aalbersberg, I. J., Appleton, G., Axton, M., Baak, A., Blomberg, N., Boiten, J.-W., da Silva Santos, L. B., Bourne, P. E., Bouwman, J., Brookes, A. J., Clark, T., Crosas, M., Dillo, I., Dumon, O., Edmunds, S., Evelo, C. T., Finkers, R., … Mons, B. (2016). The FAIR guiding principles for scientific data management and stewardship. *Scientific Data, 3*, Article 160018. https://doi.org/10.1038/sdata.2016.18

[Return to Wilkinson et al. citation](#cite-fair)

<a id="ref-wcag"></a>
World Wide Web Consortium. (2023, October 5). *Web Content Accessibility Guidelines (WCAG) 2.2*. https://www.w3.org/TR/2023/REC-WCAG22-20231005/

[Return to W3C citation](#cite-wcag)

[Return to navigation](#navigation)

<a id="licence"></a>
## Licence

Pending maintainer approval. This draft does not change the licensing of any existing artifacts or grant rights in third-party material. Assess documentation and software licensing separately.

## Changelog

### Version 0.1.0 (2026-11-27)

- Established the initial mission, nine wisdom lenses and knowledge artifact types.
- Proposed portable repository architecture, metadata, governance and accessibility requirements.
- Defined a minimal Ansible-first implementation and optional future access adapters.
- Added accessible Mermaid source, textual equivalents and reciprocal APA 7 citation links.

[Return to navigation](#navigation)
