# 05 – Internet Archive and IIIF as a Participation Layer

**Audience**: Scholars, students, and practitioners in the humanities who want to make Persian cultural heritage material more accessible and to describe it with the CIDOC CRM.

The Internet Archive (IA) offers a practical, low-barrier way to publish digitised resources that are otherwise inaccessible or scattered. Its IIIF service makes those resources citable and reusable. This document shows how IA + IIIF can be combined with the object-oriented and event-based modelling you have already learned.

IIIF is also used by cultural institutions to publish their own collections. The same ideas apply whether a Manifest comes from Internet Archive or an institutional IIIF server.

---

## Why Internet Archive Matters for This Learning Path

Many important Persian manuscripts, documents, photographs, and publications remain difficult to access. The Internet Archive allows individuals and institutions to upload material and immediately receive:

- A stable identifier
- A IIIF Manifest and Canvases
- Long-term public access

Once a resource is on the Internet Archive, it can be described with CRM-aligned metadata and linked to controlled vocabularies. This turns a simple upload into a contribution to Linked Data.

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
