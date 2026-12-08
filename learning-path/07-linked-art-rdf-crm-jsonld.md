# 07 – Linked Art, RDF, CIDOC CRM, and JSON-LD

**Audience**: Scholars, students, cataloguers, and cultural-heritage practitioners in the humanities who want to share Persian cultural-heritage data in a usable, interoperable form — without needing a background in data science, programming, or ontology engineering.

Linked Art offers a shared, practical way to describe cultural-heritage resources for exchange. Its model is an application profile based on a streamlined subset of CIDOC CRM 7.1.3, with agreed patterns and vocabulary guidance. It is not a replacement for RDF, nor a different ontology intended to replace the CRM. It is a profile for using CRM-aligned concepts consistently, and it has a JSON-LD representation and a separately documented API.

Think of it this way: if CIDOC CRM is a detailed reference grammar for describing cultural heritage, Linked Art is a style guide — it tells you which parts of the grammar matter most for exchanging data with other institutions, and gives you ready-made patterns so you do not have to invent them yourself.

This chapter assumes you have read chapters 01–06. It explains Linked Art in plain language, using Persian heritage examples throughout, and shows how to move from the repository's Turtle/CRM graphs to Linked Art JSON-LD.

---

## RDF, CIDOC CRM, Linked Art, and JSON-LD: different roles

These terms describe related but distinct layers. You do not need to master all of them to use Linked Art.

| Layer | What it does | Plain-language analogy | In this repository |
|---|---|---|---|
| **RDF** | A data model: resources and statements (subject, predicate, object) forming a graph. | A web of index cards, each saying “this thing is related to that thing in this way.” | The case-study graphs are RDF, written in Turtle. |
| **CIDOC CRM** | An ontology: classes and properties for describing cultural-heritage entities, events, and relationships. | A detailed dictionary of terms — what counts as a “person,” “event,” “place,” and how they connect. | The shared semantic backbone of the case studies, written as Turtle using CRM classes and properties. |
| **Linked Art** | A cultural-heritage application profile based on a streamlined CRM, with agreed patterns, vocabulary guidance, and core entity descriptions. | A style guide and template library: “use these terms, in this shape, so other systems can understand you.” | A possible profile for exposing selected project data consistently to other systems. |
| **JSON-LD** | A JSON syntax for expressing linked data, including RDF graphs. | A fill-in-the-blanks form that computers can read, where each blank has a defined meaning. | Linked Art's core serialization; Turtle remains the existing serialization used by the examples. |
| **Linked Art API 1.0** | Web API conventions for retrieving and discovering Linked Art records. | A website that answers “give me the record for this object/person/place” in a standard format. | A publishing and access layer, not a replacement for the underlying model or RDF. |

JSON-LD and Turtle can express the same RDF graph. Converting between syntaxes does not by itself change the graph's meaning. But mapping a detailed, source-grounded CRM graph into a Linked Art record can require modelling choices: the profile has its own patterns, scope, and constraints. A JSON document is not automatically Linked Art merely because it uses JSON syntax, and a Turtle graph does not become a Linked Art record through serialization alone.

---

## What Linked Art covers

Linked Art's model is organized around physical objects and digital content, collections and sets, and related entities. Its documentation has focused topics for **People and Organizations** (agential entities), **Places** (spatial entities), **Concepts** (the conceptual or subject layer, including classifications, materials, and languages), **Events** (temporal entities), and **Textual Documents**. These groupings are a documentation and modelling guide, not a claim that every entity belongs to only one conceptual category.

Linked Art is designed for interoperability and practical reuse, not to replace every institution's full catalogue or archival system. Its own documentation describes textual-document patterns as a way to identify and reference texts in relation to more specific systems; it does not aim to provide a complete archival finding aid or library-management model. For archival collections such as the Iran 1947 correspondence example, use it as an exchange profile alongside specialist archival description, local metadata requirements, and IIIF — not as a reason to discard those details.

