# Linked Art examples for Persian heritage

This directory contains illustrative Linked Art JSON-LD records for Persian cultural-heritage resources. Each example is a teaching sketch that follows the Linked Art Model 1.0 patterns described in [chapter 07](../../learning-path/07-linked-art-rdf-crm-jsonld.md).

These examples use the provisional `example.org` namespace. Replace it with a project-controlled namespace before publication.

Start with the [Persian Linked Art model index](model/README.md) to find topics and examples. [How to read the guides](model/how-to-read.md) explains the intended audience, reading paths, and JSON-LD/Mermaid conventions. The progressive [Basic Patterns through Persian art examples](model/basic_pattern.md) guide develops a Hafiz Folio record step by step.

## Files

| File | Entity type | What it models |
|---|---|---|
| `01-persian-manuscript-page.jsonld` | `HumanMadeObject` | A Safavid-era Shahnameh folio |
| `02-persian-seal-impression.jsonld` | `HumanMadeObject` | A candidate seal impression on a manuscript leaf |
| `03-person-sven-hedin.jsonld` | `Person` | The explorer Sven Hedin |
| `04-place-tabas.jsonld` | `Place` | Tabas, South Khorasan, Iran |
| `05-telegram-561.jsonld` | `HumanMadeObject` + `LinguisticObject` | A 1947 telegram and its transcription |
| `06-qajar-photograph-set.jsonld` | `Set` | A conceptual grouping of Qajar photographs |

## How to read these examples

Each JSON-LD record uses the Linked Art context:

```json
"@context": "https://linked.art/ns/v1/linked-art.json"
```

Key patterns you will see:

- `id` — a stable web address for the record
- `type` — the class (`HumanMadeObject`, `Person`, `Place`, `LinguisticObject`, `Set`, `Activity`, etc.)
- `_label` — a human-readable name
- `classified_as` — a type or category concept (often an AAT concept)
- `identified_by` — names and identifiers
- `produced_by`, `carried_out_by`, `took_place_at` — relationships to events, actors, and places
- `carries` — links a physical or digital carrier to the content it bears
- `member_of` — links an entity to a conceptual set
- `equivalent` — links a local concept or entity to an external authority (AAT, TGN, Wikidata, ULAN)

These examples are deliberately small and complete. They demonstrate one entity at a time rather than attempting an entire catalogue. Each record can stand alone and be published through a Linked Art-compatible API.

## Example diagrams

Each diagram below shows the entities and relationships in the corresponding JSON-LD file. Read an arrow as “points to” or “is related to”; the label on the arrow names the Linked Art property.

### Example 01 — Persian manuscript page (HumanMadeObject)

```mermaid
flowchart TD
    classDef object stroke:#1f77b4,fill:#e1f5fe,rx:6px,ry:6px
    classDef actor stroke:#ff7f0e,fill:#ffe0cc,rx:6px,ry:6px
    classDef place stroke:#2ca02c,fill:#e8f5e9,rx:6px,ry:6px
    classDef type stroke:#d62728,fill:#ffebee,rx:6px,ry:6px
    classDef infoobj stroke:#9467bd,fill:#f3e5f5,rx:6px,ry:6px
    classDef literal stroke:#7f7f7f,fill:#f5f5f5,rx:6px,ry:6px

    O1["Shahnameh folio 001<br/>HumanMadeObject"]:::object
    O1 -->|classified_as| T1["Book<br/>Type"]:::type
    O1 -->|identified_by| N1["Primary Name<br/>Literal"]:::literal
    O1 -->|identified_by| I1["System-Assigned Number<br/>MS-PERS-001"]:::literal
    O1 -->|identified_by| I2["Shelfmark<br/>Persian MS 42, folio 17r"]:::literal
    O1 -->|produced_by| P1["Production of folio<br/>Production"]:::infoobj
    P1 -->|carried_out_by| A1["Anonymous Safavid scribe<br/>Person"]:::actor
    P1 -->|timespan| TS1["1500–1599<br/>TimeSpan"]:::literal
    P1 -->|took_place_at| PL1["Isfahan<br/>Place"]:::place
    O1 -->|carries| TX1["Text of folio<br/>LinguisticObject"]:::infoobj
    TX1 -->|language| L1["Persian<br/>Language"]:::type
    O1 -->|current_location| PL2["Example Library<br/>Place"]:::place
```

