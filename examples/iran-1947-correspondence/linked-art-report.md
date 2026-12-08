# Linked Art comparison: Iran 1947 correspondence

This note maps selected parts of the [Iran 1947 CIDOC CRM case study](README.md)
to Linked Art patterns. It is a comparative profile and a small JSON-LD
example, not a full conversion of the 702-Canvas Turtle graph or a claim that
the current data is published through a Linked Art API.

The [JSON-LD example](linked-art-example.jsonld) contains a project-level
`Set` for Canvas membership and representative Manifest, Range, and Canvas
records. It deliberately does not copy all 702 Canvas descriptions. The existing
[Turtle graph](iran-1947-correspondence.ttl) remains the detailed source graph.

## What this example says about collections

The QDL Iran case is **one IIIF Presentation Manifest with 702 supplied
Canvases**, plus a table-of-contents Range that refers to those Canvases. The
labels enumerate 704 sequence positions, with 301/704 and 302/704 absent. This
is a large Manifest, not a IIIF Collection containing hundreds of Manifests.
The Linked Art `Set` in the example groups only the Canvas records as an
exchange view; the Manifest and Range remain separate resources. The Set
neither fills the sequence gap nor replaces the IIIF Manifest's Canvas
sequence and Range.

The [TÜYEK case study](../tuyek-seals/README.md) is the complementary scale
example: its source IIIF Collection listed **3,600 Manifests** when checked on
30 November 2026, while the repository models a purposive sample of 40
records. A Linked Art `Set` can represent the conceptual grouping of Manifest
records, with each Manifest record pointing back to that Set through
`member_of`. If the full 3,600-member Linked Art view is wanted, each member
must be represented or referenced; the current 40-record sample must not be
presented as if it were the full source Collection.

This membership pattern is useful for large, distributed catalogues because
the Set record does not need to embed thousands of complete member records.
Members can be maintained as separate records and linked to the shared Set.
It is not a replacement for discovery infrastructure: the publisher still
needs an index or other way to find all records whose `member_of` points to a
given Set. The Linked Art API standardizes response patterns, not a universal
query language or a guarantee of pagination performance.

For ordered membership, Linked Art documents a sort-value Identifier assigned
in the context of a Set. The example uses `000577` to sort this Canvas by its
one-based Manifest array position. It separately preserves the source label
`579/704` and folio locator `288r`. The sort key does not overwrite or pretend
to reconcile those source identifiers. The source IIIF sequence remains the
authority for presentation order.

## Keep three collection-like structures distinct

| Structure | What it means here | How to represent it |
|---|---|---|
| Archival file / intellectual arrangement | The source describes an archival file and its contents. A conceptual hierarchy can be expressed with Linked Art `Set` records; the physical file/container is a separate entity when described. | Keep intellectual grouping distinct from physical containment. Use `members_contained_by` only when the actual containing object is known; do not infer a box or folder from an archival reference. |
| IIIF Manifest, Canvas sequence, and Range | Presentation resources and navigation supplied by QDL. The Range references the same 702 Canvas records; it is not another set of page images. | Keep the IIIF resources and ordering intact. In the example they are Linked Art `DigitalObject` records or access points, not re-labelled as archival objects. |
| Linked Art `Set` | A conceptual grouping that can link independently published entity records. In the JSON-LD example, it groups the Canvas records for exchange. | Each Canvas record carries a `member_of` reference. This set is an additional grouping, not the IIIF Collection/Manifest itself and not automatically CIDOC CRM `E78 Collection`. |

Linked Art's archival model is valuable here because it explicitly distinguishes
the intellectual hierarchy from the physical container. The current CRM graph
identifies the archive file as `E84 Information Carrier`; it does not identify
a separate box or folder. A Linked Art mapping should therefore not add a
physical container just to complete the hierarchy.