---

## Core entities: a plain-language tour

Linked Art groups entities into a few families. Below each family is explained with a Persian heritage example, so you can see how your own material fits.

### Objects (physical things made by humans)

The central class is `HumanMadeObject` — anything made by human activity: a manuscript, a photograph, a seal, a building, a tile, a coin, a carpet.

**Persian heritage example**: a Safavid-era manuscript page held in a library. In Linked Art, this would be a `HumanMadeObject` with:
- a `classified_as` link to a type concept (e.g., AAT “manuscript” or “illuminated manuscript”)
- an `identified_by` name (its shelfmark or title)
- a `produced_by` production event (when and where it was made, by whom)
- a `carries` link to the textual content it bears
- a `current_location` or ownership history

### Digital content

Digital surrogates — scans, photographs, IIIF Canvases, Manifests — are modelled as `DigitalObject`, distinct from the physical object they represent. A photograph of a manuscript page is not the manuscript page.

**Persian heritage example**: an Internet Archive IIIF Manifest for a digitised Qajar photograph. The photograph (physical glass plate) is a `HumanMadeObject`; the IIIF Manifest and Canvas are `DigitalObject` instances that refer to it.

### People and organizations (actors)

`Person` is used for individual humans; `Group` is used for collectives (a workshop, a publishing house, a museum, a royal court). Actors carry out activities: they produce objects, create texts, own things, participate in events.

**Persian heritage example**: the photographer Antoin Sevruguin is a `Person`; the Imperial Russian Legation in Tehran is a `Group`. Both can be linked to activities such as photographic production or diplomatic correspondence.

### Places

`Place` is an extent in space, independent of time: a city, a region, a monument, a specific room. Places can be nested (Isfahan is part of Iran) and can carry geospatial coordinates.

**Persian heritage example**: Tabas, South Khorasan, Iran is a `Place`; it can be `part_of` a larger place (South Khorasan province, Iran) and can carry coordinates from TGN or LOC.

### Concepts

Concepts are “units of thought”: object types, materials, techniques, subjects, languages. Linked Art leans on the Getty Art and Architecture Thesaurus (AAT) for these, but lets you define local concepts when needed, with equivalence links to external authorities.

**Persian heritage example**: “gilding” is a technique concept from AAT; “Nastaliq” is a script concept; “caravanserai” is an object-type concept. You can keep local labels in Persian while linking to the AAT concept.

### Events

`Event` covers things that happen: productions, creations, births, deaths, destructions, encounters. `Activity` is an event intentionally carried out by people. `Period` is a span of time (a century, a dynasty).

**Persian heritage example**: the 1906 photographic production at Rabat-gur is an `Activity` carried out by Sven Hedin; the Qajar dynasty is a `Period`; the birth of a person is a `Birth` event.

### Textual Documents

Textual content is distinguished from the physical or digital carrier that holds it. A letter, telegram, manuscript, or transcription is a `LinguisticObject`; it can be `carried` by a `HumanMadeObject` (the paper) or `digitally_carried_by` a `DigitalObject` (a scan).

**Persian heritage example**: the Iran 1947 correspondence case study models a telegram as a `LinguisticObject` (`content` = the OCR transcription), separate from the physical page (`HumanMadeObject`) and the QDL Canvas (`DigitalObject`).

---

## Why this matters for Persian heritage

Most formal CIDOC CRM documentation and published examples remain strongly oriented toward Western cultural heritage. Linked Art's streamlined model and JSON-LD format give Persian heritage institutions a practical on-ramp to linked data without requiring them to adopt the full CRM ontology. You can:

- Publish a small, correct Linked Art record for one manuscript or photograph.
- Link it to AAT, TGN, Wikidata, or Iconclass concepts that humanities scholars already recognise.
- Expose it through a Linked Art-compatible API so other systems can find and reuse it.
- Keep your detailed CRM/Turtle research graph as the source of truth, and derive a Linked Art exchange view from it.

