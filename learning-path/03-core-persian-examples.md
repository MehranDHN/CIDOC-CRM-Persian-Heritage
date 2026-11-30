# 03 – Core Persian Heritage Patterns

**Audience**: Scholars and students in the humanities who have read the foundations (01) and the four pillars Event, Time, Place, and Actor (02), and are now ready to apply them to concrete Persian material.

This document presents a small set of recurring modelling patterns using examples from Persian art, architecture, and history. Each pattern starts from a persistent object, then shows the main events that shaped it, and indicates where controlled vocabularies and Linked Data links can later be attached.

The goal is not to produce a complete catalogue record, but to give you a clear mental template you can reuse.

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
```
E22 Manuscript
    ← P108 was produced by ← E12 Production
                               ← P14 carried out by ← E39 Actor (calligrapher, workshop, patron)
                               ← P7 took place at ← E53 Place
                               ← P4 has time-span ← E52 Time-Span
```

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
```
E24 Building
    ← P108 was produced by ← E12 Production (original)
    ← P31 was modified by ← E11 Modification (later phase)
                            ← P14 carried out by ← Actor
                            ← P7 took place at ← Place
                            ← P4 has time-span ← Time-Span
```

This pattern is especially useful for Persian architecture, where buildings frequently show multiple historical layers. Each modification remains an event linked to the same persistent building.

## Pattern 3: A Historical Person and Their Activities

**Example**: A calligrapher, painter, or patron.

### What is the persistent thing?
- The person → **[E21 Person](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E21)**

### Main events
- Activities they carried out ([E7 Activity](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7), [E12 Production](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E12), [E65 Creation](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E65), etc.)
- Events that affected them (birth, death, holding an office, etc.)

### Simplified structure
```
E21 Person
    → P14 carried out by ← E7 Activity / E12 Production
                           ← P7 took place at ← Place
                           ← P4 has time-span ← Time-Span
```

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

## Modeling a Historical Milestone as Example

Applying the CIDOC Conceptual Reference Model (CRM) to a historical milestone like the **1906 Persian (Iranian) Constitutional Revolution (*Mashrouteh*)** illustrates how the ontology transforms historical narratives into structured, machine-readable knowledge.

Because CIDOC CRM is **event-centric**, it models history as a network of **perdurants** (events and activities happening in time) that connect and modify **endurants** (people, groups, physical documents, and abstract texts) across specific spatial and temporal boundaries.


### **1. Core Entity Classification**

To model the revolution, the CRM first categorizes the key historical components into their primary classes:

*   **The Macro Event / Historical Era:** 
    *   **Class:** `E4 Period` (or `E5 Event`)
    *   **Instance:** *1906 Persian Constitutional Revolution*
    *   **Nature:** A perdurant (temporal entity) representing a coherent set of social, political, and physical interactions.
*   **The Spatial Extent:**
    *   **Class:** `E53 Place`
    *   **Instance:** *Tehran, Qajar Persia (Iran)*
    *   **Nature:** A defined 2D/3D spatial area on the surface of the Earth.
*   **The Temporal Extent:**
    *   **Class:** `E52 Time-Span`
    *   **Value (`E61 Time Primitive`):** `1905–1911 CE` (macro) or `August 1906 CE` (signing phase).
*   **The Key Actors (Endurants):**
    *   **`E21 Person`:** *Mozaffar al-Din Shah Qajar* (Monarch).
    *   **`E74 Group`:** *Persian Constitutionalist Coalition* (comprising merchants, clergymen, intellectuals).
*   **The Intellectual & Physical Deliverables:**
    *   **`E33 Linguistic Object` / `E28 Conceptual Object`:** The intellectual text of the *Farman-e Mashrouteh* (Royal Proclamation).
    *   **`E22 Human-Made Object`:** The original calligraphed and sealed physical manuscript of the Royal Proclamation.


### **2. Step-by-Step Semantic Breakdown of Key Sub-Events**

#### **Sub-Event A: The Protests and Sanctuary (*Bast* at the British Legation)**
*   **Event:** The mass gathering of constitutional protestors in July–August 1906.
*   **CRM Modeling:**
    *   The protest is instantiated as an **`E7 Activity`** (a specialized `E5 Event` driven by intentional action).
    *   It is linked to the social group using **`P14 carried out by`** \\(\rightarrow\\) `Persian Constitutionalist Coalition` (`E74 Group`).
    *   It is linked to the location using **`P7 took place at`** \\(\rightarrow\\) `Grounds of the British Legation, Tehran` (`E53 Place`).
    *   It is linked to its timeframe using **`P4 has time-span`** \\(\rightarrow\\) `July–August 1906` (`E52 Time-Span`).

