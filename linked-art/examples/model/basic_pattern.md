# Linked Art, built step by step: Hafiz Folio

This guide adapts the [Linked Art Basic Patterns](https://linked.art/model/base/) documentation into one expanding Persian-art case study. The first stages progressively enrich the same physical-object record; later stages expand its text, creator, place, and digital representation. The JSON-LD and Mermaid diagram beside each other describe the same data. Diagrams omit only the document-level `@context`.

The supplied title is **Hafiz Folio**: a painting on a manuscript page. The physical page is modeled as a `HumanMadeObject`; its visual content and the verse it carries are separate conceptual entities. The same provisional object URI is reused in stages 1–5 to show a record being enriched, not to suggest five different objects.

![](https://iiif.archive.org/image/iiif/3/sultan-muhammad-005%2FSultan_Muhammad_005.jpg/full/569,/0/default.jpg)

Identifiers under `https://example.org/` and values explicitly marked illustrative are placeholders. The object attribution to Sultan Muhammad and the association of the Persian couplet with a particular poem need confirmation from collection evidence. Wikidata [Q6712884](https://www.wikidata.org/entity/Q6712884) identifies Sultan Muhammad, the miniaturist, not the painting.

From stage 6 onward, each snippet describes a linked record or a focused addition to the stage-5 physical-object record; it is not a replacement, abbreviated version of that record.

## Build the physical-object record

### 1. Start with the core properties

Each core entity has an `id`, one Linked Art `type`, and a human-readable `_label`.

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/object/hafiz-folio",
  "type": "HumanMadeObject",
  "_label": "Hafiz Folio"
}
```

```mermaid
flowchart LR
    classDef entity fill:#dff3ff,stroke:#246
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    O["Physical page record"]:::entity
    O -->|type| OT["HumanMadeObject"]:::jsonType
    O -->|id| OID["https://example.org/object/hafiz-folio"]:::id
    O -->|_label| OL["Hafiz Folio"]:::literal
```

### 2. Add the artwork and folio classifications

`type` is the Linked Art class; `classified_as` adds controlled-vocabulary concepts. Getty AAT `300189604` has the preferred label “folios (leaves)” and describes leaves of a book or manuscript. The same page is also classified as a miniature painting. The type-of-type classification on the miniature concept follows Linked Art's basic pattern.

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/object/hafiz-folio",
  "type": "HumanMadeObject",
  "_label": "Hafiz Folio",
  "classified_as": [
    {
      "id": "http://vocab.getty.edu/aat/300133025",
      "type": "Type",
      "_label": "Artwork"
    },
    {
      "id": "http://vocab.getty.edu/aat/300033936",
      "type": "Type",
      "_label": "miniatures (paintings)",
      "classified_as": [
        {
          "id": "http://vocab.getty.edu/aat/300435443",
          "type": "Type",
          "_label": "object/work type"
        }
      ]
    },
    {
      "id": "http://vocab.getty.edu/aat/300189604",
      "type": "Type",
      "_label": "folios (leaves)"
    }
  ]
}
```

```mermaid
flowchart LR
    classDef entity fill:#dff3ff,stroke:#246
    classDef vocab fill:#ffe0b2,stroke:#c50
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    O["Physical page record"]:::entity
    O -->|type| OT["HumanMadeObject"]:::jsonType
    O -->|id| OID["https://example.org/object/hafiz-folio"]:::id
    O -->|_label| OL["Hafiz Folio"]:::literal
    O -->|classified_as| A["Artwork concept"]:::vocab
    A -->|id| AID["http://vocab.getty.edu/aat/300133025"]:::id
    A -->|type| AT["Type"]:::jsonType
    A -->|_label| AL["Artwork"]:::literal
    O -->|classified_as| M["Miniature-painting concept"]:::vocab
    M -->|id| MID["http://vocab.getty.edu/aat/300033936"]:::id
    M -->|type| MT["Type"]:::jsonType
    M -->|_label| ML["miniatures (paintings)"]:::literal
    M -->|classified_as| MW["Object/work type concept"]:::vocab
    MW -->|id| MWID["http://vocab.getty.edu/aat/300435443"]:::id
    MW -->|type| MWT["Type"]:::jsonType
    MW -->|_label| MWL["object/work type"]:::literal
    O -->|classified_as| F["Folio concept"]:::vocab
    F -->|id| FID["http://vocab.getty.edu/aat/300189604"]:::id
    F -->|type| FT["Type"]:::jsonType
    F -->|_label| FL["folios (leaves)"]:::literal
```

### 3. Add end-user names

Names are modeled with `identified_by` rather than relying on `_label`. The Persian wording here is a working translation of the supplied English title, not a verified historical title.

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/object/hafiz-folio",
  "type": "HumanMadeObject",
  "_label": "Hafiz Folio",
  "classified_as": [
    {
      "id": "http://vocab.getty.edu/aat/300133025",
      "type": "Type",
      "_label": "Artwork"
    },
    {
      "id": "http://vocab.getty.edu/aat/300033936",
      "type": "Type",
      "_label": "miniatures (paintings)",
      "classified_as": [
        {
          "id": "http://vocab.getty.edu/aat/300435443",
          "type": "Type",
          "_label": "object/work type"
        }
      ]
    },
    {
      "id": "http://vocab.getty.edu/aat/300189604",
      "type": "Type",
      "_label": "folios (leaves)"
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
      "content": "Hafiz Folio",
      "language": [
        {
          "id": "http://vocab.getty.edu/aat/300388277",
          "type": "Language",
          "_label": "English",
          "notation": "en"
        }
      ]
    },
    {
      "type": "Name",
      "classified_as": [
        {
          "id": "http://vocab.getty.edu/aat/300404670",
          "type": "Type",
          "_label": "Primary Name"
        }
      ],
      "content": "برگی از ديوان مصور حافظ",
      "language": [
        {
          "id": "http://vocab.getty.edu/aat/300388366",
          "type": "Language",
          "_label": "Persian",
          "notation": "fa"
        }
      ]
    }
  ]
}
```

```mermaid
flowchart LR
    classDef entity fill:#dff3ff,stroke:#246
    classDef vocab fill:#ffe0b2,stroke:#c50
    classDef name fill:#fff3cd,stroke:#a70
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    O["Physical page record"]:::entity
    O -->|type| OT["HumanMadeObject"]:::jsonType
    O -->|id| OID["https://example.org/object/hafiz-folio"]:::id
    O -->|_label| OL["Hafiz Folio"]:::literal
    O -->|classified_as| A["Artwork concept"]:::vocab
    A -->|id| AID["http://vocab.getty.edu/aat/300133025"]:::id
    A -->|type| AT["Type"]:::jsonType
    A -->|_label| AL["Artwork"]:::literal
    O -->|classified_as| M["Miniature-painting concept"]:::vocab
    M -->|id| MID["http://vocab.getty.edu/aat/300033936"]:::id
    M -->|type| MT["Type"]:::jsonType
    M -->|_label| ML["miniatures (paintings)"]:::literal
    M -->|classified_as| MW["Object/work type concept"]:::vocab
    MW -->|id| MWID["http://vocab.getty.edu/aat/300435443"]:::id
    MW -->|type| MWT["Type"]:::jsonType
    MW -->|_label| MWL["object/work type"]:::literal
    O -->|classified_as| F["Folio concept"]:::vocab
    F -->|id| FID["http://vocab.getty.edu/aat/300189604"]:::id
    F -->|type| FT["Type"]:::jsonType
    F -->|_label| FL["folios (leaves)"]:::literal
    O -->|identified_by| N1["English name"]:::name
    N1 -->|type| N1T["Name"]:::jsonType
    N1 -->|classified_as| PN["Primary Name concept"]:::vocab
    PN -->|id| PNID["http://vocab.getty.edu/aat/300404670"]:::id
    PN -->|type| PNT["Type"]:::jsonType
    PN -->|_label| PNL["Primary Name"]:::literal
    N1 -->|content| N1C["Hafiz Folio"]:::literal
    N1 -->|language| EN["English language"]:::vocab
    EN -->|id| ENID["http://vocab.getty.edu/aat/300388277"]:::id
    EN -->|type| ENT["Language"]:::jsonType
    EN -->|_label| ENL["English"]:::literal
    EN -->|notation| ENN["en"]:::literal
    O -->|identified_by| N2["Persian name"]:::name
    N2 -->|type| N2T["Name"]:::jsonType
    N2 -->|classified_as| PN2["Primary Name concept"]:::vocab
    PN2 -->|id| PN2ID["http://vocab.getty.edu/aat/300404670"]:::id
    PN2 -->|type| PN2T["Type"]:::jsonType
    PN2 -->|_label| PN2L["Primary Name"]:::literal
    N2 -->|content| N2C["برگی از ديوان مصور حافظ"]:::literal
    N2 -->|language| FA["Persian language"]:::vocab
    FA -->|id| FAID["http://vocab.getty.edu/aat/300388366"]:::id
    FA -->|type| FAT["Language"]:::jsonType
    FA -->|_label| FAL["Persian"]:::literal
    FA -->|notation| FAN["fa"]:::literal
```

### 4. Add a local identifier and the manuscript relationship

The accession-like value below is an example local identifier, not a real shelfmark. `part_of` records the physical relationship between the folio and its manuscript; the manuscript's local URI and title remain placeholders.

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/object/hafiz-folio",
  "type": "HumanMadeObject",
  "_label": "Hafiz Folio",
  "classified_as": [
    {
      "id": "http://vocab.getty.edu/aat/300133025",
      "type": "Type",
      "_label": "Artwork"
    },
    {
      "id": "http://vocab.getty.edu/aat/300033936",
      "type": "Type",
      "_label": "miniatures (paintings)",
      "classified_as": [
        {
          "id": "http://vocab.getty.edu/aat/300435443",
          "type": "Type",
          "_label": "object/work type"
        }
      ]
    },
    {
      "id": "http://vocab.getty.edu/aat/300189604",
      "type": "Type",
      "_label": "folios (leaves)"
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
      "content": "Hafiz Folio",
      "language": [
        {
          "id": "http://vocab.getty.edu/aat/300388277",
          "type": "Language",
          "_label": "English",
          "notation": "en"
        }
      ]
    },
    {
      "type": "Name",
      "classified_as": [
        {
          "id": "http://vocab.getty.edu/aat/300404670",
          "type": "Type",
          "_label": "Primary Name"
        }
      ],
      "content": "برگی از ديوان مصور حافظ",
      "language": [
        {
          "id": "http://vocab.getty.edu/aat/300388366",
          "type": "Language",
          "_label": "Persian",
          "notation": "fa"
        }
      ]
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
      "content": "EXAMPLE-FOLIO-001"
    }
  ],
  "part_of": [
    {
      "id": "https://example.org/object/hafiz-manuscript",
      "type": "HumanMadeObject",
      "_label": "Manuscript containing Hafiz Folio (title to confirm)"
    }
  ]
}
```

```mermaid
flowchart LR
    classDef entity fill:#dff3ff,stroke:#246
    classDef vocab fill:#ffe0b2,stroke:#c50
    classDef name fill:#fff3cd,stroke:#a70
    classDef info fill:#f3e5f5,stroke:#639
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    O["Physical page record"]:::entity
    O -->|type| OT["HumanMadeObject"]:::jsonType
    O -->|id| OID["https://example.org/object/hafiz-folio"]:::id
    O -->|_label| OL["Hafiz Folio"]:::literal
    O -->|classified_as| A["Artwork concept"]:::vocab
    A -->|id| AID["http://vocab.getty.edu/aat/300133025"]:::id
    A -->|type| AT["Type"]:::jsonType
    A -->|_label| AL["Artwork"]:::literal
    O -->|classified_as| M["Miniature-painting concept"]:::vocab
    M -->|id| MID["http://vocab.getty.edu/aat/300033936"]:::id
    M -->|type| MT["Type"]:::jsonType
    M -->|_label| ML["miniatures (paintings)"]:::literal
    M -->|classified_as| MW["Object/work type concept"]:::vocab
    MW -->|id| MWID["http://vocab.getty.edu/aat/300435443"]:::id
    MW -->|type| MWT["Type"]:::jsonType
    MW -->|_label| MWL["object/work type"]:::literal
    O -->|classified_as| F["Folio concept"]:::vocab
    F -->|id| FID["http://vocab.getty.edu/aat/300189604"]:::id
    F -->|type| FT["Type"]:::jsonType
    F -->|_label| FL["folios (leaves)"]:::literal
    O -->|identified_by| N1["English name"]:::name
    N1 -->|type| N1T["Name"]:::jsonType
    N1 -->|classified_as| PN["Primary Name concept"]:::vocab
    PN -->|id| PNID["http://vocab.getty.edu/aat/300404670"]:::id
    PN -->|type| PNT["Type"]:::jsonType
    PN -->|_label| PNL["Primary Name"]:::literal
    N1 -->|content| N1C["Hafiz Folio"]:::literal
    N1 -->|language| EN["English language"]:::vocab
    EN -->|id| ENID["http://vocab.getty.edu/aat/300388277"]:::id
    EN -->|type| ENT["Language"]:::jsonType
    EN -->|_label| ENL["English"]:::literal
    EN -->|notation| ENN["en"]:::literal
    O -->|identified_by| N2["Persian name"]:::name
    N2 -->|type| N2T["Name"]:::jsonType
    N2 -->|classified_as| PN2["Primary Name concept"]:::vocab
    PN2 -->|id| PN2ID["http://vocab.getty.edu/aat/300404670"]:::id
    PN2 -->|type| PN2T["Type"]:::jsonType
    PN2 -->|_label| PN2L["Primary Name"]:::literal
    N2 -->|content| N2C["برگی از ديوان مصور حافظ"]:::literal
    N2 -->|language| FA["Persian language"]:::vocab
    FA -->|id| FAID["http://vocab.getty.edu/aat/300388366"]:::id
    FA -->|type| FAT["Language"]:::jsonType
    FA -->|_label| FAL["Persian"]:::literal
    FA -->|notation| FAN["fa"]:::literal
    O -->|identified_by| I["Example local identifier"]:::info
    I -->|type| IT["Identifier"]:::jsonType
    I -->|classified_as| SN["System-Assigned Number concept"]:::vocab
    SN -->|id| SNID["http://vocab.getty.edu/aat/300435704"]:::id
    SN -->|type| SNT["Type"]:::jsonType
    SN -->|_label| SNL["System-Assigned Number"]:::literal
    I -->|content| IC["EXAMPLE-FOLIO-001"]:::literal
    O -->|part_of| MS["Parent manuscript"]:::entity
    MS -->|id| MSID["https://example.org/object/hafiz-manuscript"]:::id
    MS -->|type| MST["HumanMadeObject"]:::jsonType
    MS -->|_label| MSL["Manuscript containing Hafiz Folio (title to confirm)"]:::literal
```

### 5. Add materials, dimensions, and related content

The folio is made of gouache, ink, and paper, using the Getty AAT concepts and the related Wikidata records supplied for this example. The supplied dimensions are modeled as width 22.5 cm and height 35 cm. Do not use the IIIF canvas pixel dimensions as physical measurements. The folio also `shows` a conceptual `VisualItem` and `carries` a `LinguisticObject`; the visual image and text are not the physical page itself.

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/object/hafiz-folio",
  "type": "HumanMadeObject",
  "_label": "Hafiz Folio",
  "classified_as": [
    {
      "id": "http://vocab.getty.edu/aat/300133025",
      "type": "Type",
      "_label": "Artwork"
    },
    {
      "id": "http://vocab.getty.edu/aat/300033936",
      "type": "Type",
      "_label": "miniatures (paintings)",
      "classified_as": [
        {
          "id": "http://vocab.getty.edu/aat/300435443",
          "type": "Type",
          "_label": "object/work type"
        }
      ]
    },
    {
      "id": "http://vocab.getty.edu/aat/300189604",
      "type": "Type",
      "_label": "folios (leaves)"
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
      "content": "Hafiz Folio",
      "language": [
        {
          "id": "http://vocab.getty.edu/aat/300388277",
          "type": "Language",
          "_label": "English",
          "notation": "en"
        }
      ]
    },
    {
      "type": "Name",
      "classified_as": [
        {
          "id": "http://vocab.getty.edu/aat/300404670",
          "type": "Type",
          "_label": "Primary Name"
        }
      ],
      "content": "برگی از ديوان مصور حافظ",
      "language": [
        {
          "id": "http://vocab.getty.edu/aat/300388366",
          "type": "Language",
          "_label": "Persian",
          "notation": "fa"
        }
      ]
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
      "content": "EXAMPLE-FOLIO-001"
    }
  ],
  "part_of": [
    {
      "id": "https://example.org/object/hafiz-manuscript",
      "type": "HumanMadeObject",
      "_label": "Manuscript containing Hafiz Folio (title to confirm)"
    }
  ],
  "made_of": [
    {
      "id": "http://vocab.getty.edu/aat/300070114",
      "type": "Material",
      "_label": "gouache (paint) / opaque watercolor",
      "equivalent": [
        {
          "id": "https://www.wikidata.org/entity/Q163868",
          "type": "Material",
          "_label": "Gouache"
        }
      ]
    },
    {
      "id": "http://vocab.getty.edu/aat/300015012",
      "type": "Material",
      "_label": "ink",
      "equivalent": [
        {
          "id": "https://www.wikidata.org/entity/Q127418",
          "type": "Material",
          "_label": "Ink"
        }
      ]
    },
    {
      "id": "http://vocab.getty.edu/aat/300014109",
      "type": "Material",
      "_label": "paper",
      "equivalent": [
        {
          "id": "https://www.wikidata.org/entity/Q11472",
          "type": "Material",
          "_label": "Paper"
        }
      ]
    }
  ],
  "dimension": [
    {
      "type": "Dimension",
      "classified_as": [
        {
          "id": "http://vocab.getty.edu/aat/300055647",
          "type": "Type",
          "_label": "Width"
        }
      ],
      "value": 22.5,
      "unit": {
        "id": "http://vocab.getty.edu/aat/300379098",
        "type": "MeasurementUnit",
        "_label": "centimeters"
      }
    },
    {
      "type": "Dimension",
      "classified_as": [
        {
          "id": "http://vocab.getty.edu/aat/300055644",
          "type": "Type",
          "_label": "Height"
        }
      ],
      "value": 35,
      "unit": {
        "id": "http://vocab.getty.edu/aat/300379098",
        "type": "MeasurementUnit",
        "_label": "centimeters"
      }
    }
  ],
  "shows": [
    {
      "id": "https://example.org/visual/hafiz-folio",
      "type": "VisualItem",
      "_label": "Visual content of Hafiz Folio"
    }
  ],
  "carries": [
    {
      "id": "https://example.org/text/hafiz-folio-excerpt",
      "type": "LinguisticObject",
      "_label": "Verse excerpt carried by Hafiz Folio"
    }
  ]
}
```

```mermaid
flowchart LR
    classDef entity fill:#dff3ff,stroke:#246
    classDef vocab fill:#ffe0b2,stroke:#c50
    classDef name fill:#fff3cd,stroke:#a70
    classDef info fill:#f3e5f5,stroke:#639
    classDef visual fill:#eaddf5,stroke:#639
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    O["Physical page record"]:::entity
    O -->|type| OT["HumanMadeObject"]:::jsonType
    O -->|id| OID["https://example.org/object/hafiz-folio"]:::id
    O -->|_label| OL["Hafiz Folio"]:::literal
    O -->|classified_as| A["Artwork concept"]:::vocab
    A -->|id| AID["http://vocab.getty.edu/aat/300133025"]:::id
    A -->|type| AT["Type"]:::jsonType
    A -->|_label| AL["Artwork"]:::literal
    O -->|classified_as| M["Miniature-painting concept"]:::vocab
    M -->|id| MID["http://vocab.getty.edu/aat/300033936"]:::id
    M -->|type| MT["Type"]:::jsonType
    M -->|_label| ML["miniatures (paintings)"]:::literal
    M -->|classified_as| MW["Object/work type concept"]:::vocab
    MW -->|id| MWID["http://vocab.getty.edu/aat/300435443"]:::id
    MW -->|type| MWT["Type"]:::jsonType
    MW -->|_label| MWL["object/work type"]:::literal
    O -->|classified_as| F["Folio concept"]:::vocab
    F -->|id| FID["http://vocab.getty.edu/aat/300189604"]:::id
    F -->|type| FT["Type"]:::jsonType
    F -->|_label| FL["folios (leaves)"]:::literal
    O -->|identified_by| N1["English name"]:::name
    N1 -->|type| N1T["Name"]:::jsonType
    N1 -->|classified_as| PN["Primary Name concept"]:::vocab
    PN -->|id| PNID["http://vocab.getty.edu/aat/300404670"]:::id
    PN -->|type| PNT["Type"]:::jsonType
    PN -->|_label| PNL["Primary Name"]:::literal
    N1 -->|content| N1C["Hafiz Folio"]:::literal
    N1 -->|language| EN["English language"]:::vocab
    EN -->|id| ENID["http://vocab.getty.edu/aat/300388277"]:::id
    EN -->|type| ENT["Language"]:::jsonType
    EN -->|_label| ENL["English"]:::literal
    EN -->|notation| ENN["en"]:::literal
    O -->|identified_by| N2["Persian name"]:::name
    N2 -->|type| N2T["Name"]:::jsonType
    N2 -->|classified_as| PN2["Primary Name concept"]:::vocab
    PN2 -->|id| PN2ID["http://vocab.getty.edu/aat/300404670"]:::id
    PN2 -->|type| PN2T["Type"]:::jsonType
    PN2 -->|_label| PN2L["Primary Name"]:::literal
    N2 -->|content| N2C["برگی از ديوان مصور حافظ"]:::literal
    N2 -->|language| FA["Persian language"]:::vocab
    FA -->|id| FAID["http://vocab.getty.edu/aat/300388366"]:::id
    FA -->|type| FAT["Language"]:::jsonType
    FA -->|_label| FAL["Persian"]:::literal
    FA -->|notation| FAN["fa"]:::literal
    O -->|identified_by| I["Example local identifier"]:::info
    I -->|type| IT["Identifier"]:::jsonType
    I -->|classified_as| SN["System-Assigned Number concept"]:::vocab
    SN -->|id| SNID["http://vocab.getty.edu/aat/300435704"]:::id
    SN -->|type| SNT["Type"]:::jsonType
    SN -->|_label| SNL["System-Assigned Number"]:::literal
    I -->|content| IC["EXAMPLE-FOLIO-001"]:::literal
    O -->|part_of| MS["Parent manuscript"]:::entity
    MS -->|id| MSID["https://example.org/object/hafiz-manuscript"]:::id
    MS -->|type| MST["HumanMadeObject"]:::jsonType
    MS -->|_label| MSL["Manuscript containing Hafiz Folio (title to confirm)"]:::literal
    O -->|made_of| G["Gouache / opaque watercolor"]:::vocab
    G -->|id| GID["http://vocab.getty.edu/aat/300070114"]:::id
    G -->|type| GT["Material"]:::jsonType
    G -->|_label| GL["gouache (paint) / opaque watercolor"]:::literal
    G -->|equivalent| GW["Wikidata: Gouache"]:::vocab
    GW -->|id| GWID["https://www.wikidata.org/entity/Q163868"]:::id
    GW -->|type| GWT["Material"]:::jsonType
    GW -->|_label| GWL["Gouache"]:::literal
    O -->|made_of| INK["Ink"]:::vocab
    INK -->|id| INKID["http://vocab.getty.edu/aat/300015012"]:::id
    INK -->|type| INKT["Material"]:::jsonType
    INK -->|_label| INKL["ink"]:::literal
    INK -->|equivalent| INKW["Wikidata: Ink"]:::vocab
    INKW -->|id| INKWID["https://www.wikidata.org/entity/Q127418"]:::id
    INKW -->|type| INKWT["Material"]:::jsonType
    INKW -->|_label| INKWL["Ink"]:::literal
    O -->|made_of| PA["Paper"]:::vocab
    PA -->|id| PAID["http://vocab.getty.edu/aat/300014109"]:::id
    PA -->|type| PAT["Material"]:::jsonType
    PA -->|_label| PAL["paper"]:::literal
    PA -->|equivalent| PAW["Wikidata: Paper"]:::vocab
    PAW -->|id| PAWID["https://www.wikidata.org/entity/Q11472"]:::id
    PAW -->|type| PAWT["Material"]:::jsonType
    PAW -->|_label| PAWL["Paper"]:::literal
    O -->|dimension| DW["Width dimension"]:::info
    DW -->|type| DWT["Dimension"]:::jsonType
    DW -->|classified_as| W["Width concept"]:::vocab
    W -->|id| WID["http://vocab.getty.edu/aat/300055647"]:::id
    W -->|type| WT["Type"]:::jsonType
    W -->|_label| WL["Width"]:::literal
    DW -->|value| DWV["22.5"]:::literal
    DW -->|unit| CM["Centimeters"]:::vocab
    CM -->|id| CMID["http://vocab.getty.edu/aat/300379098"]:::id
    CM -->|type| CMT["MeasurementUnit"]:::jsonType
    CM -->|_label| CML["centimeters"]:::literal
    O -->|dimension| DH["Height dimension"]:::info
    DH -->|type| DHT["Dimension"]:::jsonType
    DH -->|classified_as| H["Height concept"]:::vocab
    H -->|id| HID["http://vocab.getty.edu/aat/300055644"]:::id
    H -->|type| HT["Type"]:::jsonType
    H -->|_label| HL["Height"]:::literal
    DH -->|value| DHV["35"]:::literal
    DH -->|unit| CM2["Centimeters"]:::vocab
    CM2 -->|id| CM2ID["http://vocab.getty.edu/aat/300379098"]:::id
    CM2 -->|type| CM2T["MeasurementUnit"]:::jsonType
    CM2 -->|_label| CM2L["centimeters"]:::literal
    O -->|shows| V["Visual work"]:::visual
    V -->|id| VID["https://example.org/visual/hafiz-folio"]:::id
    V -->|type| VT["VisualItem"]:::jsonType
    V -->|_label| VL["Visual content of Hafiz Folio"]:::literal
    O -->|carries| X["Text excerpt"]:::info
    X -->|id| XID["https://example.org/text/hafiz-folio-excerpt"]:::id
    X -->|type| XT["LinguisticObject"]:::jsonType
    X -->|_label| XL["Verse excerpt carried by Hafiz Folio"]:::literal