---

## JSON-LD made simple

JSON-LD is JSON with a context that tells software what each key means. You do not need to write JSON-LD by hand for every record — you can generate it from your CRM data. But you do need to recognize the shape so you can review and validate it.

Every Linked Art record has:

| Field | Meaning |
|---|---|
| `@context` | Points to the Linked Art context document (`https://linked.art/ns/v1/linked-art.json`). This is what makes it Linked Art rather than plain JSON. |
| `id` | A stable web address (URI) for this record. |
| `type` | The class: `HumanMadeObject`, `Person`, `Place`, `LinguisticObject`, `Set`, `Activity`, etc. |
| `_label` | A human-readable name. |
| `classified_as` | The type or category, as a concept reference (often an AAT concept). |
| `identified_by` | Names and identifiers (primary name, system number, shelfmark). |
| `carried_out_by` / `carries` / `part_of` / `member_of` | Relationships to other entities. |

Here is a minimal Linked Art record for a Persian manuscript page:

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/object/persian-manuscript-page-001",
  "type": "HumanMadeObject",
  "_label": "Folio from the Shahnameh, 16th century",
  "classified_as": [
    {
      "id": "http://vocab.getty.edu/aat/300028051",
      "type": "Type",
      "_label": "Book"
    }
  ],
  "identified_by": [
    {
      "type": "Name",
      "classified_as": [
        {
          "id": "http://vocab.getty.edu/aat/300404670",
          "type": "Type",
          "_label": "Primary Name"
        }
      ],
      "content": "Shahnameh folio, 16th century"
    },
    {
      "type": "Identifier",
      "classified_as": [
        {
          "id": "http://vocab.getty.edu/aat/300435704",
          "type": "Type",
          "_label": "System-Assigned Number"
        }
      ],
      "content": "MS-PERS-001"
    }
  ],
  "produced_by": {
    "type": "Production",
    "_label": "Production of Shahnameh folio",
    "carried_out_by": [
      {
        "id": "https://example.org/person/anonymous-scribe",
        "type": "Person",
        "_label": "Anonymous Safavid scribe"
      }
    ],
    "timespan": {
      "type": "TimeSpan",
      "begin_of_the_begin": "1500-01-01T00:00:00Z",
      "end_of_the_end": "1599-12-31T23:59:59Z"
    },
    "took_place_at": [
      {
        "id": "http://vocab.getty.edu/tgn/7007391",
        "type": "Place",
        "_label": "Isfahan"
      }
    ]
  },
  "carries": [
    {
      "id": "https://example.org/text/shahnameh-folio-001-text",
      "type": "LinguisticObject",
      "_label": "Text of Shahnameh folio 001",
      "content": "Transcribed Persian text goes here."
    }
  ]
}
```

```mermaid
flowchart LR
    classDef object stroke:#1f77b4,fill:#e1f5fe,rx:6px,ry:6px
    classDef actor stroke:#ff7f0e,fill:#ffe0cc,rx:6px,ry:6px
    classDef place stroke:#2ca02c,fill:#e8f5e9,rx:6px,ry:6px
    classDef linkedType stroke:#9a6700,stroke-width:3px,fill:#fff3bf,rx:6px,ry:6px
    classDef activity stroke:#9467bd,fill:#f3e5f5,rx:6px,ry:6px
    classDef information stroke:#5b6b8c,fill:#edf1f8,rx:6px,ry:6px
    classDef identifier stroke:#00838f,fill:#e0f7fa,rx:6px,ry:6px
    classDef timespan stroke:#1565c0,fill:#e3f2fd,rx:6px,ry:6px
    classDef literal stroke:#7f7f7f,fill:#f5f5f5,rx:6px,ry:6px

    O1["type: HumanMadeObject<br/>id: https://example.org/object/persian-manuscript-page-001<br/>_label: Folio from the Shahnameh, 16th century"]:::object
    O1 -->|classified_as| T1["type: Type<br/>id: http://vocab.getty.edu/aat/300028051<br/>_label: Book"]:::linkedType
    O1 -->|identified_by| N1["type: Name (inline; no id)"]:::identifier
    N1 -->|classified_as| T2["type: Type<br/>id: http://vocab.getty.edu/aat/300404670<br/>_label: Primary Name"]:::linkedType
    N1 -->|content| NV1["Shahnameh folio, 16th century<br/>literal"]:::literal
    O1 -->|identified_by| I1["type: Identifier (inline; no id)"]:::identifier
    I1 -->|classified_as| T3["type: Type<br/>id: http://vocab.getty.edu/aat/300435704<br/>_label: System-Assigned Number"]:::linkedType
    I1 -->|content| IV1["MS-PERS-001<br/>literal"]:::literal
    O1 -->|produced_by| P1["type: Production (inline; no id)<br/>_label: Production of Shahnameh folio"]:::activity
    P1 -->|carried_out_by| A1["type: Person<br/>id: https://example.org/person/anonymous-scribe<br/>_label: Anonymous Safavid scribe"]:::actor
    P1 -->|timespan| TS1["type: TimeSpan (inline; no id)"]:::timespan
    TS1 -->|begin_of_the_begin| B1["1500-01-01T00:00:00Z<br/>literal"]:::literal
    TS1 -->|end_of_the_end| E1["1599-12-31T23:59:59Z<br/>literal"]:::literal
    P1 -->|took_place_at| PL1["type: Place<br/>id: http://vocab.getty.edu/tgn/7007391<br/>_label: Isfahan"]:::place
    O1 -->|carries| TX1["type: LinguisticObject<br/>id: https://example.org/text/shahnameh-folio-001-text<br/>_label: Text of Shahnameh folio 001"]:::information
    TX1 -->|content| XV1["Transcribed Persian text goes here.<br/>literal"]:::literal
