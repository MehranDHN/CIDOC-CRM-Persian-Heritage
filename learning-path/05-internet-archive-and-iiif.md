# 05 – Internet Archive and IIIF as a Participation Layer

**Audience**: Scholars, students, and practitioners in the humanities who want to make Persian cultural heritage material more accessible and to describe it with the CIDOC CRM.

The Internet Archive (IA) offers a practical, low-barrier way to publish digitised resources that are otherwise inaccessible or scattered. Its IIIF service makes those resources citable and reusable. This document shows how IA + IIIF can be combined with the object-oriented and event-based modelling you have already learned.

IIIF is also used by cultural institutions to publish their own collections. The same ideas apply whether a Manifest comes from Internet Archive or an institutional IIIF server.

IIIF describes and presents digital resources; it is not, by itself, the catalogue model for the heritage objects or archival content shown. Linked Art can provide a complementary CRM-based data profile and JSON-LD exchange format. See [07 – Linked Art, RDF, CIDOC CRM, and JSON-LD](07-linked-art-rdf-crm-jsonld.md) for the distinction between IIIF Collections, CRM collections, and Linked Art Sets.

---

## Why Internet Archive Matters for This Learning Path

Many important Persian manuscripts, documents, photographs, and publications remain difficult to access. The Internet Archive allows individuals and institutions to upload material and immediately receive:

- A stable identifier
- A IIIF Manifest and Canvases
- Public access without a per-viewer fee, subject to the item's rights, Internet Archive's terms, and service availability

Once a resource is on the Internet Archive, it can be described with CRM-aligned metadata and linked to controlled vocabularies. This turns a simple upload into a contribution to Linked Data.

## Internet Archive as a Shared, Harvestable Repository

Internet Archive provides both IIIF resources for presentation and machine-readable
item metadata through its metadata service. Because these services are publicly
accessible without a per-request fee, they can be useful inputs to repeatable
research and preservation pipelines: a pipeline can discover or receive item
identifiers, retrieve metadata and IIIF Manifests, and map the results into a
National Archive's catalogue or repository.

This makes IA a potential shared access and harvesting layer, not a substitute
for a National Archive's own preservation responsibilities, authoritative
catalogue, or access policy. Public availability is not a guarantee of
permanence, completeness, or unrestricted reuse. A harvesting workflow should
respect IA's current terms and service guidance, retain source identifiers and
provenance, record retrieval dates, and handle unavailable or changed records.
The National Archive should preserve its own copy when it has the rights and
mandate to do so.

## Agree a Resource Policy and a Small Metadata Profile

Before scaling uploads or harvesting, agree a negotiable cataloguing policy
with contributors, collection holders, communities, and the receiving archive.
The policy should explain how each resource type is identified, described,
digitised, rights-reviewed, and exposed through IIIF. A shared core makes
records comparable, while type-specific guidance captures what matters for
each format:

| Resource type | Useful type-specific guidance |
|---|---|
| Calligraphy | Script, language, calligrapher when known, writing surface, and whether the record describes a work or a particular page |
| Vintage images | Photographer when known, approximate date, depicted subjects or place, and the distinction between the print and its digital image |
| Manuscripts | Work and copy distinctions, language and script, extent, foliation or pagination, and known provenance |
| Oral history | Speaker and interviewer (with consent), language, recording date, duration, transcript or time-aligned captions, and access restrictions |
| Maps | Cartographer when known, geographic coverage, scale, orientation, date, and map sheet or series relationships |
| Albums | Album and component-image relationships, sequence, captions or inscriptions, and whether the order is original or curated |

Use a lightweight, documented, CRM-aligned metadata profile rather than
expecting every contributor to implement the full CIDOC CRM. CRM can help
negotiate a shared data structure: agree on the meaning of each field and map
it to a CRM class or property, while allowing local labels and resource-specific
fields. For each field, document its definition, CRM mapping, data type,
repeatability, requiredness by resource type, controlled value source, and how
unknown or inapplicable values are represented. This makes the agreement
machine-actionable and easier to revise as contributors and use cases grow.

For example, the shared core might require a persistent record identifier,
title or supplied label, resource type, source/provenance, rights and access
statement, and a link to the IIIF Manifest when one exists. Creator, date,
language/script, place, subjects, physical description, transcription, and
related-object links can be optional in the general profile but required for
particular resource types where appropriate. Define how repeatable values,
languages, and unknown values are encoded so that "not known" is not confused
with "not applicable."

