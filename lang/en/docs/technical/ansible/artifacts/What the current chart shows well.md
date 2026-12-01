## What the current chart shows well

The pipeline is correct: diamond → action → diamond → action, with clean skip edges that bypass the action when the group membership check fails. The two-node table at the top makes it concrete. The re-entry dotted edge is the right idea.

## What to change

### The "stop" node is wrong

A node that isn't in `servers` or `desktops` shouldn't exist in the normalized inventory — the family is assigned at admission, before `10_onboard.yml`. This isn't a skip (like not being in `incus_hosts`); it's a precondition violation. The chart treats them identically, which is misleading.

Fix: remove the "no" branch from the first diamond entirely. The stage targets `hosts: servers:desktops`, so Ansible only selects nodes that are already in one of those groups. A node not in either simply isn't selected — same mechanism as skipping `incus_hosts`, no special handling needed. The first diamond should look exactly like the others.

### The chart doesn't show accumulation

The word "layer" means each stage adds to what's beneath. The current chart shows stages independently — each decision/action pair looks isolated. What's missing is the sense that the node arrives at stage 50 carrying the results of stages 30 and 40.

Fix: label the connecting edges with what the node has accumulated. Not verbose — just the stage names:

```
r30 -->|"family applied"| g40
r40 -->|"family + platform"| g50
r50 -->|"family + platform + application"| g60
```

Or lighter, just the stage numbers: `"after 30"`, `"after 30, 40"`, `"after 30, 40, 50"`. This makes the layering visible in the edges without cluttering the nodes.

### The re-entry edge is too specific

The dotted edge points at `g40`, but a node could gain membership at any stage — adding `caddy_static` to an existing server, or removing `backed_up`. Make it generic:

```
change -.->|"rerun any stage"| g30
```

Or add a note beside the chart: "The example shows joining `incus_hosts`, but the same applies to any stage."

### A second small diagram would help

The main chart shows the pipeline. A companion diagram showing the two example paths as overlaid routes makes the skip/compose idea instant:

```mermaid
---
config:
 theme: dark
 flowchart:
 curve: linear
 nodeSpacing: 50
 rankSpacing: 50
---
flowchart LR
 s(["start"])
 f["30 family"]
 p["40 platform"]
 a["50 application"]
 b["60 protect"]
 e(["done"])

 s --> f --> p --> a --> b --> e
 f -->|"web01 skips"| a
 s -.->|"web01"| f
 s -.->|"dev01"| f

 classDef stage fill:#1f2937,stroke:#6366f1,stroke-width:1px,color:#a5b4fc
 classDef skip fill:none,stroke:#9ca3af,stroke-width:1px,color:#9ca3af
 class f,p,a,b stage
```

That one's rough — the point is a compact view that says "both nodes walk the same road; one just doesn't stop at the platform exit." You could fold it into the main chart as two coloured paths, but that gets busy fast.

### Integrate the pasted suggestions

Sections 1-7 are my recommendations verbatim, which makes the document read like a review rather than a design. Merge them into flowing prose:

| Current section | Becomes |
|---|---|
| §1 "How layers select roles" | Fold into the stage table as a "Mechanism" column, plus one code block |
| §2 "Rename layers" | Already done — the chart uses playbook numbers. Delete the section. |
| §3 "Skip and compose" | Fold into the paragraph under the chart (you already have a sentence about this). Expand slightly. |
| §4 "Firewall stages" | New subsection under "Rules" or a short "Firewall accumulation" section |
| §5 "Re-entry and addition" | One paragraph after the re-entry dotted edge explanation |
| §6 "Open points" | Keep as a table at the end, but convert the two decisions into the body |
| §7 "Minor structural" | Already addressed by the changes above |

The result is a document that reads as a finished design, not as feedback on a draft.

## Revised chart

```mermaid
---
title: "Applying Layers to a Normalized Node"
config:
 theme: dark
 flowchart:
 curve: basis
 nodeSpacing: 40
 rankSpacing: 40
---
flowchart TB
 start(["Normalized node<br/>after 20_normalize.yml"])

 g30{"In servers<br/>or desktops?"}
 r30("30_family.yml<br/>include family_roles<br/>add firewall_family_services")

 g40{"In incus_hosts?"}
 r40("40_platform.yml<br/>include platform_roles<br/>add firewall_platform_services")

 g50{"In an application group?"}
 r50("50_application.yml<br/>include application_roles<br/>add firewall_application_services")

 g60{"In backed_up?"}
 r60("60_protect.yml<br/>include protect_roles<br/>add firewall_protect_services")

 done(["Fully converged"])

 change(["Group membership changes<br/>at any time"])

 start --> g30
 g30 -->|yes| r30
 g30 -->|no| g40
 r30 -->|"family applied"| g40
 g40 -->|yes| r40
 g40 -->|no| g50
 r40 -->|"family + platform"| g50
 g50 -->|yes| r50
 g50 -->|no| g60
 r50 -->|"family + platform + app"| g60
 g60 -->|yes| r60
 g60 -->|no| done
 r60 -->|"all layers"| done

 change -.->|"rerun that stage only"| g30

 classDef normal fill:#25263a,stroke:#6366f1,stroke-width:2px,color:#a5b4fc
 classDef question fill:#1f2937,stroke:#9ca3af,stroke-width:1px,color:#e5e7eb
 classDef family fill:#1c2b26,stroke:#10b981,stroke-width:2px,color:#6ee7b7
 classDef platform fill:#332a1c,stroke:#f59e0b,stroke-width:2px,color:#fcd34d
 classDef app fill:#352222,stroke:#ef4444,stroke-width:2px,color:#fca5a5
 classDef protect fill:#2a2233,stroke:#a855f7,stroke-width:2px,color:#d8b4fe
 classDef goal fill:#1f2937,stroke:#e5e7eb,stroke-width:2px,color:#f9fafb
 classDef later fill:#1f1f1f,stroke:#9ca3af,stroke-width:1px,stroke-dasharray:4 3,color:#d1d5db

 class start normal
 class g30,g40,g50,g60 question
 class r30 family
 class r40 platform
 class r50 app
 class r60 protect
 class done goal
 class change later
```

Changes from your version: removed the "stop" node (the "no" branch goes straight to the next diamond, same as every other skip); added accumulation labels on the edges after each action; pointed the re-entry edge at `g30` generically; removed the `uc_firewall` mention from the node text (it's implicit in "add firewall_*_services").