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

| Term | Meaning in this context |
|------|-------------------------|
| **IIIF Manifest** | A JSON document that describes a digitised object and lists its pages/canvases |
| **IIIF Canvas** | A single page or view inside a Manifest |
| **Digital surrogate** | The digital representation (scan, photograph, IIIF resource) of a physical or conceptual object |
| **CRMdig** | The CIDOC CRM extension that helps distinguish digital objects and digitisation events from the cultural objects themselves |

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

A IIIF Collection groups Manifests; each Manifest can contain Canvases. A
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
- Later revisions of this section will include concrete examples drawn from related repositories and ready-to-adapt Turtle snippets.

## Next Steps in the Learning Path

- Continue to **06 – From Examples to Practice**, where reusable Turtle patterns, queries, and contribution templates are collected.
- Or return to earlier sections to add concrete examples from your other repositories.
- Examine the `internet-archive-iiif/` directory (when populated) for shorter focused guides.

---

IIIF does not replace careful cataloguing. Whether the images come from Internet Archive or an institutional Collection, they provide digital views that the object-oriented, event-based, and vocabulary-rich descriptions created with the CIDOC CRM can point to.
