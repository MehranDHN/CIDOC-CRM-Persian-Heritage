# 04 – Controlled Vocabularies and Their Role in Linked Data

**Audience**: Scholars and students in the humanities who have read the foundations (01), the four pillars (02), and core patterns (03) and now want to understand how controlled vocabularies turn CRM models into Linked Data.

Controlled vocabularies are essential for indexing and cataloguing Persian cultural heritage. They replace free-text strings with stable, shared identifiers so that data created by different people and institutions can be connected.

This document introduces the main vocabularies used in this learning path and shows how they attach to the object- and event-based patterns you have already seen.

---

## Why Controlled Vocabularies Matter for Linked Data

When two catalogues both write “paper” or “Tabriz” or “Rostam”, a computer cannot be sure they mean the same thing.  
When both use the same identifier from a controlled vocabulary, the link becomes explicit and machine-readable.

In the CIDOC CRM this is normally done with properties such as:

- [`P2 has type`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P2)
- [`P45 consists of`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P45)
- [`P7 took place at`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P7)
- [`P129 is about`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P129)
- [`P67 refers to`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P67)

The vocabulary term (or its URI) becomes the object of the property. This is one of the most direct ways the CRM participates in Linked Data.

## How CRM/OWL and SKOS Fit Together

These standards answer different questions:

- **CIDOC CRM, commonly published as an OWL ontology**, defines classes for kinds of heritage entities and properties for relationships between them.
- **SKOS** describes the controlled concepts used to classify those entities, and groups the concepts into schemes.
- **RDF** is the graph format that lets the model link instances, properties, and vocabulary concepts.

```mermaid
flowchart LR
    Activity["Expedition activity<br/>E7 Activity"]
    Hedin["Sven Hedin<br/>E21 Person"]
    Type["expedition<br/>E55 Type + SKOS Concept"]
    Scheme["Project activity-type scheme<br/>SKOS ConceptScheme"]
    Activity -->|"P14 carried out by<br/>object property"| Hedin
    Activity -->|"P2 has type"| Type
    Type -->|"skos:inScheme"| Scheme
```

In this example, the CRM class says what kind of entity the activity is. The `P2 has type` relationship points to a controlled SKOS concept that gives it a shared category. The concept can also be represented as CRM `E55 Type`, so the controlled term fits directly into a CRM graph.

```turtle
@prefix crm: <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix ex: <https://example.org/cidoc_crm_persian_heritage/entity/> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix vocab: <https://example.org/cidoc_crm_persian_heritage/vocab/> .

ex:expedition_001 a crm:E7_Activity ;
    crm:P14_carried_out_by ex:sven_hedin ;
    crm:P2_has_type vocab:expedition .

vocab:expedition a crm:E55_Type, skos:Concept ;
    skos:inScheme vocab:case_study_types ;
    skos:prefLabel "expedition"@en .
```

An **OWL class** (for example `E7 Activity`) is not the same thing as a **SKOS concept** (for example the controlled term `expedition`). Likewise, an **object property** links resources, while a **datatype property** links a resource to a literal such as a date value. A property's domain and range describe the classes expected on either side; OWL uses them for semantic inference, while explicit validation rules require a validation approach such as SHACL.

## The Main Vocabularies in This Repository

| Vocabulary | Full name / Provider | Best used for | Typical CRM property | Persian relevance |
|------------|----------------------|---------------|----------------------|-------------------|
| **AAT** | Art & Architecture Thesaurus (Getty) | Materials, techniques, object types, styles, architectural features | `P2 has type`, `P45 consists of` | Paper types, pigments, illumination techniques, building parts, etc. |
| **TGN** | Thesaurus of Geographic Names (Getty) | Places (cities, regions, historical names) | `P7 took place at`, `P53 has former or current location` | Tabriz, Isfahan, Shiraz, historical Persian toponyms |
| **Iconclass** | Iconclass (independent / RKD) | Iconographic and narrative subjects | `P129 is about`, `P67 refers to` | Shahnameh scenes, biblical and quranic narratives in Persian painting |
| **Wikidata** | Wikidata | Persons, places, works, concepts, identifiers | Direct URI or alignment properties | Almost everything; excellent coverage of Persian cultural figures and places |
| **CONA** | Cultural Objects Name Authority (Getty) | Works of art and architecture as named entities | Reference / alignment for E22 or E24 | Paintings, manuscripts, buildings that already have CONA records |
| **ULAN** | Union List of Artist Names (Getty) | Artists, patrons, architects | `P14 carried out by` | Calligraphers, painters, architects |

