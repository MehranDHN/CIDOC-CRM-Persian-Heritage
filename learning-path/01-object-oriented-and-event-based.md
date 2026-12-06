# 01 – Object-Oriented and Event-Based Foundations

**Audience**: Scholars and students in the humanities (art history, architecture, history, manuscript studies, etc.) who are new to object-oriented approaches in data modelling.

CRM class and property names in this path link to the [CIDOC CRM periodic table](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E1).

This document introduces four conceptual ideas that you will meet throughout the CIDOC CRM:

1. Its **object-oriented** character (persistent identity of things).
2. Its use of **first-order logic** to write those identities and relationships as precise statements.
3. Its **event-based** way of modelling cultural heritage.
4. **Cardinality** (how many times a relationship may hold), which the CRM specification calls *quantification*.

It then briefly situates two related frameworks you will encounter: the Getty Cultural Objects Name Authority (CONA) and the Getty Vocabulary Program (GVP), and the CRMdig extension for digital objects and digitisation processes.

---

## 1. Why “Object-Oriented” Matters for Cultural Heritage

In everyday language we say things such as:

- “This is the same manuscript that was copied in Tabriz in 1524.”
- “This is the mosque that was enlarged under Shah Abbas.”
- “This is the same painting that was later overpainted.”

We treat cultural objects as **things that keep their identity** even when they change, move, or are described differently. The CIDOC CRM is built on exactly this idea.

### What “object-oriented” means here (without computer-science jargon)

- Every significant thing (a manuscript, a building, a painting, a person, a place) is treated as an **entity with a persistent identity**.
- We give that entity a stable identifier so that we can talk about “the same thing” across different events, documents, and descriptions.
- Properties (material, size, style, location at a certain time, etc.) are attached to the entity, but the entity itself remains the same.

In CRM terms this is expressed through classes such as:

| CRM Class | Typical Persian example | What it represents |
|-----------|-------------------------|--------------------|
| **[E22 Human-Made Object](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E22)** | A specific Shahnameh manuscript | A physical object made by humans |
| **[E24 Physical Human-Made Thing](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E24)** | A caravanserai or mosque | A physical structure that can be modified over time |
| **[E73 Information Object](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E73)** | The text of the Shahnameh, a particular inscription | The conceptual content (distinct from its physical carriers) |
| **[E21 Person](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E21)** | Ferdowsi, Shah Tahmasp, a calligrapher | A historical individual |

The crucial point for cataloguing is: **we first decide what the “thing” is**, then we describe its history.

### A first look at RDF and CRM terms

You do not need a programming background to read the examples in this path. RDF (Resource Description Framework) represents information as nodes joined by meaningful, directed links; resources are usually identified by URIs (stable identifiers that are not necessarily web pages). A node can represent a person, event, place, object, or a literal value such as a date.

```mermaid
flowchart LR
    Activity["Expedition<br/>E7 Activity"]
    Person["Sven Hedin<br/>E21 Person"]
    Time["Time-span<br/>E52 Time-Span"]
    Activity -->|"P14 carried out by"| Person
    Activity -->|"P4 has time-span"| Time
```

An RDF graph is a network, not inherently a tree: one person can connect to many events, and events can share places or sources. A hierarchy diagram is a simplified view for teaching, not the underlying data structure.

Each arrow can be written as an **RDF triple**: subject, predicate, object. For example:

```turtle
@prefix crm: <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix ex: <https://example.org/cidoc_crm_persian_heritage/entity/> .

ex:expedition_1899 a crm:E7_Activity ;
    crm:P14_carried_out_by ex:sven_hedin .
```

Here, the expedition is the subject, `P14 carried out by` is the predicate (the CRM property), and Sven Hedin is the object. `a` is Turtle shorthand for RDF's `rdf:type`: it says the expedition instance belongs to the CRM class `E7 Activity`.

The word **object** in "subject-predicate-object" names the third position in a triple; it can be a resource or a literal, not necessarily a physical object. An OWL **ObjectProperty** is a formal kind of predicate that links resources to resources.