```

## Expand the text step by step

### 6. Give the excerpt its own text record

The text is a `LinguisticObject`, not a literal property of the physical page. The supplied couplet is preserved as given; its attribution and exact source poem still need confirmation.

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/text/hafiz-folio-excerpt",
  "type": "LinguisticObject",
  "_label": "Verse excerpt carried by Hafiz Folio",
  "content": "گرفته ساغر عشرت فرشتهٔ رحمت\nز جرعه بر رخ حور و پری گلاب زده",
  "language": [
    {
      "id": "http://vocab.getty.edu/aat/300388366",
      "type": "Language",
      "_label": "Persian",
      "notation": "fa"
    }
  ]
}
```

```mermaid
flowchart LR
    classDef info fill:#f3e5f5,stroke:#639
    classDef vocab fill:#ffe0b2,stroke:#c50
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    X["Text excerpt"]:::info
    X -->|id| XID["https://example.org/text/hafiz-folio-excerpt"]:::id
    X -->|type| XT["LinguisticObject"]:::jsonType
    X -->|_label| XL["Verse excerpt carried by Hafiz Folio"]:::literal
    X -->|content| XC["گرفته ساغر عشرت فرشتهٔ رحمت<br/>ز جرعه بر رخ حور و پری گلاب زده"]:::literal
    X -->|language| FA["Persian language"]:::vocab
    FA -->|id| FAID["http://vocab.getty.edu/aat/300388366"]:::id
    FA -->|type| FAT["Language"]:::jsonType
    FA -->|_label| FAL["Persian"]:::literal
    FA -->|notation| FAN["fa"]:::literal
```

