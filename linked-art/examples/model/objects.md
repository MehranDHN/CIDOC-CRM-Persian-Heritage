# Objects: Persian heritage examples

This guide adapts the [Linked Art Objects chapter](https://linked.art/model/object/) while preserving its scope, sequence, and modelling purposes. It focuses on the physical cultural object as a `HumanMadeObject`, then follows the upstream topics on production, physical characteristics, aboutness, ownership, rights, digital integration, and immovable objects.

The examples should be familiar to readers working with Persian culture, art, and architecture, but cultural relevance does not replace evidence. Where a collection record or IIIF resource does not support a claim, this guide will identify the gap rather than infer an artist, date, place, material, owner, or right.

## Starting point: what is the object?

Linked Art uses `HumanMadeObject` for a physical thing that is meaningful in a human context. A manuscript page, photograph, carpet, calligraphic work, map, archival document, or architectural component may therefore be described as a physical object. Its digital image, the visual work it shows, and any text it carries are related entities, not the physical object itself.

The existing [Hafiz Folio case study](basic_pattern.md) is the initial reference point: it treats the folio as a physical manuscript page, distinguishes the visual content and Persian verse from the page, records its supplied materials and 22.5 × 35 cm dimensions, and links a IIIF Manifest to the visual work. The identification and historical attribution remain subject to the evidence and cautions stated in that guide.

## Topic map in source order

The sequence below follows the sections of the upstream Objects chapter. Each adaptation will retain the source topic's purpose and introduce a Persian heritage example where evidence supports one.

| Linked Art topic | Purpose retained from the source | Persian example or current status |
|---|---|---|
| [Objects](https://linked.art/model/object/) | Establish the physical object and its relationship to shared Linked Art patterns | Hafiz Folio; see the [progressive case study](basic_pattern.md) |
| [Production and Destruction](https://linked.art/model/object/production/) | Describe an object's production, technique, contributors, related source objects, and destruction | The Smithsonian catalogue identifies Antoin Sevruguin as creator of the selected print and reports a verso stamp; it provides no production date or technique detail beyond the photographic process. Destruction requires a separately documented destroyed object or event. |
| [Physical Characteristics](https://linked.art/model/object/physical/) | Describe dimensions, dimension statements, measurement activity, colors, shapes, materials, and physical parts | The Hafiz Folio has supplied dimensions and materials. For the Smithsonian print, the source order is confirmed as height 18 cm × width 24 cm. |
| [Aboutness](https://linked.art/model/object/aboutness/) | Distinguish descriptions of an object from its visual work, depictions, subjects, styles, and textual/visual content | The Hafiz Folio's poem and visual work are separate records. The Smithsonian photograph has a source caption naming the Damghan minaret and catalogued subject headings, supporting the example below. |
| [Ownership](https://linked.art/model/object/ownership/) | Distinguish owner, custodian, location, and ownership history | The item belongs to a Smithsonian collection, but the supplied record does not establish the specific owner/custodian distinction or a display location. A IIIF host alone does not establish ownership. |
| [Rights](https://linked.art/model/object/rights/) | Represent credit statements, rights statements, and machine-readable rights assertions | The Smithsonian catalogue says permission to publish, quote, or reproduce must be secured from the repository. Keep this collection rights note distinct from the IIIF Manifest's Terms of Use URI and any rights in the visual work. |
| [Digital content](https://linked.art/model/digital/) | Describe digital objects and link surrogates to the works they carry or show | The supplied [Hafiz Folio IIIF Manifest](https://iiif.archive.org/iiif/3/sultan-muhammad-005/manifest.json) and selected Smithsonian [Sevruguin Manifest](https://ids.si.edu/ids/manifest/FS-FSA_A.4_2.12.GN.31.08) provide examples from different GLAMs. |
| [Immovable objects](https://linked.art/model/place/) | Model heritage too large or fixed to move through the Place patterns | A documented Persian building or archaeological site can introduce this topic; the model choice must distinguish the immovable site from separately described physical components. |

### Production and destruction

The source treats production as an activity related to the object, rather than simply an artist string attached to it. Its subtopics include production details, techniques versus classifications, multiple contributors and roles, objects related to production (including inspiration, copies, and identifiable sources), and destruction. The Persian examples should follow those same distinctions.

For the Hafiz Folio, the current case study records the proposed Sultan Muhammad attribution cautiously. A stronger production example would be a catalogued manuscript, photograph, carpet, or calligraphic work whose source documents the maker, date, place, technique, or contributor roles. A separate destruction example should use an object that was actually destroyed; documented damage or restoration is not automatically destruction.

### Physical characteristics

The source's physical-characteristics patterns can build on the Hafiz Folio's existing dimensions and materials. The Smithsonian catalogue gives the print's physical extent as 18 × 24 cm; the user confirmed that this means height 18 cm × width 24 cm. These structured dimensions are included in the example below. In later iterations, this section can demonstrate the source's remaining patterns—dimension statements, display labels, measurement method, color, shape, and parts—using measured or catalogued values. A IIIF image's pixel dimensions must not be presented as physical measurements.

### Aboutness

The source distinguishes the physical object from the visual or textual work it carries, and distinguishes what an image depicts from what it is about. A Persian miniature or illustrated manuscript is a good teaching context for those distinctions, provided the depicted figures or scene, subject, style, inscriptions, and textual content are supported by catalog evidence. An unidentified depicted instance should remain a type-level description rather than being assigned a fictitious identity.

#### Smithsonian example: Sevruguin photograph of a Damghan minaret

The [Smithsonian Learning Lab record](https://learninglab.si.edu/resources/view/5803991#more-info) describes item `FS-FSA_A.4_2.12.GN.31.08` as a black-and-white photographic print, 18 × 24 cm. Its verso has a Sevruguin stamp and a Myron Bement Smith caption: “Persia; Khorasan; Minaret of great mosque (Masjid-i Juma).” The record identifies Antoin Sevruguin as creator and lists Damghan, Iran, along with topics including architecture, inscriptions, and religious buildings. Its [IIIF Manifest](https://ids.si.edu/ids/manifest/FS-FSA_A.4_2.12.GN.31.08) contains one 1935 × 2560 pixel Canvas but no descriptive metadata.

The example below follows the source's purpose: the photograph is a `HumanMadeObject`; its caption is a descriptive `LinguisticObject`; the image is a `VisualItem`; the named minaret is what the image `represents`; and “inscriptions” is a catalogued subject of the visual work. The minaret URI is an illustrative local identifier pending a project-controlled identifier. The source's other subject terms are retained in the prose but are not independently mapped here. The catalog topic “inscriptions” does not provide a transcription or prove which inscription is visible.

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/object/sevruguin-damghan-minaret-photo",
  "type": "HumanMadeObject",
  "_label": "Photographic print of the Minaret of Masjid-i Juma, Damghan",
  "classified_as": [
    {
      "id": "http://vocab.getty.edu/aat/300046300",
      "type": "Type",
      "_label": "Photograph"
    }
  ],
  "dimension": [
    {
      "type": "Dimension",
      "classified_as": [
        {
          "id": "http://vocab.getty.edu/aat/300055644",
          "type": "Type",
          "_label": "Height"
        }
      ],
      "value": 18,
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
          "id": "http://vocab.getty.edu/aat/300055647",
          "type": "Type",
          "_label": "Width"
        }
      ],
      "value": 24,
      "unit": {
        "id": "http://vocab.getty.edu/aat/300379098",
        "type": "MeasurementUnit",
        "_label": "centimeters"
      }
    }
  ],
  "identified_by": [
    {
      "type": "Identifier",
      "classified_as": [
        {
          "id": "http://vocab.getty.edu/aat/300435704",
          "type": "Type",
          "_label": "System-Assigned Number"
        }
      ],
      "content": "FS-FSA_A.4_2.12.GN.31.08"
    }
  ],
  "referred_to_by": [
    {
      "type": "LinguisticObject",
      "classified_as": [
        {
          "id": "http://vocab.getty.edu/aat/300435416",
          "type": "Type",
          "_label": "Description",
          "classified_as": [
            {
              "id": "http://vocab.getty.edu/aat/300418049",
              "type": "Type",
              "_label": "Brief Text"
            }
          ]
        }
      ],
      "content": "Persia; Khorasan; Minaret of great mosque (Masjid-i Juma)."
    }
  ],
  "shows": [
    {
      "id": "https://example.org/visual/sevruguin-damghan-minaret",
      "type": "VisualItem",
      "_label": "Visual content of the Sevruguin photograph",
      "represents": [
        {
          "id": "https://example.org/place/damghan-masjid-i-juma-minaret",
          "type": "Place",
          "_label": "Minaret of Masjid-i Juma, Damghan"
        }
      ],
      "about": [
        {
          "id": "http://vocab.getty.edu/aat/300028702",
          "type": "Type",
          "_label": "inscriptions"
        }
      ]
    }
  ]
}
```

```mermaid
flowchart LR
    classDef entity fill:#dff3ff,stroke:#246
    classDef visual fill:#eaddf5,stroke:#639
    classDef vocab fill:#ffe0b2,stroke:#c50
    classDef info fill:#f3e5f5,stroke:#639
    classDef jsonType fill:#ede7f6,stroke:#6a1b9a
    classDef id fill:#e0f2f1,stroke:#00796b
    classDef literal fill:#f5f5f5,stroke:#666

    O["Physical photograph"]:::entity
    O -->|id| OID["https://example.org/object/sevruguin-damghan-minaret-photo"]:::id
    O -->|type| OT["HumanMadeObject"]:::jsonType
    O -->|_label| OL["Photographic print of the Minaret of Masjid-i Juma, Damghan"]:::literal
    O -->|classified_as| PH["Photograph concept"]:::vocab
    PH -->|id| PHID["http://vocab.getty.edu/aat/300046300"]:::id
    PH -->|type| PHT["Type"]:::jsonType
    PH -->|_label| PHL["Photograph"]:::literal
    O -->|dimension| DH["Height dimension"]:::info
    DH -->|type| DHT["Dimension"]:::jsonType
    DH -->|classified_as| H["Height concept"]:::vocab
    H -->|id| HID["http://vocab.getty.edu/aat/300055644"]:::id
    H -->|type| HT["Type"]:::jsonType
    H -->|_label| HL["Height"]:::literal
    DH -->|value| DHV["18"]:::literal
    DH -->|unit| CMH["Centimeters"]:::vocab
    CMH -->|id| CMHID["http://vocab.getty.edu/aat/300379098"]:::id
    CMH -->|type| CMHT["MeasurementUnit"]:::jsonType
    CMH -->|_label| CMHL["centimeters"]:::literal
    O -->|dimension| DW["Width dimension"]:::info
    DW -->|type| DWT["Dimension"]:::jsonType
    DW -->|classified_as| W["Width concept"]:::vocab
    W -->|id| WID["http://vocab.getty.edu/aat/300055647"]:::id
    W -->|type| WT["Type"]:::jsonType
    W -->|_label| WL["Width"]:::literal
    DW -->|value| DWV["24"]:::literal
    DW -->|unit| CMW["Centimeters"]:::vocab
    CMW -->|id| CMWID["http://vocab.getty.edu/aat/300379098"]:::id
    CMW -->|type| CMWT["MeasurementUnit"]:::jsonType
    CMW -->|_label| CMWL["centimeters"]:::literal
    O -->|identified_by| I["Smithsonian identifier"]:::info
    I -->|type| IT["Identifier"]:::jsonType
    I -->|classified_as| SYS["System-Assigned Number concept"]:::vocab
    SYS -->|id| SYSID["http://vocab.getty.edu/aat/300435704"]:::id
    SYS -->|type| SYST["Type"]:::jsonType
    SYS -->|_label| SYSL["System-Assigned Number"]:::literal
    I -->|content| IC["FS-FSA_A.4_2.12.GN.31.08"]:::literal
    O -->|referred_to_by| D["Source caption"]:::info
    D -->|type| DT["LinguisticObject"]:::jsonType
    D -->|classified_as| DESC["Description concept"]:::vocab
    DESC -->|id| DESCID["http://vocab.getty.edu/aat/300435416"]:::id
    DESC -->|type| DESCT["Type"]:::jsonType
    DESC -->|_label| DESCL["Description"]:::literal
    DESC -->|classified_as| BRIEF["Brief Text concept"]:::vocab
    BRIEF -->|id| BRIEFID["http://vocab.getty.edu/aat/300418049"]:::id
    BRIEF -->|type| BRIEFT["Type"]:::jsonType
    BRIEF -->|_label| BRIEFL["Brief Text"]:::literal
    D -->|content| DC["Persia; Khorasan; Minaret of great mosque (Masjid-i Juma)."]:::literal
    O -->|shows| V["Visual work"]:::visual
    V -->|id| VID["https://example.org/visual/sevruguin-damghan-minaret"]:::id
    V -->|type| VT["VisualItem"]:::jsonType
    V -->|_label| VL["Visual content of the Sevruguin photograph"]:::literal
    V -->|represents| P["Depicted minaret"]:::entity
    P -->|id| PID["https://example.org/place/damghan-masjid-i-juma-minaret"]:::id
    P -->|type| PT["Place"]:::jsonType
    P -->|_label| PL["Minaret of Masjid-i Juma, Damghan"]:::literal
    V -->|about| INS["Inscriptions concept"]:::vocab
    INS -->|id| INSID["http://vocab.getty.edu/aat/300028702"]:::id
    INS -->|type| INST["Type"]:::jsonType
    INS -->|_label| INSL["inscriptions"]:::literal
```

In this model, `represents` points to the specific minaret identified in the caption, while `about` records the broader catalogued subject. The object caption is not itself the title of the visual work. If later evidence identifies a particular inscription or supplies a transcription, that can be added as a separate textual record rather than inferred from the subject heading.

### Ownership, rights, and digital representations

These topics should use real collection or IIIF metadata where available. Owner, custodian, and physical location are not interchangeable; nor are the rights in a physical artifact interchangeable with rights in its digital surrogate. For IIIF examples, retain the Manifest and Canvas distinction and explain which digital resource shows the visual work. Do not treat manifest metadata such as a creator or date as proof of the physical object's historical maker or production date.

### Immovable objects

The Objects chapter directs buildings and other things too large to move to the [Linked Art Places patterns](https://linked.art/model/place/). A Persian building or archaeological site can provide the cultural context, while the model should distinguish the immovable place from separately described movable objects or physical components.

## Adding examples from other GLAMs

Examples may come from the Smithsonian, Stanford, the Victoria and Albert Museum, the Library of Congress, or other GLAMs. The first photograph case is from the Myron Bement Smith collection of Antoin Sevruguin photographs at the Smithsonian. Its source record and IIIF Manifest are now identified below; later examples can use additional GLAM objects as their source evidence becomes available.

A IIIF Manifest is especially useful because it can provide a stable entry point to a digital resource, but it does not replace the institution's catalogue record or establish every fact needed for an Object pattern. The photograph case can demonstrate production, physical characteristics when catalogued, aboutness when described, and digital integration. Ownership and rights should only be included if the institutional or IIIF metadata explicitly supports them. Destruction and immovable-object patterns need different, appropriate examples.

### Smithsonian Sevruguin photograph candidates

The following item-level Smithsonian IIIF Presentation 2 Manifests were supplied as candidates. Candidate 3 is selected for the first aboutness example:

| Candidate | Manifest | What the Manifest establishes |
|---|---|---|
| 1 | [FS-FSA_A.4_2.12.GN.01.02](https://ids.si.edu/ids/manifest/FS-FSA_A.4_2.12.GN.01.02) | One Canvas at 1280 × 933 pixels |
| 2 | [FS-FSA_A.4_2.12.GN.01.10](https://ids.si.edu/ids/manifest/FS-FSA_A.4_2.12.GN.01.10) | One Canvas at 980 × 1280 pixels |
| 3 (selected) | [FS-FSA_A.4_2.12.GN.31.08](https://ids.si.edu/ids/manifest/FS-FSA_A.4_2.12.GN.31.08) | One Canvas at 1935 × 2560 pixels |

Each Manifest has an empty `metadata` array. Its label is the identifier, its attribution is “Smithsonian Institution,” and its license field points to the Smithsonian Terms of Use. The selected candidate's [catalogue record](https://learninglab.si.edu/resources/view/5803991#more-info) supplies the caption and subject metadata used in the Aboutness example. The Manifest alone does not establish the depicted subject, photographer attribution, physical dimensions, current owner, or rights in the photograph's visual work. The Canvas dimensions are pixels, not physical measurements.

For each candidate, record the source and what it can support before writing JSON-LD. Use the [model index](README.md) to link the completed topic and keep the JSON-LD, Mermaid diagram, explanation, and evidence notes together.

## References

- [Linked Art Objects](https://linked.art/model/object/)
- [Linked Art Digital Content](https://linked.art/model/digital/)
- [Linked Art Places](https://linked.art/model/place/)
- [Basic Patterns through Persian art examples](basic_pattern.md)
- [How to read the Persian Linked Art guides](how-to-read.md)