| Term | Plain-language meaning | Example |
|---|---|---|
| **Entity** | Something identifiable in the model. In CRM, `E1 CRM Entity` is a broad class; people, places, objects, and events are all entities. | `E21 Person`, `E7 Activity` |
| **Class / instance** | A class describes a kind of thing; an instance is one particular member of that kind. | `E21 Person` / Sven Hedin |
| **RDF triple** | A directed statement with a subject, predicate, and object. | Expedition / `P14 carried out by` / Hedin |
| **Predicate / property** | The named relationship or value-link in a triple. CRM properties have identifiers such as `P14`. | `P14 carried out by` |
| **Object property** | A property linking one resource to another resource. | `P14` links an activity to an actor |
| **Datatype property** | A property linking a resource to a literal value. | A date value attached to a time-span |
| **Domain / range** | The ontology's declared class for the subject side (domain) and object side (range) of a property. | `P14`: domain `E7 Activity`, range `E39 Actor` |
| **OWL** (Web Ontology Language) | A formal language for defining classes, properties, and logical relationships between them. CIDOC CRM supplies the model used here. | `E7 Activity` is a kind of event |
| **SKOS** (Simple Knowledge Organization System) | A standard for publishing controlled concepts and concept schemes, such as a shared list of activity types. | `expedition` as a type used with `P2 has type` |

In OWL, domain and range declarations describe meaning and can lead to inferred types; they are not, by themselves, database validation rules that reject every mismatch. When a project needs explicit data-quality checks, it can add validation rules such as SHACL shapes.

## 2. First-Order Logic, starting from ordinary sentences

The official CIDOC CRM text states each class and each property in **first-order logic** (often abbreviated FOL). You can read those formulas as a careful version of sentences you already use as a historian or cataloguer: start from a sentence, then give the names a stable form.

### Three sentences about Sven Hedin

| Everyday sentence | What it claims | A compact form |
|---|---|---|
| Sven Hedin is a person. | One named individual belongs to the class *Person*. | `E21(sven_hedin)` |
| The 1899–1902 expedition was carried out by Sven Hedin. | Two individuals stand in a named relationship. | `P14(expedition_1899, sven_hedin)` |
| Every person is an actor. | The class *Person* is a kind of *Actor*. | `∀x (E21(x) → E39(x))` |

Read the compact form aloud:

- `E21(sven_hedin)` — “`sven_hedin` is an instance of `E21 Person`.”
- `P14(expedition_1899, sven_hedin)` — “the expedition stands in `P14 carried out by` to Hedin.”
- `∀x (E21(x) → E39(x))` — “for every thing *x*, if *x* is a person, then *x* is an actor.”

The same three patterns cover almost every CRM declaration you will open:

| Pattern | FOL shape | CRM reading |
|---|---|---|
| Membership in a class | `E21(x)` | *x* is a person |
| A relationship | `P14(x, y)` | *x* was carried out by *y* |
| “If this, then that” | `A → B` | subclass, or domain/range |
| “For every…” | `∀x …` | a rule that holds of all instances |
| “There is at least one…” | `∃x …` | a required related entity |

### Domain and range as “if the link exists, the ends have types”

The CRM writes `P14` like this (the official symbol `⊃` means the same as `→`, “if … then …”):

```
P14(x, y) → E7(x)
P14(x, y) → E39(y)
```

In words: **if** *x* was carried out by *y*, **then** *x* is an activity and *y* is an actor. That is the logical content of domain `E7 Activity` and range `E39 Actor`: the formula states what the property *means*.

A Persian architectural example uses the same pattern. If a mosque was modified by a restoration, the restoration is an `E11 Modification` and the mosque is an `E24 Physical Human-Made Thing` (via `P31 was modified by`).

### “There exists” — recording what the sources support

Hedin’s birth is a separate entity from Hedin the person:

```
∃b ( E67(b) ∧ P98(b, sven_hedin) )
```

In words: **there is** a birth *b* such that *b* is an `E67 Birth` and *b* brought Hedin into life (`P98`). The graph in the [Sven Hedin case study](../examples/sven-hedin/README.md) records that birth with a time-span beginning 1865-02-19. The FOL sentence is the claim; the Turtle file is one written instance of it.

