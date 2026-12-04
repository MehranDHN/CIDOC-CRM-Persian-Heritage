# Sir Charles Aitchison Album: a QDL IIIF and CIDOC CRM case study

This is the third worked case study. It models the seventeen Canvases in the
Qatar Digital Library (QDL) IIIF Manifest for **“Dunlop Smith Collection: Sir
Charles Aitchison Album of Views in India and Burma”**. The complete album is
described as a British Library holding in the India Office Records and Private
Papers. This Manifest is a view of one portion of that album, not a digital
surrogate of all its 236 prints.

The [Turtle graph](aitchison-album.ttl) distinguishes the physical album, its
leaves and mounted photographs, depicted visual content, the IIIF Manifest,
Canvases, and image-service resources. The [Canvas report](report.md) lists
each of the seventeen captions, the source folio locator, extracted subject
terms, and image-service URL. It includes SPARQL projection queries and
clickable Canvas previews; the reusable `.rq` files are in
[`queries/aitchison-album-report`](../../queries/aitchison-album-report/).

## Evidence and scope

The source Manifest is IIIF Presentation API 2.0 JSON. Its root description
contains the QDL “Genre/Subject Matter” and “Elements” text. The physical
characteristics are supplied as a Manifest metadata value. The model preserves
those source descriptions and distinguishes them from project interpretations.

The selected Canvases cover source folios 19r–25r and 55r. They show captions
about Bushire, Bahrein, Jask, Muscat, Ormuz, Bassidore Station, and Zanzibar.
They are seventeen photographic views from the much larger album, which also
contains views elsewhere, portraits, four watercolour drawings, and printed
matter. The Manifest's Type metadata identifies the record as a photograph;
the album-level physical description says the album contains 236 photographic
and other prints and identifies the photographic process as albumen prints.
The album description's wider geographic summary also names India, the Persian
Gulf, Burma, Florence, China (Yarkand in present-day Xinjiang), Zanzibar, the
Andaman Islands, Balochistan, and Scotland. These are album-level coverage
statements, not places assigned to every selected photograph.

The QDL record gives **1860s–1880s** in its Date field, while its free-text
description says the prints date from the **1860s–1890s**. These are retained
as two source statements, not reconciled into a single exact span and not
assigned to individual photographs. The captions do not give dates for these
seventeen photographs.

QDL says the album forms part of the collection of Sir James Robert Dunlop
Smith (1858–1921), and that there are “strong indications” it was compiled by
Sir Charles Umpherston Aitchison (1832–1896). The graph represents Aitchison
as a **candidate compiler attribution**, not as a confirmed photographer or
creator of every print. Only Canvas 17 names a photographer: Sir John Kirk.
No photographer is inferred for Canvases 1–16.

The captions and descriptions are historical catalogue language. Bracketed
editorial descriptions, original spellings, and folio/surface locators are
preserved. The album description includes colonial-era terms for peoples and
places; the report does not adopt those terms as preferred current names. No
claims about the identities or roles of unnamed people, or the photographer
of an uncredited photograph are added. Beyond the three image derivatives
visually reviewed, image-content statements are limited to the catalogue
captions.
The QDL description's long “Elements” list refers to many other album contents
as well as the selected views. Actors and events named only in those other
captions are not asserted as subjects of these seventeen Canvases.

## Object, events, time, place, and actors

| Evidence | CRM modelling |
|---|---|
| Album “Photo 355/1”; green and brown half-leather binding; album dimensions 498 × 325 × 53 mm | Physical album as `E22 Human-Made Object` / `E84 Information Carrier`; dimensions as three `E54 Dimension` nodes |
| Album contains mounted prints, with the final four album images loose; folios 19r–25r and 55r are cited in the selected labels | Album `P46 is composed of` leaves; each identified leaf `P46 is composed of` the selected physical photograph prints |
| QDL metadata says “Photograph”; album-level process says “Albumen prints” | Every selected print has the AAT photograph type; albumen process is recorded as source-level evidence, not as a separately inspected print-level material claim |
| QDL’s cautious compiler statement | `E13 Attribute Assignment` for the candidate attribution to Aitchison; not a direct photographer assertion |
| “Photographer: Sir John Kirk” on Canvas 17 | A production event for print 17 with Sir John Kirk as the source-identified actor; no date or production place is supplied |
| Date field 1860s–1880s; description says prints 1860s–1890s | Two separately documented `E52 Time-Span` nodes with notes about their different source scopes; neither is applied to an individual Canvas |
| Place names in the captions | `E53 Place` nodes are shown as subjects of the visual items. These are depicted places, not asserted camera positions or production sites. |
| Aitchison’s stated service as Chief Commissioner of Burma (1878–1880) and Lieutenant Governor of Punjab (1882–1887) | Separate `E7 Activity` nodes with year-level time-spans and places; they provide biographical context and are not linked as the production events of the album images |