```

Gold nodes are Linked Art `Type` concepts. Each shows the concept's `id` and `_label`. Top-level records have stable `id`, `type`, and `_label` values; nested structures such as `Name`, `Identifier`, `Production`, and `TimeSpan` may be inline and have no `id`. Literal values such as names, identifiers, and time bounds are shown separately from entity nodes.

---

## Side by side: CRM Turtle vs Linked Art JSON-LD

The same core claims can be expressed in Turtle (CRM) and JSON-LD (Linked Art), but the resulting graph structures need not be identical. In this example, the Turtle gives the production and time-span their own IRIs, while the Linked Art record nests them inline; the Linked Art profile also uses its own property patterns.

**Turtle (CRM)** — used in this repository's case studies:

```turtle
@prefix crm: <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix ex: <https://example.org/cidoc_crm_persian_heritage/entity/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

ex:manuscript_001
    a crm:E22_Human-Made_Object ;
    rdfs:label "Folio from the Shahnameh, 16th century"@en ;
    crm:P2_has_type <http://vocab.getty.edu/aat/300028051> ;
    crm:P108i_was_produced_by ex:production_001 .

ex:production_001
    a crm:E12_Production ;
    crm:P14_carried_out_by ex:scribe_001 ;
    crm:P4_has_time-span ex:timespan_001 ;
    crm:P7_took_place_at <http://vocab.getty.edu/tgn/7007391> .

ex:scribe_001
    a crm:E21_Person ;
    rdfs:label "Anonymous Safavid scribe"@en .

ex:timespan_001
    a crm:E52_Time-Span ;
    crm:P82a_begin_of_the_begin "1500-01-01"^^xsd:date ;
    crm:P82b_end_of_the_end "1599-12-31"^^xsd:date .