### Example 02 — Persian seal impression (HumanMadeObject)

```mermaid
flowchart TD
    classDef object stroke:#1f77b4,fill:#e1f5fe,rx:6px,ry:6px
    classDef actor stroke:#ff7f0e,fill:#ffe0cc,rx:6px,ry:6px
    classDef infoobj stroke:#9467bd,fill:#f3e5f5,rx:6px,ry:6px
    classDef literal stroke:#7f7f7f,fill:#f5f5f5,rx:6px,ry:6px
    classDef type stroke:#d62728,fill:#ffebee,rx:6px,ry:6px

    O2["Seal impression yekmu1281<br/>HumanMadeObject"]:::object
    O2 -->|classified_as| T2["Seal (object)<br/>Type"]:::type
    O2 -->|classified_as| T3["Circular<br/>Type"]:::type
    O2 -->|identified_by| N2["Primary Name<br/>Literal"]:::literal
    O2 -->|identified_by| I3["System-Assigned Number<br/>yekmu1281"]:::literal
    O2 -->|produced_by| P2["Application of seal<br/>Production"]:::infoobj
    P2 -->|carried_out_by| A2["Seal owner<br/>Person"]:::actor
    P2 -->|timespan| TS2["1900–1930<br/>TimeSpan"]:::literal
    O2 -->|referred_to_by| D1["Description<br/>LinguisticObject"]:::infoobj
    O2 -->|equivalent| DO1["TÜYEK Manifest yekmu1281<br/>DigitalObject"]:::object
```

### Example 03 — Sven Hedin (Person)

```mermaid
flowchart TD
    classDef actor stroke:#ff7f0e,fill:#ffe0cc,rx:6px,ry:6px
    classDef event stroke:#bcbd22,fill:#fff9c4,rx:6px,ry:6px
    classDef place stroke:#2ca02c,fill:#e8f5e9,rx:6px,ry:6px
    classDef object stroke:#1f77b4,fill:#e1f5fe,rx:6px,ry:6px
    classDef literal stroke:#7f7f7f,fill:#f5f5f5,rx:6px,ry:6px

    A3["Sven Hedin<br/>Person"]:::actor
    A3 -->|identified_by| N3["Primary Name<br/>Literal"]:::literal
    A3 -->|identified_by| I4["System-Assigned Number<br/>Q154759"]:::literal
    A3 -->|equivalent| WD["Wikidata Q154759<br/>Person"]:::object
    A3 -->|born| B1["Birth<br/>Event"]:::event
    B1 -->|timespan| TS3["1865-02-19<br/>TimeSpan"]:::literal
    A3 -->|died| D2["Death<br/>Event"]:::event
    D2 -->|timespan| TS4["1952-11-26<br/>TimeSpan"]:::literal
    D2 -->|took_place_at| PL3["Stockholm<br/>Place"]:::place
    A3 -->|carried_out| ACT1["Professional Activities<br/>Activity"]:::event
    ACT1 -->|classified_as| T4["Explorer<br/>Type"]:::type
    ACT1 -->|timespan| TS5["1886–1916<br/>TimeSpan"]:::literal
    A3 -->|referred_to_by| D3["Description<br/>LinguisticObject"]:::object
```

### Example 04 — Tabas, Iran (Place)

```mermaid
flowchart TD
    classDef place stroke:#2ca02c,fill:#e8f5e9,rx:6px,ry:6px
    classDef object stroke:#1f77b4,fill:#e1f5fe,rx:6px,ry:6px
    classDef type stroke:#d62728,fill:#ffebee,rx:6px,ry:6px
    classDef literal stroke:#7f7f7f,fill:#f5f5f5,rx:6px,ry:6px
    classDef infoobj stroke:#9467bd,fill:#f3e5f5,rx:6px,ry:6px

    PL4["Tabas, South Khorasan<br/>Place"]:::place
    PL4 -->|classified_as| T5["City<br/>Type"]:::type
    PL4 -->|identified_by| N4["Primary Name<br/>Literal"]:::literal
    PL4 -->|part_of| PL5["South Khorasan province<br/>Place"]:::place
    PL4 -->|equivalent| TGN["TGN 8904423<br/>Place"]:::object
    PL4 -->|equivalent| LOC["LOC n90725425<br/>Place"]:::object
    PL4 -->|referred_to_by| D4["Description<br/>LinguisticObject"]:::infoobj
```

