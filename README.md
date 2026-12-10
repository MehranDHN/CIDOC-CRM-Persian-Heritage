# Learn CIDOC CRM with Persian Cultural Heritage Examples

**Learning CIDOC CRM through Persian art, architecture, and history**  
Beginner-friendly visual introductions to entities, events, RDF, CRM, Linked Art, JSON-LD, OWL, SKOS, and linked cultural-heritage data.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![CIDOC CRM](https://img.shields.io/badge/CIDOC-CRM%207.x-blue)](https://cidoc-crm.org/)
[![IIIF](https://img.shields.io/badge/IIIF-Presentation%203.0-green)](https://iiif.io/)
[![Internet Archive](https://img.shields.io/badge/Internet%20Archive-IIIF-orange)](https://archive.org/)

---

## Vision

Most formal CIDOC CRM documentation and published examples remain strongly oriented toward Western cultural heritage. This creates a practical barrier for students, cataloguers, researchers, and cultural institutions working with Persian, Iranian, and broader Persianate material.

This repository provides a progressive learning path that:

- Introduces the **object-oriented** and **event-centric** nature of the CIDOC CRM using concrete Persian examples, including Event, Time, Place, and Actor, and how perdurants trace change of state on endurants.
- Explains core Digital Humanities data concepts visually, without assuming prior RDF or ontology experience.
- Introduces **Linked Art** as a cultural-heritage application profile built on a streamlined CIDOC CRM, and explains how its JSON-LD model can complement the repository's RDF/Turtle examples.
- Treats **indexing and cataloguing** of Persian cultural heritage as the core practical goal.
- Demonstrates systematic use of established controlled vocabularies (**AAT**, **TGN**, **Iconclass**) and **Wikidata** as a knowledge base.
- Shows how the **Internet Archive** (especially its IIIF service) can serve as a low-barrier participation platform for making currently inaccessible or under-documented resources available and linked.

The aim is to make CRM modelling approachable, culturally relevant, and immediately usable for Persian heritage work.

## Learning Path

The materials are organised as a progressive path. Start here:

| # | Document | Focus |
|---|----------|-------|
| **1** | [Object-Oriented and Event-Based Foundations](learning-path/01-object-oriented-and-event-based.md) | Visual introduction to entities, events, RDF triples, first-order logic, cardinality (quantification), domain/range, OWL, and SKOS |
| **2** | [Events, Time, Place, and Actors](learning-path/02-events-time-place-actors.md) | Four CRM pillars; events as change of state; endurants and perdurants |
| **3** | [Core Persian Heritage Patterns](learning-path/03-core-persian-examples.md) | Reusable patterns for manuscripts, architecture, persons, iconography, and seals |
| **4** | [Controlled Vocabularies and Linked Data](learning-path/04-controlled-vocabularies.md) | How CRM/OWL models and SKOS vocabularies work together with AAT, TGN, Iconclass, Wikidata, and CONA |
| **5** | [Internet Archive and IIIF](learning-path/05-internet-archive-and-iiif.md) | Using IA + IIIF as a participation layer for digital surrogates |
| **6** | [From Examples to Practice](learning-path/06-from-examples-to-practice.md) | Minimal Turtle patterns, SPARQL starters, and contribution checklist |
| **7** | [Linked Art, RDF, CIDOC CRM, and JSON-LD](learning-path/07-linked-art-rdf-crm-jsonld.md) | Linked Art's model and API, source-to-graph workflows, collections, and JSON-LD; practical JSON-LD examples in `linked-art/examples/` |

Each section can be read independently, but they are designed to be followed in order. The [Sven Hedin case study](examples/sven-hedin/README.md) applies Event, Time, Place, and Actor: Hedin is one endurant; birth, expeditions, and productions are perdurants that change his state. The second worked example, the [TÜYEK Seal Database case study](examples/tuyek-seals/README.md), uses a curated set of 40 records to distinguish a seal impression on a manuscript leaf from the page and from their IIIF images. Its [generated report](examples/tuyek-seals/report.md) demonstrates another human-readable projection of the RDF graph. The third, the [QDL Aitchison Album case study](examples/aitchison-album/README.md), models 17 photographic Canvases, their album and leaf context, image subjects, and cautious compiler attribution. The fourth, [Iran 1947 correspondence](examples/iran-1947-correspondence/README.md), models the QDL file's 702 supplied Canvases, controlled page typing, and a telegram transcription/event example prepared for further human enrichment. Its [Linked Art comparison](examples/iran-1947-correspondence/linked-art-report.md) contrasts the 702-Canvas QDL Manifest with the TÜYEK source Collection of 3,600 Manifests.

The [Linked Art examples directory](linked-art/examples/README.md) provides six illustrative JSON-LD records for Persian heritage — a manuscript page, a seal impression, a person, a place, a telegram, and a set of photographs — each with notes on the CRM mapping decisions. The [Persian Linked Art model index](linked-art/examples/model/README.md) organizes the topic guides; its [How to Read article](linked-art/examples/model/how-to-read.md) explains how to use them, the [Objects guide](linked-art/examples/model/objects.md) maps the source chapter to Persian examples, and the progressive [Hafiz Folio guide](linked-art/examples/model/basic_pattern.md) develops a single record step by step. These are teaching sketches using the provisional `example.org` namespace; replace it with a project-controlled namespace before publication.

## Repository Structure

```
CIDOC-CRM-Persian-Heritage/
├── README.md
├── learning-path/
│   ├── 01-object-oriented-and-event-based.md
│   ├── 02-events-time-place-actors.md
│   ├── 03-core-persian-examples.md
│   ├── 04-controlled-vocabularies.md
│   ├── 05-internet-archive-and-iiif.md
│   ├── 06-from-examples-to-practice.md
│   └── 07-linked-art-rdf-crm-jsonld.md
├── examples/
│   ├── sven-hedin/
│   │   ├── README.md
│   │   ├── report.md
│   │   └── sven-hedin.ttl
│   ├── tuyek-seals/
│   │   ├── README.md
│   │   ├── report.md
│   │   └── tuyek-seals.ttl
│   ├── aitchison-album/
│   │   ├── README.md
│   │   ├── report.md
│   │   └── aitchison-album.ttl
│   └── iran-1947-correspondence/
│       ├── README.md
│       ├── report.md
│       ├── linked-art-report.md
│       ├── linked-art-example.jsonld
│       ├── page-type-shapes.ttl
│       └── iran-1947-correspondence.ttl
├── controlled-vocabularies/
│   └── case_study_types.ttl
├── scripts/
│   ├── README.md
│   └── rdf_to_markdown_report.py
├── linked-art/
│   ├── examples/
│   │   ├── README.md
│   │   ├── 01-persian-manuscript-page.jsonld
│   │   ├── 02-persian-seal-impression.jsonld
│   │   ├── 03-person-sven-hedin.jsonld
│   │   ├── 04-place-tabas.jsonld
│   │   ├── 05-telegram-561.jsonld
│   │   ├── 06-qajar-photograph-set.jsonld
│   │   └── model/
│   │       ├── README.md
│   │       ├── how-to-read.md
│   │       ├── objects.md
│   │       └── basic_pattern.md
├── queries/
│   ├── sven-hedin-report/
│   ├── tuyek-seals-report/
│   ├── aitchison-album-report/
│   └── iran-1947-correspondence-report/
├── internet-archive-iiif/
├── turtle/
```

## Core Principles

- **Object-oriented**: Every physical or conceptual thing has a persistent identity ([`E22 Human-Made Object`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E22), [`E24 Physical Human-Made Thing`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E24), [`E73 Information Object`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E73), [`E77 Persistent Item`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E77)).
- **Event-centric**: An event is a change of state in cultural, social, or physical phenomena in a specific space and time. Production, modification, use, and documentation are perdurants ([`E2 Temporal Entity`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E2): [`E12 Production`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E12), [`E11 Modification`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E11), [`E7 Activity`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7), [`E65 Creation`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E65)) attached to those endurants.
- **Controlled vocabularies first**: Prefer AAT, TGN, Iconclass, and Wikidata over free-text strings whenever possible.
- **Digital surrogates as first-class citizens**: IIIF Collections, Manifests, and Canvases (from Internet Archive and institutional repositories) are kept distinct from the cultural objects they describe or show.
- **Minimal but expandable**: Start with a small, correct core and extend only when necessary.

## Shared Model and URI Conventions

All case studies use the CIDOC CRM as their common ontology. Reusable project terms are published as `E55 Type` concepts in the [shared case-study vocabulary](controlled-vocabularies/case_study_types.ttl), rather than being recreated inside each example. Project-controlled URI identifiers use underscores; official CRM and external authority URIs retain their canonical spelling. The `example.org` base used in the starter files is provisional and must be replaced with a project-controlled namespace before publication. [Linked Art](https://linked.art/model/) is introduced as a complementary application profile over a streamlined CIDOC CRM; it can guide a JSON-LD exchange view without replacing these Turtle graphs or the repository's source-specific modelling.

## Controlled Vocabularies

| Vocabulary | Primary Use in This Repository | Typical CRM Properties |
|------------|--------------------------------|------------------------|
| **AAT** | Materials, techniques, object types, architectural features | `P2 has type`, `P45 consists of` |
| **TGN** | Places (cities, regions, historical toponyms) | `P7 took place at`, `P53 has former or current location` |
| **Iconclass** | Narrative and iconographic subjects (especially painting and manuscript illumination) | `P129 is about`, `P67 refers to` |
| **Wikidata** | Persons, places, works, identifiers, and cross-links | Direct URIs + alignment properties |

## Internet Archive & IIIF

IIIF is positioned as a practical participation layer, through Internet Archive and institutional collections:

- Existing digitised materials can be referenced via IIIF Collections, Manifests, and Canvases.
- Contributors can upload currently inaccessible resources to the Internet Archive and then describe them with CRM-aligned metadata.
- A lightweight workflow connects IA identifiers to CRM entities without requiring a full institutional repository.

See the `internet-archive-iiif/` directory for details.

## Quick Start

1. Begin with [01 – Object-Oriented and Event-Based Foundations](learning-path/01-object-oriented-and-event-based.md).
2. Continue through the learning path in order (documents 02–06).
3. Examine the [Sven Hedin case study](examples/sven-hedin/README.md) and its [Turtle model](examples/sven-hedin/sven-hedin.ttl).
4. Compare it with the [TÜYEK Seal Database case study](examples/tuyek-seals/README.md) and its [Turtle model](examples/tuyek-seals/tuyek-seals.ttl), which includes the source IIIF Collection and its selected Manifests.
5. Explore the [QDL Aitchison Album case study](examples/aitchison-album/README.md), its [17-Canvas report](examples/aitchison-album/report.md), and its [Turtle model](examples/aitchison-album/aitchison-album.ttl).
6. Explore the [Iran 1947 correspondence case study](examples/iran-1947-correspondence/README.md), its [report](examples/iran-1947-correspondence/report.md), and its [702-Canvas Turtle model](examples/iran-1947-correspondence/iran-1947-correspondence.ttl).
7. Optionally render other views with [`scripts/rdf_to_markdown_report.py`](scripts/rdf_to_markdown_report.py).
8. Use the contribution checklist in document 06 if you wish to add material.

## Contributing

Contributions are welcome, especially:

- Additional well-documented Persian examples (with Turtle).
- Improvements to the learning path materials.
- Alignments with additional controlled vocabularies or ontologies.
- Translations or bilingual (Persian/English) explanations.
- Practical workflows for other digitisation platforms.

Please open an issue or pull request. When adding examples, prefer small, complete, and clearly commented Turtle files over large incomplete models.

## Related Resources

- [CIDOC CRM](https://cidoc-crm.org/)
- [Getty AAT](https://www.getty.edu/research/tools/vocabularies/aat/)
- [Getty TGN](https://www.getty.edu/research/tools/vocabularies/tgn/)
- [Iconclass](https://iconclass.org/)
- [Wikidata](https://www.wikidata.org/)
- [Internet Archive IIIF](https://archive.org/services/docs/api/iiif.html)
- [IIIF Presentation API](https://iiif.io/api/presentation/3.0/)
- [Linked Art Model 1.0](https://linked.art/model/)
- [Linked Art API 1.0](https://linked.art/api/1.0/)
- [Linked Art textual documents](https://linked.art/model/document/)
- [Linked Art collections and sets](https://linked.art/model/collection/)
- [Linked Art specification and examples repository](https://github.com/linked-art/linked.art)
- [Linked Art examples for Persian heritage](linked-art/examples/README.md) — illustrative JSON-LD records for a manuscript, seal, person, place, telegram, and set
- [CIDOC CRM periodic table](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E1)
- [OntoME CIDOC CRM version 7.1.3](https://ontome.net/namespace/188)
- [Linked Art](https://linked.art/model/)

## License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).

---

**Status**: Early public draft — learning path and first examples under active development.