```

**Linked Art JSON-LD** — an exchange profile you can publish alongside the Turtle:

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/cidoc_crm_persian_heritage/entity/manuscript_001",
  "type": "HumanMadeObject",
  "_label": "Folio from the Shahnameh, 16th century",
  "classified_as": [
    {
      "id": "http://vocab.getty.edu/aat/300028051",
      "type": "Type",
      "_label": "Book"
    }
  ],
  "produced_by": {
    "type": "Production",
    "carried_out_by": [
      {
        "id": "https://example.org/cidoc_crm_persian_heritage/entity/scribe_001",
        "type": "Person",
        "_label": "Anonymous Safavid scribe"
      }
    ],
    "timespan": {
      "type": "TimeSpan",
      "begin_of_the_begin": "1500-01-01",
      "end_of_the_end": "1599-12-31"
    },
    "took_place_at": [
      {
        "id": "http://vocab.getty.edu/tgn/7007391",
        "type": "Place",
        "_label": "Isfahan"
      }
    ]
  }
}
```

```mermaid
flowchart TD
    classDef object stroke:#1f77b4,fill:#e1f5fe,rx:6px,ry:6px
    classDef actor stroke:#ff7f0e,fill:#ffe0cc,rx:6px,ry:6px
    classDef place stroke:#2ca02c,fill:#e8f5e9,rx:6px,ry:6px
    classDef linkedType stroke:#9a6700,stroke-width:3px,fill:#fff3bf,rx:6px,ry:6px
    classDef activity stroke:#9467bd,fill:#f3e5f5,rx:6px,ry:6px
    classDef timespan stroke:#1565c0,fill:#e3f2fd,rx:6px,ry:6px
    classDef literal stroke:#7f7f7f,fill:#f5f5f5,rx:6px,ry:6px

    O2["type: HumanMadeObject<br/>id: https://example.org/cidoc_crm_persian_heritage/entity/manuscript_001<br/>_label: Folio from the Shahnameh, 16th century"]:::object
    O2 -->|classified_as| T2["type: Type<br/>id: http://vocab.getty.edu/aat/300028051<br/>_label: Book"]:::linkedType
    O2 -->|produced_by| P2["type: Production (inline; no id or _label)"]:::activity
    P2 -->|carried_out_by| A2["type: Person<br/>id: https://example.org/cidoc_crm_persian_heritage/entity/scribe_001<br/>_label: Anonymous Safavid scribe"]:::actor
    P2 -->|timespan| TS2["type: TimeSpan (inline; no id or _label)"]:::timespan
    TS2 -->|begin_of_the_begin| B2["1500-01-01<br/>literal"]:::literal
    TS2 -->|end_of_the_end| E2["1599-12-31<br/>literal"]:::literal
    P2 -->|took_place_at| PL2["type: Place<br/>id: http://vocab.getty.edu/tgn/7007391<br/>_label: Isfahan"]:::place
```

Key differences to notice:
- Turtle uses CRM property names (`P108i_was_produced_by`, `P14_carried_out_by`); Linked Art JSON-LD uses plain English names (`produced_by`, `carried_out_by`).
- Turtle separates the time-span into its own node; Linked Art nests it inline under `timespan`.
- Both use the same AAT concept URI for “Book” and the same TGN URI for “Isfahan.”

You keep the Turtle as your research source graph, and generate Linked Art JSON-LD as an exchange view. Conversion is an explicit mapping, not a file-extension change.

---

## The Linked Art API in plain language

The Linked Art API 1.0 is a set of web endpoints that return entity records as JSON-LD. You do not need to build an API to use Linked Art — but if you publish records, conforming to the API makes them discoverable by other systems.

Core endpoints (each returns a JSON-LD record for one entity type):

| Endpoint | Entity type |
|---|---|
| `/person/` | People |
| `/group/` | Organizations and collectives |
| `/physical_object/` | Physical objects |
| `/place/` | Places |
| `/concept/` | Concepts (types, materials, languages) |
| `/event/` | Events and activities |
| `/textual_work/` | Texts and documents |
| `/visual_work/` | Visual works |
| `/set/` | Sets and collections |
| `/digital_object/` | Digital objects |
| `/abstract_work/` | Abstract works |
| `/provenance_activity/` | Provenance activities |