The full description also states Aitchison’s and Dunlop Smith’s life years and
mentions Beatrice Clementina Aitchison in the family context. The RDF records
their year-level birth/death spans and the stated marriage as an `E7 Activity`
with no invented date or place. It does not create people for every sitter
named in captions of unselected album contents, nor use the family connection
as proof of album ownership or authorship.

## Structure diagram

The diagram shows the main path from the digitised record to the physical
album, each selected print, and its depicted content. It also shows source
documentation and the contextual events. The dotted attribution path signals
QDL's uncertainty, not a confirmed authorship claim.

```mermaid
flowchart LR
    subgraph digital["IIIF digital description"]
        Manifest["Manifest<br/>E73 / D1"]
        Canvas["17 Canvases<br/>D1"]
        Image["Image API service ID<br/>and derivative URL"]
        Manifest -->|"P148 has component"| Canvas
        Canvas -->|"schema:image<br/>rdfs:seeAlso"| Image
    end

    subgraph physical["Physical album and prints"]
        Collection["Dunlop Smith collection<br/>E78"]
        Album["Photo 355/1 album<br/>E22 / E84"]
        Leaf["Selected album leaves<br/>E22"]
        Print["17 mounted photographs<br/>E22 / E84"]
        Condition["Album condition<br/>E3"]
        Material["Materials<br/>E57"]
        Dimension["Album dimensions<br/>E54"]
        Unit["Millimetre<br/>E58"]
        Collection -->|"P46 is composed of"| Album
        Album -->|"P46 is composed of"| Leaf
        Leaf -->|"P46 is composed of"| Print
        Album -->|"P44 has condition"| Condition
        Album -->|"P45 consists of"| Material
        Album -->|"P43 has dimension"| Dimension
        Dimension -->|"P91 has unit"| Unit
    end

    subgraph depiction["Caption, subjects, and places"]
        Visual["Depicted visual content<br/>E36"]
        Caption["Source caption<br/>E41"]
        Subject["Caption-derived subject types<br/>E55"]
        Place["Depicted places<br/>E53"]
        Print -->|"P65 shows"| Visual
        Visual -->|"P1 is identified by"| Caption
        Visual -->|"P2 has type"| Subject
        Visual -->|"P138 represents"| Place
    end

    Manifest -->|"P67 refers to"| Album
    Canvas -->|"P67 refers to"| Print

    subgraph context["Source evidence and historical context"]
        Record["QDL catalogue record<br/>E31"]
        Aitchison["Charles Aitchison<br/>E21 / Wikidata Q147611"]
        Assignment["Candidate compiler attribution<br/>E13"]
        QDL["Qatar Digital Library<br/>E40"]
        Kirk["Sir John Kirk<br/>E21"]
        Production["Production of print 17<br/>E12"]
        Service["Aitchison's service activities<br/>E7"]
        Time["Documented time-spans<br/>E52"]
        Record -->|"P70 documents"| Album
        Record -->|"P70 documents"| Assignment
        Assignment -.->|"P140 assigned attribute to"| Album
        Assignment -->|"P141 assigned"| Aitchison
        Assignment -->|"P177 assigned property"| CompilerRole["Compiler<br/>E55"]
        Assignment -->|"P14 carried out by"| QDL
        Production -->|"P14 carried out by"| Kirk
        Production -->|"P108 has produced"| Print
        Service -->|"P14 carried out by"| Aitchison
        Service -->|"P4 has time-span"| Time
        Service -->|"P7 took place at"| ServicePlaces["Burma / Punjab<br/>E53"]
        Record -->|"P70 documents"| Time
        LifeEvents["Birth / death<br/>E67 / E69"] -->|"P98 / P100"| Aitchison
        LifeEvents -->|"P4 has time-span"| Time
        Marriage["Marriage context<br/>E7"] -->|"P11 had participant"| Beatrice["Beatrice Aitchison<br/>E21"]
        Marriage -->|"P11 had participant"| Dunlop["James R. Dunlop Smith<br/>E21"]
    end
```