### 7. Make the excerpt part of a larger poem

The specific poem has not been identified in the supplied information. Use a project URI and provisional label until a scholarly or catalog source establishes its exact identity.

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/text/hafiz-folio-excerpt",
  "type": "LinguisticObject",
  "_label": "Verse excerpt carried by Hafiz Folio",
  "content": "گرفته ساغر عشرت فرشتهٔ رحمت\nز جرعه بر رخ حور و پری گلاب زده",
  "language": [
    {
      "id": "http://vocab.getty.edu/aat/300388366",
      "type": "Language",
      "_label": "Persian",
      "notation": "fa"
    }
  ],
  "part_of": [
    {
      "id": "https://example.org/text/hafez-poem-title-to-confirm",
      "type": "LinguisticObject",
      "_label": "Poem by Hafez (title and source to confirm)"
    }
  ]
}
```

```mermaid
flowchart LR
    classDef info fill:#f3e5f5,stroke:#639
    classDef vocab fill:#ffe0b2,stroke:#c50
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    X["Text excerpt"]:::info
    X -->|id| XID["https://example.org/text/hafiz-folio-excerpt"]:::id
    X -->|type| XT["LinguisticObject"]:::jsonType
    X -->|_label| XL["Verse excerpt carried by Hafiz Folio"]:::literal
    X -->|content| XC["گرفته ساغر عشرت فرشتهٔ رحمت<br/>ز جرعه بر رخ حور و پری گلاب زده"]:::literal
    X -->|language| FA["Persian language"]:::vocab
    FA -->|id| FAID["http://vocab.getty.edu/aat/300388366"]:::id
    FA -->|type| FAT["Language"]:::jsonType
    FA -->|_label| FAL["Persian"]:::literal
    FA -->|notation| FAN["fa"]:::literal
    X -->|part_of| P["Parent poem"]:::info
    P -->|id| PID["https://example.org/text/hafez-poem-title-to-confirm"]:::id
    P -->|type| PT["LinguisticObject"]:::jsonType
    P -->|_label| PL["Poem by Hafez (title and source to confirm)"]:::literal
