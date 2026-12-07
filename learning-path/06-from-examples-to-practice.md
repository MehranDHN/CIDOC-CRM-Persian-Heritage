# 06 – From Examples to Practice

**Audience**: Scholars, students, and practitioners who have followed the learning path and now want reusable patterns, queries, and contribution templates they can adapt.

This document collects practical starting points from the [Sven Hedin](../examples/sven-hedin/README.md), [TÜYEK seal](../examples/tuyek-seals/README.md), [Aitchison Album](../examples/aitchison-album/README.md), and [Iran 1947 correspondence](../examples/iran-1947-correspondence/README.md) case studies. The focus is on small, correct, and reusable pieces rather than large complete models. For a comparison of RDF, CIDOC CRM, Linked Art, and JSON-LD, see [07 – Linked Art, RDF, CIDOC CRM, and JSON-LD](07-linked-art-rdf-crm-jsonld.md).

---

## 1. Minimal Reusable Patterns

### Pattern A – Object + Production Event + Vocabulary Links
```turtle
@prefix crm: <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix aat: <http://vocab.getty.edu/aat/> .
@prefix tgn: <http://vocab.getty.edu/tgn/> .
@prefix wd:  <http://www.wikidata.org/entity/> .

<https://example.org/cidoc_crm_persian_heritage/entity/manuscript_001> a crm:E22_Human-Made_Object ;
    crm:P2_has_type aat:300026877 ;          # manuscript (example AAT term)
    crm:P108_was_produced_by <https://example.org/cidoc_crm_persian_heritage/event/production_001> .

<https://example.org/cidoc_crm_persian_heritage/event/production_001> a crm:E12_Production ;
    crm:P7_took_place_at tgn:7000000 ;       # replace with real TGN place
    crm:P14_carried_out_by wd:Q000000 ;      # replace with real Wikidata person
    crm:P4_has_time-span <https://example.org/cidoc_crm_persian_heritage/timespan/1520s> .
```

### Pattern B – Linking an Internet Archive IIIF Resource
```turtle
@prefix crm: <http://www.cidoc-crm.org/cidoc-crm/> .

<https://example.org/cidoc_crm_persian_heritage/entity/manuscript_001> a crm:E22_Human-Made_Object ;
    crm:P138_represents <https://example.org/cidoc_crm_persian_heritage/digital/ia_manifest_001> .  # or a more precise surrogate property

<https://example.org/cidoc_crm_persian_heritage/digital/ia_manifest_001> a crm:E73_Information_Object ;
    crm:P2_has_type <http://vocab.getty.edu/aat/300264578> ;  # digital image (example)
    # Link to actual Internet Archive IIIF Manifest URL in documentation or via a dedicated property
    .
```

(These are intentionally minimal. Real examples will replace the placeholder URIs with terms and identifiers taken from actual Persian heritage material.)

### Pattern C – Source IIIF Collection, Page, and Seal Impression

Keep the source IIIF Collection, its Manifest, the physical page, and the
seal impression as separate things. In plain language: the page bears the
impression, while IIIF provides digital views of each.

```turtle
@prefix crm: <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix crmdig: <http://www.cidoc-crm.org/cidoc-crm/CRMdig/> .
@prefix dcterms: <http://purl.org/dc/terms/> .

<https://muhur.yek.gov.tr/iiif/koleksiyon/muhurler.json>
    a crmdig:D1_Digital_Object .

<https://muhur.yek.gov.tr/iiif/muhur/yekmu0001/manifest.json>
    a crmdig:D1_Digital_Object ;
    dcterms:isPartOf
        <https://muhur.yek.gov.tr/iiif/koleksiyon/muhurler.json> .

<https://example.org/entity/manuscript_00057>
    a crm:E22_Human-Made_Object ;
    crm:P46_is_composed_of <https://example.org/entity/folio_00057_1a> .

<https://example.org/entity/folio_00057_1a>
    a crm:E22_Human-Made_Object ;
    crm:P56_bears_feature <https://example.org/entity/seal_impression_0001> .

<https://example.org/entity/seal_impression_0001>
    a crm:E26_Physical_Feature .
```

The example uses a candidate impression because the database record and
Manifest identify a seal and a manuscript page, but do not establish that a
separate seal matrix survives. See the [complete case-study Turtle](../examples/tuyek-seals/tuyek-seals.ttl)
for the selected records and the page/seal Canvases.

### Pattern D – Institutional Manifest, Canvas Inventory, and Pending Classification

Keep a Manifest, its ordered Range, and 702 supplied Canvases as separate
digital resources. Assign page types only when evidence supports them; retain
the absence of a type as a review state rather than a guessed “unknown” value.

```turtle
@prefix crm: <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix crmdig: <http://www.cidoc-crm.org/cidoc-crm/CRMdig/> .

<https://example.org/entity/qdl_manifest_1947>
    a crmdig:D1_Digital_Object ;
    crm:P148_has_component <https://example.org/entity/canvas_577> .

<https://example.org/entity/canvas_577>
    a crmdig:D1_Digital_Object ;
    crm:P2_has_type <https://example.org/vocab/telegrams> .
```