A request like `GET /physical_object/123` returns the Linked Art JSON-LD record for that object, with HAL links to related records and searches. A humanities researcher can browse these records in a web browser without writing code.

---

## Collections, sets, and IIIF collections

Linked Art introduces `Set` for conceptual groupings — an exhibition selection, a set of related people, a set of related concepts. A set is not a physical assemblage: membership does not physically alter its members.

Do not conflate `Set` with other uses of “collection”:

- **CIDOC CRM `E78 Collection`** — a CRM class for a curated or accumulated group of physical items, with CRM semantics.
- **Linked Art `Set`** — a conceptual grouping; membership is expressed with `member_of`.
- **IIIF `Collection`** — a presentation resource for organizing IIIF Manifests; it is not automatically a CRM `E78 Collection` or a Linked Art `Set`.

**Persian heritage example**: you might create a Linked Art `Set` called “Qajar photographic portraits from the Antoin Sevruguin collection.” Each portrait in the set has `member_of` pointing to the set. This set is separate from the IIIF Collection that hosts the photographs' Manifests, and separate from the CRM `E78 Collection` that records the physical acquisition history.

Sets can be ordered (using a sort-value identifier) and can describe prototypical members (“the objects in this set are typically paintings”).

---

## Controlled vocabularies for Persian heritage

Linked Art uses CIDOC CRM concepts together with vocabulary guidance. It treats Getty AAT as an important source but does not require AAT for every concept. Choose the authority that fits the question:

| Need | Candidate authority |
|---|---|
| Object types, materials, techniques | Getty AAT |
| Geographic names and historical places | Getty TGN, Wikidata, LOC |
| People and organizations | ULAN, Wikidata |
| Iconographic and narrative subjects | Iconclass |
| Languages | A language authority |
| Local page types or project concepts | A documented local scheme |

Preserve source wording and local concepts when necessary. Distinguish an exact match from a close match; do not assert an equivalence solely to make a field look complete. If you define a local concept, give it an `equivalent` link to the external authority when a reliable match exists.

**Persian heritage example**: you might define a local concept “Naqqali curtain” for a Persian storyteller's curtain, link it to AAT “curtain” as a close match, and keep the Persian label as the primary name.

---

## Textual documents: a workflow for letters, manuscripts, and telegrams

The Iran 1947 correspondence case study already demonstrates this evidence-first approach in RDF/Turtle. A Linked Art view of the same material would:

1. Preserve the QDL record, IIIF Manifest, Canvas, source labels, and transcription as distinct entities.
2. Distinguish the archival file, a particular telegram, its physical carrier, a Canvas showing it, and the transcription text.
3. Extract only supported statements: a statement in the telegram may support a reported activity, participant, or time-span. Link the interpretation back to the source document.
4. Record uncertainty honestly: do not invent a permitting authority or location where the source text supplies neither.
5. Add controlled links and review: reconcile names, places, and document types to suitable authority terms only when evidence supports the match.