```

### 8. Describe the poem and its poet

Getty AAT `300026451` is the concept “poems.” The Wikidata identifier below is for Hafez, the poet, not for the poem. This models the relationship the user supplied without inventing a title or a poem identifier.

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/text/hafez-poem-title-to-confirm",
  "type": "LinguisticObject",
  "_label": "Poem by Hafez (title and source to confirm)",
  "classified_as": [
    {
      "id": "http://vocab.getty.edu/aat/300026451",
      "type": "Type",
      "_label": "poems"
    }
  ],
  "created_by": {
    "type": "Creation",
    "_label": "Composition attributed to Hafez",
    "carried_out_by": [
      {
        "id": "https://www.wikidata.org/entity/Q6240",
        "type": "Person",
        "_label": "Hafez"
      }
    ]
  }
}
```

```mermaid
flowchart LR
    classDef info fill:#f3e5f5,stroke:#639
    classDef event fill:#fff4cc,stroke:#a70
    classDef agent fill:#ffe0cc,stroke:#c60
    classDef vocab fill:#ffe0b2,stroke:#c50
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    P["Poem record"]:::info
    P -->|id| PID["https://example.org/text/hafez-poem-title-to-confirm"]:::id
    P -->|type| PT["LinguisticObject"]:::jsonType
    P -->|_label| PL["Poem by Hafez (title and source to confirm)"]:::literal
    P -->|classified_as| T["Poems concept"]:::vocab
    T -->|id| TID["http://vocab.getty.edu/aat/300026451"]:::id
    T -->|type| TT["Type"]:::jsonType
    T -->|_label| TL["poems"]:::literal
    P -->|created_by| C["Composition"]:::event
    C -->|type| CT["Creation"]:::jsonType
    C -->|_label| CL["Composition attributed to Hafez"]:::literal
    C -->|carried_out_by| A["Hafez"]:::agent
    A -->|id| AID["https://www.wikidata.org/entity/Q6240"]:::id
    A -->|type| AT["Person"]:::jsonType
    A -->|_label| AL["Hafez"]:::literal
```