Map this shared profile to the relevant IIIF Presentation API fields and
resources, and link richer CRM/RDF descriptions with a stable `seeAlso` or
equivalent reference. The profile supports consistent harvesting and validation;
IIIF remains the interoperable presentation layer, not a complete catalogue
ontology. A small set of explicit required and optional fields can therefore
make a repository more uniform and machine-accessible without flattening the
differences between calligraphy, photographs, manuscripts, oral histories,
maps, and albums.

### A Common E1-Level Metadata Kernel

A useful starting point for that shared profile is the CIDOC CRM `E1 Entity`
pattern: every described entity can have an identifier, an appellation, a
type, and a note. These are not four interchangeable text fields; their CRM
relationships give each value a distinct meaning:

| Shared field | CRM mapping | Policy consideration |
|---|---|---|
| Persistent identifier | `E1` — `P1 is identified by` — `E42 Identifier` (a kind of `E41 Appellation`) | Assign identifiers in a namespace controlled by the repository and define their persistence and uniqueness rules. Keep source-system identifiers as identifiers too; do not silently replace them. |
| Appellation or title | `E1` — `P1 is identified by` — `E41 Appellation` | Allow preferred, alternate, original-script, and transliterated forms as appropriate; record language/script where available. An appellation need not be globally unique. |
| Type | `E1` — `P2 has type` — `E55 Type` | Reconcile to suitable authority concepts, such as AAT, Wikidata, LCSH, Thesaurus for Graphic Materials (TGM), or Iconclass. Choose the authority that fits the concept and preserve its URI; assert exact or close mappings only when their meanings warrant it. |
| Note or description | `E1` — `P3 has note` — `E62 String` | Use for concise clarification or contextual notes, not as a substitute for structured, searchable fields such as date, creator, language, or rights. |

This kernel can give every resource a minimum shared description while
type-specific profiles add fields for manuscripts, maps, oral histories, and
other formats. The CRM mapping supplies stable semantics for exchange; the
negotiated profile still specifies which values are required, repeatable, and
validated for each type.

## How CIDOC CRM Can Help Unify the Descriptions

In my view, CIDOC CRM can help shape the negotiable field policy as well as
provide a shared semantic layer beneath resource-specific cataloguing rules.
It is not one form that every collection must fill in identically: its classes
and properties offer common concepts against which contributors can define
their fields, discuss their meaning, and agree on mappings. A manuscript,
photograph, map, or oral-history recording can retain specialist description
while expressing comparable facts about objects or works, people and
organisations, events, places, times, subjects, and relationships.

The model also helps prevent important distinctions from being collapsed. For
example, a physical manuscript, the intellectual work it carries, its digital
scan, and a transcript are related but are not the same resource. CRM and
extensions such as CRMdig provide ways to represent these entities and their
relationships; IIIF can then present the digital object as a Manifest with
Canvases and annotations. Local metadata fields can be mapped to this shared
model, so that one repository's "interviewer" or "cartographer" field is
understood as a role played by an actor in the relevant activity, without
requiring every resource type to expose those fields.

CRM does not prescribe a complete catalogue schema or decide which fields are
mandatory, so contributors still negotiate requiredness and local practice in
the application profile. A pipeline can then harvest source records, map them
to the agreed CRM-aligned structure, enrich entities with identifiers or
controlled-vocabulary links, validate required fields (for example with
SHACL), and integrate the resulting descriptions while retaining source
identifiers and provenance. This combination—a shared field policy,
resource-specific extensions, mappings to CIDOC CRM, and IIIF for
presentation—supports consistent machine processing without erasing
specialist knowledge.

## Basic Concepts You Need