Here is a minimal Linked Art record for a telegram:

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/object/telegram-561",
  "type": "HumanMadeObject",
  "_label": "Telegram No. 561",
  "classified_as": [
    {
      "id": "https://example.org/concept/telegram",
      "type": "Type",
      "_label": "Telegram"
    }
  ],
  "carries": [
    {
      "id": "https://example.org/text/telegram-561-transcription",
      "type": "LinguisticObject",
      "_label": "Transcription of Telegram No. 561",
      "content": "Transcribed telegram text goes here."
    }
  ],
  "produced_by": {
    "type": "Production",
    "carried_out_by": [
      {
        "id": "https://example.org/person/rougetel",
        "type": "Person",
        "_label": "John Le Rougetel"
      }
    ]
  }
}
```

```mermaid
flowchart TD
    classDef object stroke:#1f77b4,fill:#e1f5fe,rx:6px,ry:6px
    classDef actor stroke:#ff7f0e,fill:#ffe0cc,rx:6px,ry:6px
    classDef linkedType stroke:#9a6700,stroke-width:3px,fill:#fff3bf,rx:6px,ry:6px
    classDef activity stroke:#9467bd,fill:#f3e5f5,rx:6px,ry:6px
    classDef information stroke:#5b6b8c,fill:#edf1f8,rx:6px,ry:6px
    classDef literal stroke:#7f7f7f,fill:#f5f5f5,rx:6px,ry:6px

    O3["type: HumanMadeObject<br/>id: https://example.org/object/telegram-561<br/>_label: Telegram No. 561"]:::object
    O3 -->|classified_as| T4["type: Type<br/>id: https://example.org/concept/telegram<br/>_label: Telegram"]:::linkedType
    O3 -->|carries| TX2["type: LinguisticObject<br/>id: https://example.org/text/telegram-561-transcription<br/>_label: Transcription of Telegram No. 561"]:::information
    TX2 -->|content| C1["Transcribed telegram text goes here.<br/>literal"]:::literal
    O3 -->|produced_by| P3["type: Production (inline; no id or _label)"]:::activity
    P3 -->|carried_out_by| A3["type: Person<br/>id: https://example.org/person/rougetel<br/>_label: John Le Rougetel"]:::actor
```

Gold nodes are Linked Art `Type` concepts, with their local concept `id` and `_label` visible. This example uses a local Telegram type rather than mislabelling the AAT Book concept as Telegram. The carrier and transcription are separate in this illustrative record; for the Iran case study, use `HumanMadeObject` for a physical carrier only when it is in scope, and keep the QDL Canvas as a `DigitalObject`.

---

## Step-by-step: moving from CRM/Turtle to Linked Art

If you have a CRM/Turtle graph and want to publish a Linked Art view:

1. **Identify the entities to expose.** Choose a small, complete set — one manuscript, one photograph, one telegram — rather than attempting your whole graph at once.
2. **Give each entity a stable URI.** Use a namespace you control (replace `example.org` before publication).
3. **Classify each entity.** Link to AAT, TGN, Wikidata, or Iconclass concepts where a reliable match exists; keep local labels in Persian.
4. **Record names and identifiers.** Use `identified_by` with `Name` and `Identifier` subtypes.
5. **Describe relationships.** Use `produced_by`, `carried_out_by`, `took_place_at`, `carries`, `member_of`, etc.
6. **Serialize as JSON-LD.** Add the `@context` pointing to `https://linked.art/ns/v1/linked-art.json`.
7. **Document what was mapped and what was omitted.** Note which source statements made it into the Linked Art record and which were left out, and why.
8. **Validate.** Check the output against the Linked Art model documentation and, if you implement an API, the JSON Schemas.

---

## Further reading

- [Linked Art Model 1.0](https://linked.art/model/) — the full conceptual model
- [Linked Art API 1.0](https://linked.art/api/1.0/) — the web API conventions
- [Textual Documents](https://linked.art/model/document/) — letters, manuscripts, telegrams
- [Collections and Sets](https://linked.art/model/collection/) — groupings and collections
- [People and Organizations](https://linked.art/model/actor/) — persons and groups
- [Places](https://linked.art/model/place/) — spatial entities
- [Concepts](https://linked.art/model/concept/) — types, materials, languages
- [Events](https://linked.art/model/event/) — temporal entities
- [Linked Art specification and examples repository](https://github.com/linked-art/linked.art) — source and examples
- [JSON-LD 1.1 specification](https://www.w3.org/TR/json-ld11/) — the serialization format

---

Practical Linked Art examples for Persian heritage — including a manuscript, a seal, a place, and a person — are available in the `linked-art/examples/` directory. Each includes JSON-LD alongside notes on the CRM mapping decisions.