A Tabas photograph uses existence in the same way. “This plate shows a visual item that represents a mosque” is:

```
∃v ( E36(v) ∧ P65(photo, v) ∧ P138(v, mosque) )
```

The path `E84 → P65 → E36 → P138` is that sentence laid out as CRM nodes.

### Open-world recording

The CRM describes a world of which we only ever record a part. If a photograph’s visual item has `P138` links to *horse* and *square*, the graph records those two representations. A later cataloguer may add a third `P138` to *mosque* when the image supports it. First-order logic makes that attitude explicit: a missing formula is an unstated claim, waiting for evidence.

When you later open a property page on [cidoc-crm.org](https://cidoc-crm.org/), the block **In First Order Logic** is this same language. The next section adds events; the section after that adds *how many* of each relationship the model allows.

## 3. The Event-Based Nature of the CRM

Cultural heritage objects almost never exist in isolation. They are produced, modified, moved, used, damaged, restored, documented, and digitised. The CRM models this reality by treating **events** as first-class citizens.

An **event** represents a change of state in cultural, social, or physical phenomena happening within a specific space and time. Chapter 02 develops that definition through the four pillars Event, Time, Place, and Actor, and shows how the CRM traces those changes on **endurants** (things that persist: [`E77 Persistent Item`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E77)) by recording **perdurants** (things that happen: [`E2 Temporal Entity`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E2)).

### Core idea

Instead of writing a long static description (“this manuscript was made in the 16th century in Tabriz by calligrapher X and later owned by Y”), we record a sequence of events that affected the object.

Typical event classes:

| CRM Class | Meaning | Persian example |
|-----------|---------|-----------------|
| **[E12 Production](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E12)** | The making of an object | Production of a Shahnameh manuscript in Tabriz, 1520s |
| **[E11 Modification](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E11)** | A change to an existing object | Later addition of illumination, rebinding, or architectural enlargement of a mosque |
| **[E7 Activity](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7)** | A broader intentional action | Commissioning of a manuscript by a royal patron |
| **[E65 Creation](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E65)** | Creation of conceptual content | Composition of a particular illustration or poem |
| **[E63 Beginning of Existence](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E63)** | The moment something starts to exist | Founding of a caravanserai |

A simplified pattern that appears again and again is:

```
Object  ←— produced by / modified by —  Event  — carried out by —→ Actor
                                              |
                                              └— took place at —→ Place
                                              └— has time-span —→ Time
```

This event-based approach has several practical advantages for Persian heritage:

- It can express change over time (very important for architecture and for manuscripts that were altered).
- It separates the physical object from its content and from its digital surrogate.
- It makes it easier to link controlled vocabularies and external authorities later.

## 4. Cardinality (CRM quantification)

**Cardinality** answers a practical cataloguing question: for one entity, how many related entities of a given kind may there be? The CRM specification prints this as **Quantification**, using a pair of number ranges:

```
(min, max) for the domain  :  (min, max) for the range
```

- The **first pair** is about one starting entity (the domain): how many times it may use the property.
- The **second pair** is about one arriving entity (the range): how many starting entities may point at it.

`n` means “as many as the evidence requires” (no fixed upper bound). `0` means the link may be omitted. `1` means at least, or at most, one.

### How to read the printed labels

| CRM label (typical) | Notation | One domain instance | One range instance |
|---|---|---|---|
| many to many | `(0,n:0,n)` | optional, repeatable | optional, shareable |
| many to one | `(0,1:0,n)` | optional, at most one | optional, shareable |
| one to many | `(0,n:0,1)` | optional, repeatable | at most one incoming link of this property |
| many to one, **necessary**, **dependent** | `(1,1:1,n)` | exactly one, required | at least one incoming link |
| one to many, **necessary**, **dependent** | `(1,n:1,1)` | at least one, required | exactly one incoming link |

**Necessary** (minimum `1` on the domain side): in the model of reality, that entity has the relationship. Hedin’s birth brought at least one person into life.

**Dependent** (minimum `1` on the range side): the arriving entity is there because of this relationship. A time-span in CRM exists as the time-span *of* some temporal entity.

These figures describe the ontology. A data-entry form may still allow a draft record with gaps; SHACL or a checklist can require more than the CRM itself.

### Worked numbers from this repository’s subject

```mermaid
flowchart TB
    Birth["E67 Birth of Hedin"]
    Hedin["E21 Sven Hedin"]
    Exp["E7 Central Asia expedition"]
    Ts["E52 Time-span 1899–1902"]
    Coll["E78 Tabas selection"]
    Photo["E84 Photograph 1026.0160"]
    Visual["E36 Visual item"]
    Horse["Wikidata horse Q726"]
    Mosque["Wikidata mosque Q32815"]
    Birth -->|"P98 brought into life<br/>(1,n:1,1)"| Hedin
    Exp -->|"P14 carried out by<br/>(0,n:0,n)"| Hedin
    Exp -->|"P4 has time-span<br/>(1,1:1,n)"| Ts
    Coll -->|"P46 is composed of<br/>(0,n:0,n)"| Photo
    Photo -->|"P65 shows visual item"| Visual
    Visual -->|"P138 represents<br/>(0,n:0,n)"| Horse
    Visual -->|"P138 represents"| Mosque
```

| Property | Quantification | Reading on our examples |
|---|---|---|
| **[P98 brought into life](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P98)** | one to many, necessary, dependent `(1,n:1,1)` | One birth may bring several people into life (twins). **Each person has exactly one birth.** Hedin has one [`E67 Birth`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E67). |
| **[P100 was death of](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P100)** | the same shape `(1,n:1,1)` | Each person has exactly one death event. |
| **[P4 has time-span](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P4)** | many to one, necessary, dependent `(1,1:1,n)` | **Each activity has exactly one [`E52 Time-Span`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E52).** Several events may share a span if the sources justify it. Give each expedition a single [`P4`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P4) link. |
| **[P14 carried out by](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14)** | many to many `(0,n:0,n)` | One journey may list Hedin and other actors. Hedin may carry out many journeys (1886, 1890, the three Central Asia expeditions, 1916). |
| **[P46 is composed of](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P46)** | many to many `(0,n:0,n)` | The Tabas [`E78 Collection`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E78) has 67 members. One photograph may also belong to another research grouping. |
| **[P138 represents](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P138)** | many to many `(0,n:0,n)` | One visual item may represent Tabas, a mosque, a horse, and a square together. One Wikidata concept may be represented on many plates. |
| **[P2 has type](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P2)** | many to many `(0,n:0,n)` | A plate may carry AAT *photographs* (`aat:300046300`) and a project activity type. |

Cardinality is why the Hedin graph keeps **one person**, **one birth**, **one death**, and **many activities**: those are the `(1,1)` and `(0,n)` distinctions written as nodes.

### Cardinality in first-order logic

“Each person is brought into life by exactly one birth” is cardinality written as logic:

```
∀x ( E21(x) → ∃b ( E67(b) ∧ P98(b, x) ∧ ∀b2 (P98(b2, x) → b2 = b) ) )
```

In words: for every person *x* there is a birth *b* that brought *x* into life, and any birth *b2* that also brought *x* into life is that same *b*.

“An expedition may be carried out by several actors” needs only existence of the links, with no uniqueness clause — that is `(0,n)` on the domain side of `P14`.

When you model a new Persian object, ask the cardinality question before you mint a node: *must there be one, may there be many, and does the related node depend on this link?* A mosque with several restorations is several `E11` events (`P31` repeating). A physical manuscript with one making is one `E12 Production` (`P108` many to one, necessary, dependent: the object has exactly one production).

## 5. Getty CONA and the Getty Vocabulary Program (GVP)

The Getty Research Institute maintains several controlled vocabularies that are widely used in cultural heritage. Two are especially relevant here:

- **Getty Vocabularies** (AAT, TGN, ULAN, etc.) – the broader program, often referred to as GVP.
- **CONA** (Cultural Objects Name Authority) – a Getty resource specifically designed for works of art and architecture.

### How they relate to the CRM

- CONA provides **authoritative records for cultural objects** (paintings, sculptures, buildings, manuscripts, etc.). Each CONA record can be seen as a candidate for an E22 or E24 entity in the CRM.
- The other Getty vocabularies supply the controlled terms used inside those records (materials from AAT, places from TGN, artists from ULAN).
- In practice, many projects treat a CONA identifier as a stable reference for the object, then use CRM properties to express the events that affected it and to link to AAT/TGN/ULAN terms.

You do not have to use CONA, but understanding its purpose helps you see why the CRM insists on stable object identity: both systems are trying to solve the same problem of “which thing are we talking about?”

## 6. CRMdig – Digital Objects and Digitisation Processes

Most of the material we work with today is digital (scans, photographs, IIIF manifests, 3D models). The CIDOC CRM itself focuses on the cultural objects; **CRMdig** is the official extension that models the digital side.

CRMdig is useful when you need to distinguish:

| Concept | CRM / CRMdig class | Example |
|---------|--------------------|---------|
| The physical manuscript | E22 Human-Made Object | The actual 16th-century codex |
| A digital image or scan of a page | D1 Digital Object (CRMdig) | A high-resolution TIFF or JPEG of folio 42 |
| The act of digitising | D7 Digital Machine Event / related activities | Scanning performed by a particular institution on a certain date |
| An IIIF Manifest or Canvas | Can be linked as a digital surrogate | Internet Archive IIIF resource |

### Why this matters for the present repository

- When we point to an Internet Archive IIIF Canvas or Manifest, we are usually pointing to a **digital object**, not to the physical cultural object itself.
- CRMdig (or a lightweight equivalent pattern) lets us keep these two levels separate while still linking them.
- This separation is essential if we want to encourage people to upload material to the Internet Archive and then describe it properly.

You do not need to master all of CRMdig at the beginning. It is enough to know that the CRM family provides a clear way to talk about both the heritage object **and** its digital representations.

## 7. Putting the Ideas Together – A Minimal Mental Model

When you approach a Persian cultural heritage item, try to answer these questions in order:

1. **What is the persistent thing?** (the manuscript, the building, the painting, the person…)
2. **Which statements are you making?** Write one sentence per fact, then name the CRM class or property (`E21(hedin)`, `P14(expedition, hedin)`).
3. **Which events shaped it?** (production, modification, ownership, documentation…)
4. **How many of each relationship does the CRM allow?** One birth per person; one time-span per event; many actors; many collection members; many `P138` subjects.
5. **Who and where were involved in those events?**
6. **Which controlled terms** (AAT, TGN, Iconclass, Wikidata, CONA…) best describe its type, material, place, or subject?
7. **Is there a digital surrogate** (especially an Internet Archive IIIF resource) that should be linked to it?

This sequence—object identity, logical statements, events, cardinality, then vocabularies and digital surrogates—is the practical core of using the CIDOC CRM for Persian cultural heritage.

---

### Next steps in this learning path

- Continue to **02 – Events, Time, Place, and Actors**, where the four pillars of a CRM historical claim are set out.
- Then **03 – Core Persian Examples**, where those ideas are applied to a manuscript, a building, a person, and an iconographic subject.
- Compare the [Sven Hedin](../examples/sven-hedin/README.md), [TÜYEK seals](../examples/tuyek-seals/README.md), [Aitchison Album](../examples/aitchison-album/README.md), and [Iran 1947 correspondence](../examples/iran-1947-correspondence/README.md) case studies to see the same persistent-entity and event patterns at different scales.
- Or jump to the `examples/` and `turtle/` directories if you prefer to see complete worked examples immediately.

### Further reading (optional)

- CIDOC CRM official site: https://cidoc-crm.org/ — each class and property lists **In First Order Logic** and **Quantification**
- [CIDOC CRM periodic table](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E1) — lookup for every `E` class and `P` property in this path
- Getty CONA: https://www.getty.edu/research/tools/vocabularies/cona/
- CRMdig specification (available from the CIDOC CRM website)