The IIIF Presentation API 3.0 describes digital objects in JSON-LD so that
compatible viewers can present them in a consistent way. It is mainly a
presentation and navigation format; it is not, by itself, a full catalogue or
general search engine. The [official Presentation API 3.0 documentation](https://iiif.io/api/presentation/3.0/)
defines these resources:

| Term | Meaning in this context |
|------|-------------------------|
| **[IIIF Collection](https://iiif.io/api/presentation/3.0/#overview-collection)** | An ordered group of Manifests and/or child Collections. Think of it as a navigable folder or curated list. |
| **[IIIF Manifest](https://iiif.io/api/presentation/3.0/#overview-manifest)** | A description of one compound digital object, such as a book or album. It carries context and an ordered sequence of Canvases. |
| **[IIIF Canvas](https://iiif.io/api/presentation/3.0/#overview-canvas)** | A virtual surface or view, such as one manuscript page, one side of a photograph, or one view of an object. It provides the frame on which content is placed. |
| **[Annotation Page](https://iiif.io/api/presentation/3.0/#overview-annotationpage)** | An ordered container for Annotations associated with a Canvas. |
| **[IIIF Annotation](https://iiif.io/api/presentation/3.0/#overview-annotation)** | A link between content (the *body*, such as an image, transcription, or commentary) and what it relates to (the *target*, often a Canvas or a region of it). |
| **Digital surrogate** | The digital representation (scan, photograph, IIIF resource) of a physical or conceptual object |
| **CRMdig** | The CIDOC CRM extension that helps distinguish digital objects and digitisation events from the cultural objects themselves |

In a typical Presentation API structure, the relationship is:

```text
Collection
  └─ Manifest
       └─ Canvas
            └─ Annotation Page
                 └─ Annotation (body → target)
```

For example, an image is the Annotation's body and the Canvas is its target.
The same Annotation structure can connect a transcription or translation to
the whole Canvas or to a selected region. An Annotation is therefore more than
a note: it is the standard way to connect content to the view it describes.
See the specification's [resource overview](https://iiif.io/api/presentation/3.0/#2-resource-type-overview)
and [Annotation definition](https://iiif.io/api/presentation/3.0/#overview-annotation).

In the CRM we normally keep three levels separate:

1. The cultural object (E22, E24, E73…)
2. The events that affected it (E12, E11…)
3. The digital surrogate (modelled with CRMdig classes or simply linked)

## Simple Linking Pattern

```
E22 Physical Manuscript
    ← P62 depicts / is depicted by →  (or a dedicated surrogate relation)
        D1 Digital Object (CRMdig)  or  direct reference to IIIF Canvas/Manifest
            ← source → Internet Archive IIIF resource
```

You do not need a full CRMdig implementation at the beginning. Even a clear, documented link from the CRM object to the IA IIIF Manifest or Canvas is already useful.

## Using an Existing IIIF Collection

A IIIF Collection is an ordered list of Manifests and/or child Collections;
each Manifest describes one compound object and sequences its Canvases. A
research project may select a small number of those records without replacing
or copying the source Collection.

The [TÜYEK Seal Database case study](../examples/tuyek-seals/README.md) uses
this structure:

```text
TÜYEK IIIF Collection (the source, about 3,600 Manifests)
  └─ selected Manifest
       ├─ Canvas of the seal
       └─ Canvas of the manuscript page

Project sample (40 selected catalogue records)
  └─ points back to the original records and Manifests
```

Keep the source Collection URI in the model and mark each chosen Manifest as
part of that source. Make a separate project Collection for the selected
sample. This makes it clear that the project uses 40 records from a much
larger source rather than claiming the source itself contains only 40.

An institutional IIIF Manifest can use the same separation without an Internet
Archive upload. The [Iran 1947 correspondence case study](../examples/iran-1947-correspondence/README.md)
preserves a QDL Presentation API 2.0 Manifest as a digital object, retains its
single table-of-contents Range, and models all 702 supplied Canvases separately.
The Range, Manifest, and sequence do not merge the two labels that are absent
from the source sequence: they preserve the observed gap and do not invent
Canvases for folios 150r or 150v.

A Canvas is a digital view, not the physical object. In the seal example, the
page Canvas refers to the manuscript leaf and the seal Canvas refers to the
candidate impression. The physical relationship—“the leaf bears this
impression”—is modelled separately. Do not treat the two Canvases as proof of
an exact position on the page unless the Manifest provides an annotation or
coordinates for it.

## IIIF Viewers

A IIIF viewer is a web application that reads a Collection or Manifest and
lets people browse its Canvases, zoom images, and inspect available metadata.
The viewer presents the IIIF data; it does not replace the catalogue or
knowledge graph that describes and searches the resources. Viewer features vary,
so a Manifest may look different in different viewers.

The [IIIFDexir project](https://github.com/MehranDHN/IIIFCollection) gives
practical examples:

- Open the project's root Collection in [Mirador](https://iiif.biblissima.fr/mirador3/?iiif-content=https://raw.githubusercontent.com/MehranDHN/IIIFCollection/refs/heads/master/IIIFCollection/IIIF2Collection.json)
  or [Theseus](https://theseusviewer.org/?iiif-content=https://raw.githubusercontent.com/MehranDHN/IIIFCollection/refs/heads/master/IIIFCollection/IIIF2Collection.json).
- Open the [Edward Browne sub-collection in Theseus](https://theseusviewer.org/?iiif-content=https://raw.githubusercontent.com/MehranDHN/IIIFCollection/refs/heads/master/IIIFCollection/EdwardBrowneCollection.json).

These examples show a viewer navigating Collections and opening their
Manifests. A viewer can also be given a Manifest URL directly when a researcher
wants to open one object or a curated sequence of views.

## On-the-Fly Manifests: Virtual Bindings

The source Manifests for pages or images do not have to come from the same
institution or describe the same physical book for a researcher to compare
their Canvases. An **on-the-fly Manifest** is generated when needed: an
application selects Canvases from existing Manifests and assembles them into a
new, viewer-readable sequence. The images remain at their original services;
the generated Manifest is a virtual binding, not a claim that the pages were
originally bound together.

IIIFDexir describes this as “virtual binding” in its
[on-the-fly Manifest discussion](https://github.com/MehranDHN/IIIFCollection#on-the-fly-manifests-virtual-binding).
Its examples include dispersed works such as the [Shahnameh of Shah
Tahmasp](https://github.com/MehranDHN/IIIFCollection#departed-collections-reuniting-scattered-heritage)
and Haft Orang, whose pages are held in different collections.

A researcher could also use a catalogue or knowledge-graph query—for example,
“show manuscript pages with seals and Arabic inscriptions”—then pass the
matching Canvas references to a Manifest generator and open the result in
Mirador or Theseus.

The search happens in the catalogue, database, or knowledge graph; the viewer
then presents the result. The Presentation API does not provide general
catalogue discovery on its own. For searching text within a digitised object,
see the separate [IIIF Content Search API](https://iiif.io/api/search/2.0/).
For a list of matching objects, a IIIF Collection may be the better result
format; for a page-by-page comparison or virtual reading sequence, an
on-the-fly Manifest is useful. In either case, keep the source Manifest links,
provenance, ordering, and rights information so people can trace each Canvas
back to its original context.

## Contribution Workflow (Lightweight)

This is a practical sequence for people who want to add currently inaccessible material:

1. **Upload** the resource to the Internet Archive (following IA guidelines and copyright rules).
2. **Obtain** the IIIF Manifest URL (and, if needed, individual Canvas URIs).
3. **Identify** the persistent cultural object (the manuscript, document, photograph, etc.).
4. **Create** a small Turtle (or other RDF) description that:
   - Declares the cultural object (E22 / E24 / E73…)
   - Records at least one key event (usually E12 Production or an E7 Activity)
   - Links to relevant controlled vocabulary terms (AAT, TGN, Wikidata, Iconclass…)
   - Points to the Internet Archive IIIF Manifest or Canvas as the digital surrogate
5. **Publish** the RDF (in this repository, in your own repository, or in a shared triple store).

The result is a contribution that is both human-readable and machine-actionable.

## What This Enables

- Researchers can cite a stable IIIF Canvas instead of an unstable file link.
- Different descriptions of the same IA resource can be connected through the CRM object.
- Controlled vocabulary links (added in section 03) become attached to publicly accessible digital surrogates.
- The approach scales from a single uploaded document to larger collections.

## Practical Notes

- Always respect copyright and cultural sensitivity when uploading.
- Prefer high-quality images when possible; IIIF works with the derivatives IA generates.
- Keep the distinction between the physical/conceptual object and its digital surrogate clear in your documentation.
- Preserve the source IIIF Collection as well as each selected Manifest; keep any project sample separate from the source Collection.
- Treat a generated Manifest as a curated digital view, not as evidence of a physical relationship between its Canvases.

## Next Steps in the Learning Path

- Continue to **06 – From Examples to Practice**, where reusable Turtle patterns, queries, and contribution templates are collected.
- Or return to earlier sections to add concrete examples from your other repositories.
- Examine the `internet-archive-iiif/` directory (when populated) for shorter focused guides.

---

IIIF does not replace careful cataloguing. Whether the images come from Internet Archive or an institutional Collection, they provide digital views that the object-oriented, event-based, and vocabulary-rich descriptions created with the CIDOC CRM can point to. It's possible to use `seeAlso` field to associate an IIIF Manifest to the standalone RDF/CRM Model.