## Add associated people and places

### 9. Represent the proposed artist attribution

The example's production records the user-supplied attribution to Sultan Muhammad. The Wikidata URI is an authority for the person, not the artwork; confirm the attribution before publishing it as catalog fact.

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/object/hafiz-folio",
  "type": "HumanMadeObject",
  "_label": "Hafiz Folio",
  "produced_by": {
    "type": "Production",
    "_label": "Production attributed to Sultan Muhammad",
    "carried_out_by": [
      {
        "id": "https://www.wikidata.org/entity/Q6712884",
        "type": "Person",
        "_label": "Sultan Muhammad"
      }
    ]
  }
}
```

```mermaid
flowchart LR
    classDef entity fill:#dff3ff,stroke:#246
    classDef event fill:#fff4cc,stroke:#a70
    classDef agent fill:#ffe0cc,stroke:#c60
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    O["Physical page record"]:::entity
    O -->|id| OID["https://example.org/object/hafiz-folio"]:::id
    O -->|type| OT["HumanMadeObject"]:::jsonType
    O -->|_label| OL["Hafiz Folio"]:::literal
    O -->|produced_by| PR["Production"]:::event
    PR -->|type| PRT["Production"]:::jsonType
    PR -->|_label| PRL["Production attributed to Sultan Muhammad"]:::literal
    PR -->|carried_out_by| A["Sultan Muhammad"]:::agent
    A -->|id| AID["https://www.wikidata.org/entity/Q6712884"]:::id
    A -->|type| AT["Person"]:::jsonType
    A -->|_label| AL["Sultan Muhammad"]:::literal
