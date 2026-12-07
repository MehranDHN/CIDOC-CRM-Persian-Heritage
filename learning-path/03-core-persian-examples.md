# 03 – Core Persian Heritage Patterns

**Audience**: Scholars and students in the humanities who have read the foundations (01) and the four pillars Event, Time, Place, and Actor (02), and are now ready to apply them to concrete Persian material.

CRM class and property names in this document link to the [CIDOC CRM periodic table](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E1).

This document presents a small set of recurring modelling patterns using examples from Persian art, architecture, and history. Each pattern starts from a persistent object, then shows the main events that shaped it, and indicates where controlled vocabularies and Linked Data links can later be attached.

The goal is not to produce a complete catalogue record, but to give you a clear mental template you can reuse.
For a Linked Art profile and JSON-LD exchange view of these CRM patterns, see [07 – Linked Art, RDF, CIDOC CRM, and JSON-LD](07-linked-art-rdf-crm-jsonld.md).

---

## Pattern 1: A Manuscript (Physical Object + Content + Production Event)

**Example**: A 16th-century illustrated Shahnameh manuscript produced in Tabriz.

### What is the persistent thing?
- The physical codex itself → **[E22 Human-Made Object](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E22)**
- The text of the Shahnameh (or a particular version of it) → **[E73 Information Object](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E73)** (distinct from any physical carrier)

### Main events
- **[E12 Production](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E12)** – the making of this particular manuscript
- Optionally **[E65 Creation](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E65)** – the creation of specific illustrations or the original composition of the text (if you wish to model them separately)

### Simplified structure

[E22](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E22) Manuscript ← [P108 was produced by](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P108) ← [E12 Production](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E12) ← [P14 carried out by](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14) ← [E39 Actor](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E39) (calligrapher, workshop, patron); [P7 took place at](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P7) ← [E53 Place](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E53); [P4 has time-span](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P4) ← [E52 Time-Span](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E52).

Later you can attach:
- AAT terms for materials and techniques (paper, ink, illumination)
- Iconclass notations for the subject of individual paintings
- Wikidata identifiers for the work, the patron, or the place
- An Internet Archive IIIF Manifest as a digital surrogate

This pattern keeps the physical object, its content, and its production history clearly separated — a foundation for Linked Data.

## Pattern 2: An Architectural Object That Changes Over Time

**Example**: A caravanserai or a mosque that was built in one period and enlarged or restored later.

### What is the persistent thing?
- The building as a whole → **[E24 Physical Human-Made Thing](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E24)** (or [E22](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E22) if you prefer a simpler class)

### Main events
- **[E12 Production](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E12)** (or [E63 Beginning of Existence](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E63)) – original construction
- One or more **[E11 Modification](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E11)** events – later enlargements, restorations, or changes of function

### Simplified structure

[E24](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E24) Building ← [P108 was produced by](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P108) ← [E12 Production](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E12) (original); ← [P31 was modified by](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P31) ← [E11 Modification](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E11) (later phase) ← [P14 carried out by](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14) ← [E39 Actor](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E39); [P7 took place at](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P7) ← [E53 Place](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E53); [P4 has time-span](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P4) ← [E52 Time-Span](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E52).

This pattern is especially useful for Persian architecture, where buildings frequently show multiple historical layers. Each modification remains an event linked to the same persistent building.

## Pattern 3: A Historical Person and Their Activities

**Example**: A calligrapher, painter, or patron.

### What is the persistent thing?
- The person → **[E21 Person](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E21)**

### Main events
- Activities they carried out ([E7 Activity](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7), [E12 Production](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E12), [E65 Creation](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E65), etc.)
- Events that affected them ([E67 Birth](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E67), [E69 Death](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E69), holding an office, etc.)

### Simplified structure

[E21 Person](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E21) ← [P14 carried out by](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14) ← [E7 Activity](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7) / [E12 Production](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E12); [P7 took place at](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P7) ← [E53 Place](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E53); [P4 has time-span](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P4) ← [E52 Time-Span](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E52).

Wikidata and ULAN are natural places to align person records. Once the person is stably identified, all the events they participated in can be linked.