#### **Sub-Event B: Composing and Signing the Royal Decree (*Farman-e Mashrouteh*)**
*   **Event:** Mozaffar al-Din Shah Qajar officially signing the decree granting a constitutional assembly on August 5, 1906.
*   **CRM Modeling:**
    *   The act of authoring and issuing the decree is an **`E65 Creation`** event (a subclass of `E7 Activity` and `E63 Beginning of Existence`).
    *   **`P14 carried out by`** \\(\rightarrow\\) `Mozaffar al-Din Shah Qajar` (`E21 Person`).
    *   **`P14.1 in the role of`** \\(\rightarrow\\) `Monarch / Signatory` (`E55 Type`).
    *   **`P17 was motivated by`** \\(\rightarrow\\) `Protests at the British Legation` (`E7 Activity`).
    *   **`P94 has created`** \\(\rightarrow\\) `Text of the Farman-e Mashrouteh` (`E33 Linguistic Object`).

#### **Sub-Event C: Calligraphing and Producing the Physical Document**
*   **Event:** The physical drafting, ornamentation, and sealing of the manuscript paper.
*   **CRM Modeling:**
    *   The physical creation is an **`E12 Production`** event.
    *   **`P108 has produced`** \\(\rightarrow\\) `Physical Farman Manuscript` (`E22 Human-Made Object`).
    *   **`P128 carries`** \\(\rightarrow\\) `Text of the Farman-e Mashrouteh` (`E33 Linguistic Object`).


### **3. Complete Semantic Knowledge Graph (Triples)**

```text
[1906 Persian Constitutional Revolution] (E4 Period)
  ├── P4 has time-span ───────────────> [August 1906 CE] (E52 Time-Span)
  │                                       └── P82 at some time within ──> "1906-08-05" (E61 Time Primitive)
  ├── P7 took place at ───────────────> [Tehran, Qajar Persia] (E53 Place)
  └── P9 consists of (has sub-event) ─> [Signing of the Royal Farman] (E65 Creation)
                                          ├── P14 carried out by ─────> [Mozaffar al-Din Shah] (E21 Person)
                                          │                               └── P14.1 in the role of ──> [Qajar Monarch] (E55 Type)
                                          ├── P17 was motivated by ───> [Bast Sanctuary Protest] (E7 Activity)
                                          │                               └── P7 took place at ─────> [British Legation Grounds] (E53 Place)
                                          └── P94 has created ────────> [Text of Farman-e Mashrouteh] (E33 Linguistic Object)
                                                                          ▲
                                                                          │ P128 is carried by
                                                                          │
                                                                        [Physical Royal Decree Manuscript] (E22 Human-Made Object)
                                                                          ▲
                                                                          │ P108 was produced by
                                                                          │
                                                                        [Calligraphy & Sealing Work] (E12 Production)
```


### **4. Why This Ontological Precision Matters**

1. **Separating Message from Medium (`E33` vs. `E22`):** By separating the **abstract text** (`E33 Linguistic Object`) from the **physical paper** (`E22 Human-Made Object`) using `P128 carries`, researchers can document multiple manuscript copies, modern printed books, or digital transcriptions of the 1906 Constitution while linking them all back to a single original creation event (`E65`).
2. **Disjointness and Logical Reasoning:** The model enforces that the event (signing the decree) is disjoint from the actor (the Shah) and the object (the paper). This prevents data confusion across disparate archival systems when querying for all historical events carried out by Qajar rulers in Tehran during August 1906.



## How These Patterns Support Linked Data

Each pattern above creates stable nodes (the objects and events) that can later receive links to external resources:

| External resource | Typical role | Example link |
|-------------------|--------------|--------------|
| Getty AAT | Type, material, technique | `P2 has type` → AAT term |
| Getty TGN | Place | `P7 took place at` → TGN place |
| Iconclass | Subject / iconography | `P129 is about` → Iconclass notation |
| Wikidata | Persons, works, places, identifiers | Direct URI or alignment |
| Getty CONA | Cultural object authority | Reference for the E22/E24 |
| Internet Archive IIIF | Digital surrogate | Link from physical object to digital object |

Because the CRM insists on persistent identity and explicit events, these external links remain meaningful and reusable. This is the practical bridge between traditional cataloguing and Linked Data.

## Practical Advice When You Start Modelling

1. Decide first what the main persistent object is.
2. List the most important events that affected it (you do not need every detail at the beginning).
3. Only then add controlled vocabulary terms and external identifiers.
4. Keep digital surrogates (IIIF, Internet Archive, etc.) clearly distinguished from the physical or conceptual object.

## Next Steps

- Examine the ready-to-use Turtle files in the `turtle/` directory (when available) that implement these patterns.
- Continue to **04 – Controlled Vocabularies**, where AAT, TGN, Iconclass, and Wikidata are treated in more detail and their role in Linked Data is expanded.
- Or move to the Internet Archive + IIIF section if your immediate interest is digital participation.

---

These four patterns cover the majority of cases you will meet when indexing Persian cultural heritage with the CIDOC CRM. They can be combined and extended as needed.