For TÜYEK, a Linked Art Set could describe a selected group of Manifest records
or, after the complete source has been mapped, the full Manifest grouping.
However, the source IIIF Collection remains a presentation resource with its
own IIIF semantics. A Linked Art Set expresses shared membership; it does not
reproduce the IIIF Collection's structure, labels, or navigation unless those
are separately modelled.

## CRM-to-Linked-Art mapping

| Current CRM/RDF node or relation | Linked Art pattern to consider | Important qualification |
|---|---|---|
| QDL Manifest and IIIF Range (`D1 Digital Object`, `E73 Information Object`, `P148 has component`) | Separate `DigitalObject` records with access points; keep them distinct from the Canvas-membership Set. | Do not treat Set membership as equivalent to `P148` composition. The Manifest/Range remain authoritative for IIIF composition and navigation. |
| 702 Canvas nodes (`D1 Digital Object`, identifiers, dimensions, image links) | `DigitalObject` records; use `member_of` for the exchange Set, access points for available image resources, and Set-scoped sort identifiers when order is needed. | The sample JSON-LD fully illustrates only Canvas position 577. Preserve source sequence, folio, and array position as distinct identifiers. |
| Archive file (`E84 Information Carrier`) | A `HumanMadeObject` if the described physical carrier is in scope; an archival `Set` may express the intellectual grouping. | Do not equate the intellectual Set with its physical carrier. This evidence does not identify a separate box or folder. |
| Telegram (`E31 Document`) and OCR segments (`E33 Linguistic Object`) | Model the text as `LinguisticObject`; use `HumanMadeObject` only for a documented physical carrier and `DigitalObject` for a digital carrier. | `E31 Document` has no one-size-fits-all Linked Art class. The physical page, message text, OCR transcription, and Canvas must not be collapsed. |
| Page type (`P2 has type`, local `E55 Type`/SKOS) | `classified_as` with the local Linked Art `Type`; reconcile to AAT only after verification. | “Telegrams” remains a local project concept; no AAT match has been verified. |
| Activity and time (`E7 Activity`, `E52 Time-Span`) | Linked Art `Activity` with a `TimeSpan` for supported event details. | Do not translate every `P11 had participant` into `carried_out_by`. Seyed Zia is the recipient/affected person in the reported permission, not an asserted agent who carried it out. Keep the CRM graph where the profile does not express a needed distinction safely. |

The correspondences show meaningful overlap: both approaches use identified
entities, shared types, linked digital resources, and event/time descriptions.
They are not identical vocabularies. Linked Art gives a convenient, constrained
exchange profile; the richer CRM graph can retain source-specific distinctions
and relationships that do not map one-to-one to the profile.

## Reading the JSON-LD sample

In [linked-art-example.jsonld](linked-art-example.jsonld):

- The Set is an exchange grouping for the Canvas records, not the archive
  file, IIIF Manifest, or table-of-contents Range.
- The Manifest and Range are separate `DigitalObject` records with access
  points to the source resources.
- The representative Canvas record retains three different identifiers:
  Manifest array position `577`, source sequence label `579/704`, and folio
  locator `288r`.
- Its fourth identifier, `000577`, is only the Set-scoped sort value.
- The Canvas type is the project's local `Telegrams` concept. No unverified
  AAT equivalence is asserted.

The file is a partial exchange example. A full export would create or reference
each of the 702 Canvas records and assign `member_of` to each; the IIIF Manifest
and Range would still carry the authoritative sequence/navigation structure.
The project namespace is provisional and must be replaced before publication.

## Sources

- [Linked Art Collections model](https://linked.art/model/collection/)
- [Linked Art Archival Hierarchies model](https://linked.art/model/archives/)
- [Linked Art Digital Content model](https://linked.art/model/digital/)
- [Linked Art API 1.0](https://linked.art/api/1.0/)
- [QDL Iran correspondence CRM case study](README.md)
- [TÜYEK Seal Database case study](../tuyek-seals/README.md)