```

### 10. Identify the artist with an equivalent authority URI

`equivalent` links the local person entity to another URI for the same person. The Persian name is a language-tagged `Name`, while `_label` remains the single developer-facing label. Do not reuse this Wikidata URI as the identity of the painting.

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/person/sultan-muhammad",
  "type": "Person",
  "_label": "Sultan Muhammad",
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
      "content": "سلطان محمد نقاش",
      "language": [
        {
          "id": "http://vocab.getty.edu/aat/300388366",
          "type": "Language",
          "_label": "Persian",
          "notation": "fa"
        }
      ]
    }
  ],
  "equivalent": [
    {
      "id": "https://www.wikidata.org/entity/Q6712884",
      "type": "Person",
      "_label": "Sultan Muhammad"
    }
  ]
}
```

```mermaid
flowchart LR
    classDef agent fill:#ffe0cc,stroke:#c60
    classDef name fill:#fff3cd,stroke:#a70
    classDef vocab fill:#ffe0b2,stroke:#c50
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    A["Local person record"]:::agent
    A -->|id| AID["https://example.org/person/sultan-muhammad"]:::id
    A -->|type| AT["Person"]:::jsonType
    A -->|_label| AL["Sultan Muhammad"]:::literal
    A -->|identified_by| N["Persian name"]:::name
    N -->|type| NT["Name"]:::jsonType
    N -->|classified_as| PN["Primary Name concept"]:::vocab
    PN -->|id| PNID["http://vocab.getty.edu/aat/300404670"]:::id
    PN -->|type| PNT["Type"]:::jsonType
    PN -->|_label| PNL["Primary Name"]:::literal
    N -->|content| NC["سلطان محمد نقاش"]:::literal
    N -->|language| FA["Persian language"]:::vocab
    FA -->|id| FAID["http://vocab.getty.edu/aat/300388366"]:::id
    FA -->|type| FAT["Language"]:::jsonType
    FA -->|_label| FAL["Persian"]:::literal
    FA -->|notation| FAN["fa"]:::literal
    A -->|equivalent| W["Wikidata person"]:::agent
    W -->|id| WID["https://www.wikidata.org/entity/Q6712884"]:::id
    W -->|type| WT["Person"]:::jsonType
    W -->|_label| WL["Sultan Muhammad"]:::literal
```

### 11. Use Isfahan for the city-classification example

This is a separate `Place` record, like the Paris example in the Linked Art guide; it does not assert that the folio was produced in Isfahan. Getty TGN `1001228` identifies Eşfahān/Isfahan, and Wikidata `Q42053` identifies Isfahan. Getty AAT `300008389` is the city concept (currently labeled with the plural preferred term “cities”).

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/place/isfahan",
  "type": "Place",
  "_label": "Isfahan",
  "classified_as": [
    {
      "id": "http://vocab.getty.edu/aat/300008389",
      "type": "Type",
      "_label": "cities"
    }
  ],
  "equivalent": [
    {
      "id": "http://vocab.getty.edu/tgn/1001228",
      "type": "Place",
      "_label": "Eşfahān (Isfahan)"
    },
    {
      "id": "https://www.wikidata.org/entity/Q42053",
      "type": "Place",
      "_label": "Isfahan"
    }
  ]
}
```

```mermaid
flowchart LR
    classDef place fill:#e8f5e9,stroke:#286
    classDef vocab fill:#ffe0b2,stroke:#c50
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    P["Isfahan place record"]:::place
    P -->|id| PID["https://example.org/place/isfahan"]:::id
    P -->|type| PT["Place"]:::jsonType
    P -->|_label| PL["Isfahan"]:::literal
    P -->|classified_as| C["City concept"]:::vocab
    C -->|id| CID["http://vocab.getty.edu/aat/300008389"]:::id
    C -->|type| CT["Type"]:::jsonType
    C -->|_label| CL["cities"]:::literal
    P -->|equivalent| TGN["Getty TGN place"]:::place
    TGN -->|id| TGNID["http://vocab.getty.edu/tgn/1001228"]:::id
    TGN -->|type| TGNT["Place"]:::jsonType
    TGN -->|_label| TGNL["Eşfahān (Isfahan)"]:::literal
    P -->|equivalent| WD["Wikidata place"]:::place
    WD -->|id| WDID["https://www.wikidata.org/entity/Q42053"]:::id
    WD -->|type| WDT["Place"]:::jsonType
    WD -->|_label| WDL["Isfahan"]:::literal
