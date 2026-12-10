# How to read the Persian Linked Art guides

This documentation is for people who describe, study, or build systems for Persian and Persianate cultural heritage: collection cataloguers, humanities researchers, data modellers, and software developers. It introduces Linked Art through culturally relevant examples while keeping the modelling choices visible and reviewable.

The guides are learning aids, not substitutes for the [official Linked Art model](https://linked.art/model/) or a collection's authoritative catalogue. They explain how to adapt Linked Art patterns, not how to assert unverified historical or material facts. Check the linked sources and local cataloguing evidence before reusing a claim in production data.

## Find your way around

Start at the [Persian Linked Art model index](README.md). It links to available topic guides and their worked examples. The current guide, [Basic Patterns through Persian art examples](basic_pattern.md), follows one Hafiz Folio record as it grows: first the physical manuscript page, then its names, classifications, materials and dimensions, text, associated people and place, and digital representation.

Use the guide in one of these ways:

- **New to Linked Art:** Read this page, then follow the numbered Hafiz Folio stages in order.
- **Looking for a pattern:** Use the index to jump to a topic and compare its JSON-LD with its Mermaid diagram.
- **Comparing models:** Read the repository's [Linked Art, RDF, CIDOC CRM, and JSON-LD chapter](../../../learning-path/07-linked-art-rdf-crm-jsonld.md), then use the examples to see how individual modelling decisions look in practice.

As the guide collection grows, topic articles may be read independently. Each article should state its purpose and prerequisites, link to related topics, and appear in the model index.

## How to read an example

Each worked section pairs a JSON-LD snippet with a Mermaid diagram:

1. Read the short explanation first. It describes the modelling decision and flags assumptions or evidence that still needs checking.
2. In the JSON-LD, identify the record's `id`, `type`, and `_label`. These respectively identify the entity, give its Linked Art class, and provide a human-readable developer-facing label.
3. Follow properties such as `classified_as`, `identified_by`, `made_of`, `carries`, and `produced_by` to see how the entity relates to concepts and other records. A linked entity is not the same thing as a literal string on the current record.
4. Read the Mermaid arrows as the same properties shown in the JSON-LD. The arrow label is the property; the target node represents the referenced entity or value. Node styles distinguish entity or concept categories, identifiers, JSON-LD `type` values, and literals. The document-level `@context` is omitted from diagrams.
5. Check the cited vocabulary or authority record and the notes about uncertainty before reusing an example.

The diagrams are hand-maintained teaching views, not generated visualizations. They are intended to reflect the structure and values of their adjacent snippets. When an example changes, update and validate its diagram as well.

## Keep these distinctions in mind

- **Physical object and content:** A manuscript folio is a `HumanMadeObject`; its image can be a `VisualItem`, and text carried by it can be a `LinguisticObject`. The content is not the physical carrier.
- **Type and classification:** The JSON-LD `type` names the Linked Art class, such as `HumanMadeObject` or `Person`. `classified_as` supplies a concept, often from a vocabulary such as Getty AAT.
- **Label and name:** `_label` is a single convenient label for people reading the record. A language-specific name is represented with `identified_by` and `Name`.
- **Authority and assertion:** An AAT, TGN, or Wikidata URI identifies an authority record; it does not by itself prove that the authority's subject is correctly connected to the example. Follow the evidence and attribution notes.
- **Measurement and digital image:** Physical dimensions describe the object. IIIF canvas dimensions are pixel dimensions of a digital resource, not measurements of the physical folio.
- **Example and catalogue record:** `example.org` identifiers and explicitly marked illustrative content are placeholders. Replace them with project-controlled identifiers and verified data before publication.

## Use the guides effectively

Treat each example as a modelling exercise:

- Ask what real-world entity each JSON-LD node represents.
- Ask why a relationship is used, and whether the evidence supports it.
- Compare the compact JSON-LD structure with the repository's CIDOC CRM and RDF/Turtle discussions.
- Extend the example one supported detail at a time; do not infer missing facts merely to make a record look complete.
- When adapting or contributing a pattern, preserve source citations, document uncertainty, and update the index.

For complete specifications, API guidance, and patterns beyond the scope of these adaptations, consult the [Linked Art model documentation](https://linked.art/model/), [Linked Art API 1.0](https://linked.art/api/1.0/), and the [Linked Art project repository](https://github.com/linked-art/linked.art).