The [Sven Hedin case study](../examples/sven-hedin/README.md) develops this pattern from a person record into separately modelled life events and expeditions, while documenting which route claims still need evidence.

## Pattern 4: An Iconographic Subject

**Example**: A scene from the Shahnameh or a biblical/quranic narrative depicted in a Persian manuscript or wall painting.

### What is the persistent thing?
- The visual item or the conceptual subject → often modelled via **[E36 Visual Item](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E36)** or simply referenced through Iconclass
- The physical carrier remains an [E22](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E22)

### Linking
- Use **[P129 is about](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P129)** or **[P67 refers to](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P67)** to connect the object or image to an Iconclass notation (or a Wikidata item).

This pattern shows how controlled vocabularies for subject matter fit into the object- and event-based model without replacing it.

## Pattern 5: A Historical Milestone (the 1906 Mashrouteh)

Applying the CIDOC CRM to a historical milestone such as the **1906 Persian (Iranian) Constitutional Revolution (*Mashrouteh*)** shows how a narrative becomes a graph of the four pillars from [chapter 02](02-events-time-place-actors.md).

The CRM is event-centric: it models history as **perdurants** ([`E2 Temporal Entity`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E2) — events and activities in time) that connect and modify **endurants** ([`E77 Persistent Item`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E77) — people, groups, physical documents, and abstract texts) across specific spatial and temporal boundaries. An event is a change of state in cultural, social, or physical phenomena happening within a specific space and time.

### Core entity classification

| Component | CRM class | Instance | Nature |
|---|---|---|---|
| Macro event / historical era | [`E4 Period`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E4) (or [`E5 Event`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E5)) | 1906 Persian Constitutional Revolution | Perdurant: a coherent set of social, political, and physical interactions |
| Spatial extent | [`E53 Place`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E53) | Tehran, Qajar Persia (Iran) | Place of the period |
| Temporal extent | [`E52 Time-Span`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E52) with [`E61 Time Primitive`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E61) | 1905–1911 CE (macro) or August 1906 CE (signing phase) | Time pillar |
| Actor (person) | [`E21 Person`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E21) | Mozaffar al-Din Shah Qajar | Endurant |
| Actor (group) | [`E74 Group`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E74) | Persian Constitutionalist Coalition (merchants, clergymen, intellectuals) | Endurant |
| Intellectual text | [`E33 Linguistic Object`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E33) / [`E28 Conceptual Object`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E28) | Text of the *Farman-e Mashrouteh* (Royal Proclamation) | Endurant (conceptual) |
| Physical manuscript | [`E22 Human-Made Object`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E22) | Calligraphed and sealed proclamation | Endurant (physical) |

### Sub-event A: protests and sanctuary (*Bast* at the British Legation)

The mass gathering of constitutional protestors in July–August 1906 is an [`E7 Activity`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7) (intentional [`E5 Event`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E5)).

| Property | Object |
|---|---|
| [`P14 carried out by`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14) | Persian Constitutionalist Coalition ([`E74 Group`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E74)) |
| [`P7 took place at`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P7) | Grounds of the British Legation, Tehran ([`E53 Place`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E53)) |
| [`P4 has time-span`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P4) | July–August 1906 ([`E52 Time-Span`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E52)) |

### Sub-event B: composing and signing the Royal Decree (*Farman-e Mashrouteh*)

Mozaffar al-Din Shah Qajar signing the decree on 5 August 1906 is an [`E65 Creation`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E65) (subclass of [`E7 Activity`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7) and [`E63 Beginning of Existence`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E63)).

| Property | Object |
|---|---|
| [`P14 carried out by`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14) | Mozaffar al-Din Shah Qajar ([`E21 Person`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E21)) |
| [`P14.1 in the role of`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14.1) | Monarch / Signatory ([`E55 Type`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E55)) |
| [`P17 was motivated by`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P17) | Protests at the British Legation ([`E7 Activity`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7)) |
| [`P94 has created`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P94) | Text of the *Farman-e Mashrouteh* ([`E33 Linguistic Object`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E33)) |

### Sub-event C: calligraphing and producing the physical document

The drafting, ornamentation, and sealing of the manuscript is an [`E12 Production`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E12).