```

## Further Linked Art patterns

### 12. Add a human-readable materials statement

An optional prose statement can complement the structured `made_of` data using `referred_to_by`. The example wording is composed from the materials supplied for this guide, not quoted from a catalog.

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/object/hafiz-folio",
  "type": "HumanMadeObject",
  "_label": "Hafiz Folio",
  "referred_to_by": [
    {
      "type": "LinguisticObject",
      "classified_as": [
        {
          "id": "http://vocab.getty.edu/aat/300435429",
          "type": "Type",
          "_label": "materials/technique description"
        }
      ],
      "content": "Gouache and ink on paper."
    }
  ]
}
```

```mermaid
flowchart LR
    classDef entity fill:#dff3ff,stroke:#246
    classDef info fill:#f3e5f5,stroke:#639
    classDef vocab fill:#ffe0b2,stroke:#c50
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    O["Physical page record"]:::entity
    O -->|id| OID["https://example.org/object/hafiz-folio"]:::id
    O -->|type| OT["HumanMadeObject"]:::jsonType
    O -->|_label| OL["Hafiz Folio"]:::literal
    O -->|referred_to_by| S["Materials statement"]:::info
    S -->|type| ST["LinguisticObject"]:::jsonType
    S -->|classified_as| T["Materials/technique concept"]:::vocab
    T -->|id| TID["http://vocab.getty.edu/aat/300435429"]:::id
    T -->|type| TT["Type"]:::jsonType
    T -->|_label| TL["materials/technique description"]:::literal
    S -->|content| SC["Gouache and ink on paper."]:::literal
```

### 13. Express membership in a conceptual set

`member_of` is for conceptual membership, not physical containment or ownership. This set is an illustrative teaching group, not a claim about a real collection.

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/object/hafiz-folio",
  "type": "HumanMadeObject",
  "_label": "Hafiz Folio",
  "member_of": [
    {
      "id": "https://example.org/set/persian-miniature-examples",
      "type": "Set",
      "_label": "Persian miniature examples (illustrative)"
    }
  ]
}
```

```mermaid
flowchart LR
    classDef entity fill:#dff3ff,stroke:#246
    classDef set fill:#e8dada,stroke:#865
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    O["Physical page record"]:::entity
    O -->|id| OID["https://example.org/object/hafiz-folio"]:::id
    O -->|type| OT["HumanMadeObject"]:::jsonType
    O -->|_label| OL["Hafiz Folio"]:::literal
    O -->|member_of| S["Conceptual set"]:::set
    S -->|id| SID["https://example.org/set/persian-miniature-examples"]:::id
    S -->|type| ST["Set"]:::jsonType
    S -->|_label| SL["Persian miniature examples (illustrative)"]:::literal
```

### 14. Add a source-reported year as a bounded time span

The supplied IIIF Manifest metadata includes the date value `1500`. This example treats it as a source assertion with year precision, not a verified production date. Review the source before attaching it to the folio's production event.

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/object/hafiz-folio",
  "type": "HumanMadeObject",
  "_label": "Hafiz Folio",
  "produced_by": {
    "type": "Production",
    "_label": "Production with date reported as 1500",
    "timespan": {
      "type": "TimeSpan",
      "identified_by": [
        {
          "type": "Name",
          "content": "1500 (IIIF metadata; verify)"
        }
      ],
      "begin_of_the_begin": "1500-01-01T00:00:00Z",
      "end_of_the_end": "1500-12-31T23:59:59Z"
    }
  }
}
```

```mermaid
flowchart LR
    classDef entity fill:#dff3ff,stroke:#246
    classDef event fill:#fff4cc,stroke:#a70
    classDef time fill:#e0f7fa,stroke:#078
    classDef name fill:#fff3cd,stroke:#a70
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    O["Physical page record"]:::entity
    O -->|id| OID["https://example.org/object/hafiz-folio"]:::id
    O -->|type| OT["HumanMadeObject"]:::jsonType
    O -->|_label| OL["Hafiz Folio"]:::literal
    O -->|produced_by| PR["Production"]:::event
    PR -->|type| PRT["Production"]:::jsonType
    PR -->|_label| PRL["Production with date reported as 1500"]:::literal
    PR -->|timespan| TS["Time span"]:::time
    TS -->|type| TST["TimeSpan"]:::jsonType
    TS -->|identified_by| N["Name"]:::name
    N -->|type| NT["Name"]:::jsonType
    N -->|content| NC["1500 (IIIF metadata; verify)"]:::literal
    TS -->|begin_of_the_begin| BOB["1500-01-01T00:00:00Z"]:::literal
    TS -->|end_of_the_end| EOE["1500-12-31T23:59:59Z"]:::literal
```

### 15. Partition a production into roles