In the diagram, `E84` is the information-carrying role of the physical album
and prints; it does not make them digital images. A `Canvas` is a `D1 Digital
Object`, refers to its corresponding physical print with `P67`, and exposes
the image derivative and service identifier using Schema.org and RDFS
properties. The physical print `P65 shows` an `E36 Visual Item`; that visual
content `P138 represents` a place and `P2 has type` caption-derived subjects.
The source caption is modeled as an `E41 Appellation` identifying the visual
item, not as the visual item itself.

## CRM domain and range guide

For a CRM property, **domain** is the expected class at the start of the
arrow, and **range** is the expected class at its end. These are the CRM
semantics; a subclass instance is valid at either end. In OWL, domain and
range can imply types but do not by themselves reject bad data. See the
learning-path explanation of [domain and range](../../learning-path/01-object-oriented-and-event-based.md#domain-and-range-as-if-the-link-exists-the-ends-have-types).

### Digital objects, documentation, and depiction

| Property | Declared domain → range | Use in this graph |
|---|---|---|
| [`P148 has component`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P148) | `E89 Propositional Object` → `E89 Propositional Object` | Manifest → its Canvas information objects |
| [`P67 refers to`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P67) | `E89 Propositional Object` → `E1 CRM Entity` | Manifest → album; Canvas → physical print |
| [`P70 documents`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P70) | `E31 Document` → `E1 CRM Entity` | QDL record → described album, actors, dates, and attribution |
| [`P70i is documented in`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P70) | `E1 CRM Entity` → `E31 Document` | Inverse direction, used from dates and Canvases to the record |
| [`P65 shows`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P65) | `E24 Physical Human-Made Thing` → `E36 Visual Item` | Physical photograph → visual content |
| [`P138 represents`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P138) | `E36 Visual Item` → `E1 CRM Entity` | Visual content → depicted place |
| [`P1 is identified by`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P1) | `E1 CRM Entity` → `E41 Appellation` | Visual item or object → caption or identifier |
| [`P2 has type`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P2) | `E1 CRM Entity` → `E55 Type` | Print → photograph type; visual item → subject type |
| [`P3 has note`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P3) | `E1 CRM Entity` → `E62 String` | Source-qualified notes; the range is a literal string |

`E73 Information Object` (and CRMdig `D1 Digital Object`) is within the
`E89 Propositional Object` domain/range of `P148` and `P67`. This is why the
Manifest-to-Canvas composition uses `P148`; `P46` is instead for physical
composition.

### Physical objects and dimensions

| Property | Declared domain → range | Use in this graph |
|---|---|---|
| [`P46 is composed of`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P46) | `E18 Physical Thing` → `E18 Physical Thing` | Collection → album → leaf → physical print |
| [`P43 has dimension`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P43) | `E70 Thing` → `E54 Dimension` | Album → length, width, and depth |
| [`P44 has condition`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P44) | `E18 Physical Thing` → `E3 Condition State` | Album → condition described by QDL |
| [`P45 consists of`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P45) | `E18 Physical Thing` → `E57 Material` | Album → listed physical materials |
| [`P50 has current keeper`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P50) | `E18 Physical Thing` → `E39 Actor` | Album → British Library |
| [`P90 has value`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P90) | `E54 Dimension` → `E60 Number` | Dimension → numeric measurement literal |
| [`P91 has unit`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P91) | `E54 Dimension` → `E58 Measurement Unit` | Dimension → millimetre |

### Actors, events, and time

| Property | Declared domain → range | Use in this graph |
|---|---|---|
| [`P4 has time-span`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P4) | `E2 Temporal Entity` → `E52 Time-Span` | Births, deaths, and service activities → year-level spans |
| [`P7 took place at`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P7) | `E4 Period` → `E53 Place` | Aitchison's service activity → Burma or Punjab |
| [`P11 had participant`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P11) | `E5 Event` → `E39 Actor` | Marriage context → the two named participants |
| [`P14 carried out by`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14) | `E7 Activity` → `E39 Actor` | Production/service/attribution activity → actor |
| [`P108 has produced`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P108) | `E12 Production` → `E24 Physical Human-Made Thing` | Production event → print 17 |
| [`P98 brought into life`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P98) | `E67 Birth` → `E21 Person` | Birth event → person |
| [`P100 was death of`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P100) | `E69 Death` → `E21 Person` | Death event → person |
| [`P140 assigned attribute to`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P140) / [`P141 assigned`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P141) | `E13 Attribute Assignment` → `E1 CRM Entity` | Candidate compiler assignment → album / Aitchison |
| [`P177 assigned property`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P177) | `E13 Attribute Assignment` → `E55 Type` | Assignment → “compiler” role type |
| [`P82a begin of the begin` / `P82b end of the end`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P82a) | `E52 Time-Span` → `E61 Time Primitive` | Time-span bounds → date literals |

The graph also uses non-CRM properties: `schema:width`, `schema:height`, and
`schema:image` for Canvas data; `rdfs:seeAlso` for the Image API service
identifier; Dublin Core for source and licence links; and SKOS for vocabulary
alignments. They do not use CIDOC CRM domain/range declarations.

### Conservative reconciliation

- **Photograph type:** the QDL type field is mapped to the Getty AAT
  “photographs” concept (`aat:300046300`) as a close match. The graph keeps
  QDL’s type statement and AAT alignment separate.
- **Places:** the source spellings “Bushire”, “Bahrein”, “Jask”, “Muscat”, and
  “Ormuz” are retained as appellations. Wikidata links are used only where
  there is a reasonable place-level match: Bushehr (`Q158928`), Bahrain
  (`Q398`, broad country-level match), Jask (`Q719781`), Muscat (`Q3826`), and
  Hormuz Island (`Q695265`, candidate for the historical caption “Ormuz”).
  “Bahrein” does not locate the pictured forts precisely; “Bassidore Station”
  remains unresolved; and “Zanzibar” is not forced to a city, island, or
  archipelago.
- **Subjects:** the per-image terms in the report are caption-derived local
  concepts (fortification, palace, consulate, town view, minaret, and similar).
  They are not falsely asserted to be exact LCSH, TGM, or Iconclass matches.
  Reconcile each heading against those vocabularies after visual review and
  authority-label verification. Iconclass is not imposed on these architectural
  and topographic views where the caption does not establish a narrative
  subject.

## IIIF resources and rights

The Manifest URI is
<https://www.qdl.qa/en/iiif/81055/vdc_100023281998.0x000001/manifest>. Each
Canvas has an Image API service identifier. The report links to the requested
`full/1200,/0/default.jpg` derivative. Canvas pixel dimensions describe the
digital image matrix; they are **not** measurements of the physical print.

The Manifest’s `license` field points to QDL’s record-sharing anchor
(`...#share`) rather than a standard rights URI. This project does not infer
an open image licence. Consult QDL’s current sharing terms before reusing or
redistributing image files.

## Sources

- Qatar Digital Library, [IIIF Manifest](https://www.qdl.qa/en/iiif/81055/vdc_100023281998.0x000001/manifest), accessed 4 December 2026.
- Qatar Digital Library, [catalogue record](https://www.qdl.qa/en/archive/81055/vdc_100023281998.0x000001), referenced by the Manifest.
- Wikidata, [Charles Umpherston Aitchison (Q147611)](https://www.wikidata.org/entity/Q147611), used as the person identifier supplied for this study.

The repository’s `example.org` project namespace is provisional and must be
replaced before publication.