| Property | Object |
|---|---|
| [`P108 has produced`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P108) | Physical Farman manuscript ([`E22 Human-Made Object`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E22)) |

The physical manuscript [`P128 carries`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P128) the text of the Farman ([`E33 Linguistic Object`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E33)).

### Semantic graph

```mermaid
flowchart TB
    Period["E4 Period<br/>1906 Mashrouteh"]
    Ts["E52 Time-Span<br/>August 1906"]
    Date["E61 1906-08-05"]
    Tehran["E53 Place<br/>Tehran, Qajar Persia"]
    Sign["E65 Creation<br/>Signing of the Farman"]
    Shah["E21 Mozaffar al-Din Shah"]
    Role["E55 Qajar Monarch"]
    Bast["E7 Activity<br/>Bast sanctuary protest"]
    Legation["E53 British Legation grounds"]
    Text["E33 Text of Farman-e Mashrouteh"]
    Ms["E22 Physical royal decree"]
    Prod["E12 Calligraphy and sealing"]
    Period -->|"P4 has time-span"| Ts
    Ts -->|"P82 at some time within"| Date
    Period -->|"P7 took place at"| Tehran
    Period -->|"P9 consists of"| Sign
    Sign -->|"P14 carried out by"| Shah
    Sign -->|"P14.1 in the role of"| Role
    Sign -->|"P17 was motivated by"| Bast
    Bast -->|"P7 took place at"| Legation
    Sign -->|"P94 has created"| Text
    Ms -->|"P128 carries"| Text
    Prod -->|"P108 has produced"| Ms
    click Period "https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E4"
    click Ts "https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E52"
    click Date "https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E61"
    click Tehran "https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E53"
    click Sign "https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E65"
    click Shah "https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E21"
    click Role "https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E55"
    click Bast "https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7"
    click Legation "https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E53"
    click Text "https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E33"
    click Ms "https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E22"
    click Prod "https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E12"
```

Open each code on the [periodic table](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E4): [`E4`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E4), [`E52`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E52), [`E61`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E61), [`E53`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E53), [`E65`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E65), [`E21`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E21), [`E55`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E55), [`E7`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7), [`E33`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E33), [`E22`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E22), [`E12`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E12), [`P4`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P4), [`P82`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P82), [`P7`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P7), [`P9`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P9), [`P14`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14), [`P14.1`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14.1), [`P17`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P17), [`P94`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P94), [`P128`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P128), [`P108`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P108).

### Why this precision matters

Separating message from medium keeps the abstract text ([`E33 Linguistic Object`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E33)) distinct from the physical paper ([`E22 Human-Made Object`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E22)) via [`P128 carries`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P128). Copies, printed books, and digital transcriptions of the 1906 Constitution can all point back to one [`E65 Creation`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E65).

The signing event, the Shah, and the paper remain disjoint nodes. A query can then ask for historical events [`P14 carried out by`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14) Qajar rulers, [`P7 took place at`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P7) Tehran, in August 1906.

## Pattern 6: A Seal Impression on a Manuscript Page

**Example**: A seal impression recorded on folio 1a of a manuscript.

First separate the **physical page**, the **mark on the page**, and their
**digital images**:

| Thing | Simple meaning | CRM link |
|---|---|---|
| Manuscript and leaf | The physical book and one of its physical leaves | [`P46 is composed of`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P46) links the manuscript to the leaf |
| Seal impression | The physical mark left on the leaf | The leaf [`P56 bears feature`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P56) the impression |
| Inscription | The writing carried by the physical leaf | The leaf [`P128 carries`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P128) an [`E34 Inscription`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E34) |
| IIIF page and seal Canvases | Digital views, not the physical page or impression | Each Canvas refers to the physical thing it shows |

```text
Physical manuscript
  └─ P46 is composed of → Physical leaf, folio 1a
                            ├─ P56 bears feature → Seal impression
                            └─ P128 carries → Inscription

Source IIIF Collection
  └─ contains → IIIF Manifest
                  ├─ Canvas: seal close-up → refers to impression
                  └─ Canvas: whole page → refers to leaf
```