Use `part` to describe sub-activities within an embedded production. The example illustrates separate calligraphy and miniature-painting roles; it does not assert that the named historical artist performed both.

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/object/hafiz-folio",
  "type": "HumanMadeObject",
  "_label": "Hafiz Folio",
  "produced_by": {
    "type": "Production",
    "_label": "Production of Hafiz Folio",
    "part": [
      {
        "type": "Activity",
        "_label": "Calligraphy",
        "classified_as": [
          {
            "id": "https://example.org/type/production-role/calligraphy",
            "type": "Type",
            "_label": "Calligraphy role (illustrative)"
          }
        ]
      },
      {
        "type": "Activity",
        "_label": "Miniature painting",
        "classified_as": [
          {
            "id": "https://example.org/type/production-role/miniature-painting",
            "type": "Type",
            "_label": "Miniature-painting role (illustrative)"
          }
        ],
        "carried_out_by": [
          {
            "id": "https://www.wikidata.org/entity/Q6712884",
            "type": "Person",
            "_label": "Sultan Muhammad (attribution to verify)"
          }
        ]
      }
    ]
  }
}
```

```mermaid
flowchart LR
    classDef entity fill:#dff3ff,stroke:#246
    classDef event fill:#fff4cc,stroke:#a70
    classDef agent fill:#ffe0cc,stroke:#c60
    classDef vocab fill:#ffe0b2,stroke:#c50
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    O["Physical page record"]:::entity
    O -->|id| OID["https://example.org/object/hafiz-folio"]:::id
    O -->|type| OT["HumanMadeObject"]:::jsonType
    O -->|_label| OL["Hafiz Folio"]:::literal
    O -->|produced_by| PR["Production"]:::event
    PR -->|type| PRT["Production"]:::jsonType
    PR -->|_label| PRL["Production of Hafiz Folio"]:::literal
    PR -->|part| C["Calligraphy activity"]:::event
    C -->|type| CT["Activity"]:::jsonType
    C -->|_label| CL["Calligraphy"]:::literal
    C -->|classified_as| CR["Calligraphy role concept"]:::vocab
    CR -->|id| CRID["https://example.org/type/production-role/calligraphy"]:::id
    CR -->|type| CRT["Type"]:::jsonType
    CR -->|_label| CRL["Calligraphy role (illustrative)"]:::literal
    PR -->|part| M["Miniature painting activity"]:::event
    M -->|type| MT["Activity"]:::jsonType
    M -->|_label| ML["Miniature painting"]:::literal
    M -->|classified_as| MR["Miniature-painting role concept"]:::vocab
    MR -->|id| MRID["https://example.org/type/production-role/miniature-painting"]:::id
    MR -->|type| MRT["Type"]:::jsonType
    MR -->|_label| MRL["Miniature-painting role (illustrative)"]:::literal
    M -->|carried_out_by| A["Sultan Muhammad"]:::agent
    A -->|id| AID["https://www.wikidata.org/entity/Q6712884"]:::id
    A -->|type| AT["Person"]:::jsonType
    A -->|_label| AL["Sultan Muhammad (attribution to verify)"]:::literal
```

## Add the IIIF manifestation as a DigitalObject

The supplied [IIIF Presentation 3 manifest](https://iiif.archive.org/iiif/3/sultan-muhammad-005/manifest.json) is a digital carrier, separate from the physical page and the `VisualItem`. Its JSON-LD `id` is `https://iiif.archive.org/iiif/sultan-muhammad-005/manifest.json`; the supplied `/iiif/3/` URL is the access point. The manifest label is “Sultan Muhammad 005,” and it contains one canvas (2274 × 3599) with an Image API 3 service. Its `date` metadata says `1500`; its `creator` field says “Mehran DHN.” Those are manifest metadata values and should not automatically be interpreted as verified object-production facts or historical artist attribution.

### 16. Link the manifest to the visual work

Linked Art models digital carriers as `DigitalObject`s. `digitally_shows` connects this manifest to the same `VisualItem` shown by the physical page. Here the response format and Presentation API version are taken from the supplied manifest.

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://iiif.archive.org/iiif/sultan-muhammad-005/manifest.json",
  "type": "DigitalObject",
  "_label": "IIIF Manifest: Sultan Muhammad 005",
  "identified_by": [
    {
      "type": "Name",
      "content": "Sultan Muhammad 005"
    }
  ],
  "access_point": [
    {
      "id": "https://iiif.archive.org/iiif/3/sultan-muhammad-005/manifest.json",
      "type": "DigitalObject"
    }
  ],
  "format": "application/ld+json",
  "conforms_to": [
    {
      "id": "https://iiif.io/api/presentation/3.0/",
      "type": "InformationObject",
      "_label": "IIIF Presentation API 3.0"
    }
  ],
  "digitally_shows": [
    {
      "id": "https://example.org/visual/hafiz-folio",
      "type": "VisualItem",
      "_label": "Visual content of Hafiz Folio"
    }
  ]
}
```

```mermaid
flowchart LR
    classDef digital fill:#d9ecff,stroke:#247
    classDef name fill:#fff3cd,stroke:#a70
    classDef info fill:#f3e5f5,stroke:#639
    classDef visual fill:#eaddf5,stroke:#639
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    D["IIIF Manifest digital record"]:::digital
    D -->|id| DID["https://iiif.archive.org/iiif/sultan-muhammad-005/manifest.json"]:::id
    D -->|type| DT["DigitalObject"]:::jsonType
    D -->|_label| DL["IIIF Manifest: Sultan Muhammad 005"]:::literal
    D -->|identified_by| N["Manifest name"]:::name
    N -->|type| NT["Name"]:::jsonType
    N -->|content| NC["Sultan Muhammad 005"]:::literal
    D -->|access_point| AP["Versioned manifest endpoint"]:::digital
    AP -->|id| APID["https://iiif.archive.org/iiif/3/sultan-muhammad-005/manifest.json"]:::id
    AP -->|type| APT["DigitalObject"]:::jsonType
    D -->|format| F["application/ld+json"]:::literal
    D -->|conforms_to| SPEC["IIIF Presentation specification"]:::info
    SPEC -->|id| SPECID["https://iiif.io/api/presentation/3.0/"]:::id
    SPEC -->|type| SPECT["InformationObject"]:::jsonType
    SPEC -->|_label| SPECL["IIIF Presentation API 3.0"]:::literal
    D -->|digitally_shows| V["Visual work"]:::visual
    V -->|id| VID["https://example.org/visual/hafiz-folio"]:::id
    V -->|type| VT["VisualItem"]:::jsonType
    V -->|_label| VL["Visual content of Hafiz Folio"]:::literal
```

## References

- [Linked Art: Basic Patterns](https://linked.art/model/base/)
- [Linked Art: Textual Documents](https://linked.art/model/document/)
- [Linked Art: Digital Content](https://linked.art/model/digital/)
- [Getty AAT: folios (leaves), 300189604](https://vocab.getty.edu/page/aat/300189604)
- [Getty AAT: poems, 300026451](https://vocab.getty.edu/page/aat/300026451)
- [Getty TGN: Eşfahān, 1001228](https://vocab.getty.edu/page/tgn/1001228)
- [Wikidata: Hafez, Q6240](https://www.wikidata.org/entity/Q6240)
- [Wikidata: Sultan Muhammad, Q6712884](https://www.wikidata.org/entity/Q6712884)