The [complete correspondence graph](../examples/iran-1947-correspondence/iran-1947-correspondence.ttl)
preserves source sequence and folio identifiers separately, and the
[SHACL shapes](../examples/iran-1947-correspondence/page-type-shapes.ttl)
require review of unclassified Canvases while restricting assigned types to
the six-term scheme.

## 2. Rendering human-readable output from the graph

CRM RDF is not bound to one display. The same typed nodes can be projected into a narrative, a timeline, an illustrated catalogue, or a register reading. The Sven Hedin case study includes a Python projection that writes Markdown, including images already linked as `crmdig:D1 Digital Object` resources:

```bash
python -m pip install -r requirements.txt
python scripts/rdf_to_markdown_report.py --online --view illustrated
python scripts/rdf_to_markdown_report.py --view timeline --output -
```

The generated [illustrated report](../examples/sven-hedin/report.md) is a complement to the [modelling notes](../examples/sven-hedin/README.md). Change the SPARQL lenses to emit HTML, a map list, or another layout; leave the Turtle as the source of truth. See [`scripts/README.md`](../scripts/README.md).

## 3. Useful SPARQL Query Starting Points

### Find all production events and their places
```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>

SELECT ?object ?event ?place
WHERE {
  ?object crm:P108_was_produced_by ?event .
  ?event crm:P7_took_place_at ?place .
}
```

### Find objects linked to a specific Iconclass notation or Wikidata item
```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>

SELECT ?object ?subject
WHERE {
  ?object crm:P129_is_about ?subject .
  # FILTER or VALUES can be added for specific Iconclass or Wikidata URIs
}
```

## 4. Contribution Checklist

When you add a new example (especially one based on material from your other repositories or a new Internet Archive upload), try to include:

- [ ] Clear identification of the persistent object (E22, E24, E73…)
- [ ] At least one event (usually production or modification)
- [ ] One or more controlled vocabulary links (AAT, TGN, Iconclass, Wikidata…)
- [ ] Link to digital surrogate if available (Internet Archive IIIF Manifest or Canvas)
- [ ] Keep the source IIIF Collection distinct from any smaller project selection
- [ ] Distinguish the physical page and seal impression from their IIIF Canvases
- [ ] Short human-readable explanation
- [ ] Valid Turtle or another RDF serialization, such as JSON-LD, when useful to the audience or exchange workflow
- [ ] If publishing Linked Art JSON-LD, check that the record follows the intended Linked Art model/API profile; changing serialization alone does not make a record conformant

## 5. Suggested Directory Usage

| Location | Purpose |
|----------|---------|
| `turtle/` | Small, self-contained `.ttl` files implementing the patterns above |
| `examples/` | One folder per worked example (Markdown explanation + Turtle) |
| `queries/` | SPARQL queries that can be run against the example data |
| `scripts/` | Projections from CRM RDF into human-readable output (Markdown report) |
| `internet-archive-iiif/` | Focused notes and workflows for IA contributions |

## 6. How This Section Will Grow

- The [Sven Hedin case study](../examples/sven-hedin/README.md) is the first worked example, with a corresponding [Turtle model](../examples/sven-hedin/sven-hedin.ttl) and an [illustrated report](../examples/sven-hedin/report.md) generated from that graph.
- The [TÜYEK Seal Database case study](../examples/tuyek-seals/README.md) is the second worked example, with a [Turtle model](../examples/tuyek-seals/tuyek-seals.ttl) that records its source IIIF Collection and a curated 40-record sample.
- The [QDL Aitchison Album case study](../examples/aitchison-album/README.md) is the third worked example, with an album/leaf/photograph structure and a 17-Canvas report.
- The [Iran 1947 correspondence case study](../examples/iran-1947-correspondence/README.md) is the fourth worked example, with 702 Canvases, pending page classification, source-reported events, and SPARQL projections.
- Bilingual (Persian/English) versions of key explanations can be introduced.
- Additional patterns (ownership histories, architectural modification sequences, etc.) will be included as they are developed.
- Validation shapes (SHACL) may be added later if lightweight quality control becomes useful.

## Closing Note on the Learning Path

You have now seen:

1. The object-oriented and event-based foundations of the CIDOC CRM
2. How the CRM defines Event, Time, Place, and Actor
3. Core modelling patterns for Persian heritage
4. The role of controlled vocabularies in Linked Data
5. How Internet Archive + IIIF can serve as a participation layer
6. Practical patterns and contribution habits
7. How Linked Art packages a CIDOC CRM-based profile and JSON-LD exchange pattern

These seven parts form a coherent starting point. Each section can now be revised and enriched independently while the overall structure remains stable.

---

**Next practical actions**
- Add the first real examples (from your other repositories) into `examples/` and `turtle/`.
- Test the minimal patterns with a triple store or RDF tool of your choice.
- Render a human-readable view from CRM RDF with `scripts/rdf_to_markdown_report.py`.
- Invite others to contribute additional Persian examples following the checklist above.