The [TÜYEK Seal Database case study](../examples/tuyek-seals/README.md)
demonstrates this with record `yekmu0001`. The record identifies a manuscript
and folio, and its IIIF Manifest has separate seal and page Canvases. This is a
careful working interpretation: the record and images support an impression
on the page, but they do not prove that the seal matrix itself survives.
Likewise, the Manifest does not give coordinates that locate the close-up on
the whole-page Canvas, so do not invent that link.

If the database instead describes a separate seal matrix, model it as another
physical object. Link it to the impression only when a source supports that
claim.

## Pattern 7: Archival Correspondence and Many IIIF Pages

**Example**: One archival file supplied as a 702-Canvas IIIF Manifest, with
page types, a telegram document, OCR segments, and communication activities.

Keep the following levels separate:

| Thing | Simple meaning | CRM link |
|---|---|---|
| Archival file | The physical or conceptual collection unit described by the catalogue | `E84 Information Carrier` / `E31 Document` with file-level metadata |
| IIIF Manifest and Range | Digital navigation and sequence resources | `crmdig:D1 Digital Object`; `P148 has component` to Canvas resources |
| IIIF Canvas | One supplied image view or page surface | `crmdig:D1 Digital Object`; no type until supported by evidence |
| Telegram or letter | A bounded content item | `E31 Document`, with `P67 refers to` to its text segments |
| Linguistic text | Header, distribution instructions, OCR body, etc. | `E33 Linguistic Object` with `P190 has symbolic content` |
| Communication activity | Dispatch or receipt | `E7 Activity`, with separate actors and time-spans |

The [Iran 1947 correspondence case study](../examples/iran-1947-correspondence/README.md)
applies this pattern to a Qatar Digital Library Manifest. It preserves all 702
Canvases and explicitly leaves 697 pages unclassified rather than guessing.
The sample telegram is a separate document linked to one identified Canvas;
dispatch, receipt, and the source-reported permission for Seyed Zia to leave
prison are separate activities. The [Turtle graph](../examples/iran-1947-correspondence/iran-1947-correspondence.ttl),
[SHACL page-type shapes](../examples/iran-1947-correspondence/page-type-shapes.ttl),
and [generated report](../examples/iran-1947-correspondence/report.md) show the
full evidence boundary and review projections.


## How These Patterns Support Linked Data

Each pattern above creates stable nodes (the objects and events) that can later receive links to external resources:

| External resource | Typical role | Example link |
|-------------------|--------------|--------------|
| Getty AAT | Type, material, technique | [`P2 has type`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P2) → AAT term |
| Getty TGN | Place | [`P7 took place at`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P7) → TGN place |
| Iconclass | Subject / iconography | [`P129 is about`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P129) → Iconclass notation |
| Wikidata | Persons, works, places, identifiers | Direct URI or alignment |
| Getty CONA | Cultural object authority | Reference for the [`E22`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E22) / [`E24`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E24) |
| Internet Archive IIIF | Digital surrogate | Link from physical object to digital object |

Because the CRM insists on persistent identity and explicit events, these external links remain meaningful and reusable. This is the practical bridge between traditional cataloguing and Linked Data.

## Practical Advice When You Start Modelling

1. Decide first what the main persistent object is.
2. List the most important events that affected it (you do not need every detail at the beginning).
3. Only then add controlled vocabulary terms and external identifiers.
4. Keep digital surrogates (IIIF, Internet Archive, etc.) clearly distinguished from the physical or conceptual object.

## Next Steps

- Examine the ready-to-use Turtle files in the `turtle/` directory (when available) that implement these patterns.
- Compare the [Sven Hedin](../examples/sven-hedin/README.md), [TÜYEK seal](../examples/tuyek-seals/README.md), [Aitchison Album](../examples/aitchison-album/README.md), and [Iran 1947 correspondence](../examples/iran-1947-correspondence/README.md) case studies.
- Continue to **04 – Controlled Vocabularies**, where AAT, TGN, Iconclass, and Wikidata are treated in more detail and their role in Linked Data is expanded.
- Or move to the Internet Archive + IIIF section if your immediate interest is digital participation.

---

These six patterns cover recurring cases you will meet when indexing Persian cultural heritage with the CIDOC CRM. They can be combined and extended as needed.