### Example 05 — Telegram No. 561 (HumanMadeObject + LinguisticObject)

```mermaid
flowchart TD
    classDef object stroke:#1f77b4,fill:#e1f5fe,rx:6px,ry:6px
    classDef actor stroke:#ff7f0e,fill:#ffe0cc,rx:6px,ry:6px
    classDef infoobj stroke:#9467bd,fill:#f3e5f5,rx:6px,ry:6px
    classDef event stroke:#bcbd22,fill:#fff9c4,rx:6px,ry:6px
    classDef type stroke:#d62728,fill:#ffebee,rx:6px,ry:6px
    classDef literal stroke:#7f7f7f,fill:#f5f5f5,rx:6px,ry:6px

    O5["Telegram No. 561<br/>HumanMadeObject"]:::object
    O5 -->|classified_as| T6["Telegram<br/>Type"]:::type
    O5 -->|identified_by| N5["Primary Name<br/>Literal"]:::literal
    O5 -->|identified_by| I5["System-Assigned Number<br/>561"]:::literal
    O5 -->|carries| TX2["Transcription<br/>LinguisticObject"]:::infoobj
    TX2 -->|content| C1["OCR text<br/>Literal"]:::literal
    TX2 -->|language| L2["English<br/>Language"]:::type
    O5 -->|produced_by| P3["Dispatch of telegram<br/>Production"]:::infoobj
    P3 -->|carried_out_by| A4["John Le Rougetel<br/>Person"]:::actor
    O5 -->|about| EV1["Reported permission<br/>to leave prison"]:::event
    EV1 -->|timespan| TS6["18 March 1947<br/>TimeSpan"]:::literal
    O5 -->|referred_to_by| D5["Description<br/>LinguisticObject"]:::infoobj
```

### Example 06 — Qajar photograph set (Set)

```mermaid
flowchart TD
    classDef set stroke:#8c564b,fill:#d7c3c3,rx:6px,ry:6px
    classDef object stroke:#1f77b4,fill:#e1f5fe,rx:6px,ry:6px
    classDef actor stroke:#ff7f0e,fill:#ffe0cc,rx:6px,ry:6px
    classDef type stroke:#d62728,fill:#ffebee,rx:6px,ry:6px
    classDef infoobj stroke:#9467bd,fill:#f3e5f5,rx:6px,ry:6px
    classDef event stroke:#bcbd22,fill:#fff9c4,rx:6px,ry:6px
    classDef literal stroke:#7f7f7f,fill:#f5f5f5,rx:6px,ry:6px

    S1["Qajar photographic portraits<br/>Set"]:::set
    S1 -->|classified_as| T7["Collection<br/>Type"]:::type
    S1 -->|identified_by| N6["Primary Name<br/>Literal"]:::literal
    S1 -->|created_by| CR1["Creation of set<br/>Creation"]:::event
    CR1 -->|timespan| TS7["2026<br/>TimeSpan"]:::literal
    S1 -->|members_exemplified_by| ME1["Example member<br/>HumanMadeObject"]:::object
    ME1 -->|classified_as| T8["Painting<br/>Type"]:::type
    ME1 -->|produced_by| P4["Production<br/>Production"]:::infoobj
    P4 -->|carried_out_by| A5["Antoin Sevruguin<br/>Person"]:::actor
    S1 -->|referred_to_by| D6["Description<br/>LinguisticObject"]:::infoobj
```

## CRM mapping notes

For each example, the notes at the bottom of the JSON-LD file explain:

- Which CRM classes and properties the Linked Art record corresponds to
- Which external authority concepts are used (AAT, TGN, Wikidata, etc.)
- What was intentionally left out or marked as uncertain
- What would need to be verified before publication

These notes help humanities practitioners review the modelling decisions without needing to read RDF or Turtle.
