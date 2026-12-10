# Persian Linked Art model guides

This index organizes the Persian-focused adaptations of Linked Art documentation and worked examples. Use [How to read the guides](how-to-read.md) for the audience, learning approach, JSON-LD and Mermaid conventions, and cautions on interpreting example data.

## Available topics

| Topic | What it covers | Guide |
|---|---|---|
| Objects | Physical cultural objects and the upstream subtopics on production, physical characteristics, aboutness, ownership, rights, digital content, and immovable objects | [Objects: Persian heritage examples](objects.md) |
| Production and destruction | Production activities, technique, contributors, related source objects, and destruction | [Objects guide: production and destruction](objects.md#production-and-destruction) |
| Physical characteristics | Dimensions, materials, color, shape, physical parts, and related statements | [Objects guide: physical characteristics](objects.md#physical-characteristics) |
| Aboutness | Descriptions, visual work, depiction, subjects, and textual/visual content | [Objects guide: aboutness](objects.md#aboutness) |
| Ownership, rights, and digital | Custody/location, rights, and digital representations | [Objects guide: ownership, rights, and digital](objects.md#ownership-rights-and-digital-representations) |
| Immovable objects | Buildings and sites described using the Places patterns | [Objects guide: immovable objects](objects.md#immovable-objects) |
| Smithsonian photograph example | Aboutness patterns applied to a Sevruguin photograph of a Damghan minaret | [JSON-LD and Mermaid example](objects.md#smithsonian-example-sevruguin-photograph-of-a-damghan-minaret) |
| Basic patterns and physical objects | A progressive Hafiz Folio case study: core properties, classifications, names, manuscript context, materials, dimensions, and related content | [Basic Patterns through Persian art examples](basic_pattern.md) |
| Text and documents | The folio's Persian excerpt and poem as linked linguistic records | [Stages 6–8: expand the text](basic_pattern.md#expand-the-text-step-by-step) |
| People and places | Sultan Muhammad, authority alignment, and Isfahan as a separate place record | [Stages 9–11: associated people and places](basic_pattern.md#add-associated-people-and-places) |
| Statements, sets, and production | Descriptive statements, conceptual collection membership, time spans, and production roles | [Stages 12–15: further patterns](basic_pattern.md#further-linked-art-patterns) |
| Digital objects and IIIF | The IIIF manifest as a digital object linked to the visual content | [Stage 16: IIIF manifestation](basic_pattern.md#add-the-iiif-manifestation-as-a-digitalobject) |
| Standalone JSON-LD examples | Small records for a manuscript page, seal impression, person, place, telegram, and photograph set | [Linked Art examples](../README.md#files) |

## Suggested reading order

1. [How to read the guides](how-to-read.md)
2. [Objects: Persian heritage examples](objects.md) for the source-aligned topic map and current evidence notes
3. [Basic Patterns through Persian art examples](basic_pattern.md), stages 1–5, to build the Hafiz Folio physical-object record
4. The text, people, place, collection, production, and IIIF topics above, following stages 6–16 or jumping to the relevant pattern
5. [Linked Art examples](../README.md) for separate, compact entity records
6. [Chapter 07: Linked Art, RDF, CIDOC CRM, and JSON-LD](../../../learning-path/07-linked-art-rdf-crm-jsonld.md) for the broader comparison and workflow context

## Structure and future topics

The `model/` directory contains orientation and model-topic guides. The current Hafiz Folio guide keeps related patterns together so readers can follow one record as it becomes more detailed. As the material expands, substantial topics can move into their own articles; keep the topic index as the entry point and link each article to relevant examples and neighboring topics.

The upstream Linked Art site remains the authority for complete model and API documentation. This directory is a selective, Persian-focused learning adaptation, not a complete reproduction of that documentation.