## How to Attach a Vocabulary Term (Conceptual Pattern)

Using the manuscript example from the previous document:

```
E22 Manuscript
    P2 has type          →  AAT term for “manuscript” or “codex”
    P45 consists of      →  AAT terms for “paper”, “ink”, “gold”
    P108 was produced by →  E12 Production
                              P7 took place at → TGN place (e.g. Tabriz)
                              P14 carried out by → ULAN or Wikidata person
    P129 is about        →  Iconclass notation (for a specific painting)
```

Each arrow that points to an external vocabulary creates a Linked Data connection.

## Practical Recommendations for Persian Heritage

1. **Prefer URIs over strings**  
   Whenever possible, use the official URI of the AAT, TGN, Iconclass, or Wikidata item.

2. **Start small**  
   You do not need to classify every detail at the beginning. Adding a few high-value terms (object type, main material, place of production, main subject) already makes the record useful for Linked Data.

3. **Wikidata as a practical hub**  
   Wikidata often provides the easiest bridge between Persian names and international identifiers. It can be used both as a source of identifiers and as a place to align local entities.

4. **Iconclass for narrative art**  
   For illustrated manuscripts and wall paintings, Iconclass is currently one of the most precise tools for subject indexing. It works well alongside the CRM even when the rest of the model stays light.

5. **Keep the CRM structure stable**  
   The object and its events remain the backbone. Vocabulary terms are attached to them; they do not replace the object-oriented and event-based model.

6. **Choose the vocabulary that fits the concept**
   Linked Art uses the Getty AAT as an important shared source for types and concepts, but it does not require AAT for every concept. Use another suitable authority (for example TGN, ULAN, Iconclass, Wikidata, a language authority, or a documented local scheme) when it has better coverage or meaning. Preserve the authority URI, and do not claim an exact equivalence when the match is only approximate.

Linked Art makes these choices within a practical application profile built on a streamlined CIDOC CRM. Its `Type`, `Material`, `Language`, and `MeasurementUnit` concepts provide common patterns; external identifiers can be referenced, and locally described concepts can carry links to external equivalents. This is compatible with the repository's use of CRM `E55 Type` and SKOS, but the representations are not automatically identical. See [07 – Linked Art, RDF, CIDOC CRM, and JSON-LD](07-linked-art-rdf-crm-jsonld.md) for the comparison.

## Case-Study Example: Page Types and Persons

The [Iran 1947 correspondence case study](../examples/iran-1947-correspondence/README.md)
uses a small project `E55 Type` scheme with six SKOS concepts for page
classification: Cover, Blank, Handwriting Note, Newspaper Clipping, Letters,
and Telegrams. These concepts constrain IIIF Canvas types while 697 pages
remain unclassified pending review. Wikidata identifiers for John Le Rougetel,
Ahmad Qavam, and Seyed Zia are kept as separate entity links; file-level
subjects are not copied onto every page.

This illustrates two controlled-vocabulary practices: keep pending values
explicit rather than inventing an “unknown” authority term, and reconcile
local concepts to an external vocabulary only after verifying the target
meaning. The AAT reconciliation for the six local concepts remains open until
the relevant authority records can be checked.

## Relationship to Getty CONA and GVP

- The Getty Vocabulary Program (GVP) publishes AAT, TGN, ULAN and CONA.
- CONA records can serve as ready-made identifiers for cultural objects (E22 / E24).
- Even when you do not use a CONA record, the same Getty vocabularies (AAT, TGN, ULAN) can be applied directly inside your CRM descriptions.

## Next Steps in the Learning Path

- Continue to **05 – Internet Archive and IIIF**, where digital surrogates are linked to the objects and events modelled here.
- Or examine concrete Turtle examples (drawn from related repositories) that show these vocabulary links in practice.
- Later revisions of this document will add more detailed Persian examples and ready-to-copy patterns for each vocabulary.

---

Controlled vocabularies do not change the object-oriented or event-based nature of the CRM. They make the descriptions you create with the CRM shareable and connectable — which is the essence of Linked Data for cultural heritage.
