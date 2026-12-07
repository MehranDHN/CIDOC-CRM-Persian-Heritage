# 07 – Linked Art, RDF, CIDOC CRM, and JSON-LD

**Audience**: Researchers and practitioners who want to publish cultural-heritage data in a usable, interoperable form, and to understand how Linked Art relates to the CIDOC CRM and to the RDF examples in this repository.

Linked Art is especially relevant to this project because it offers a shared, practical way to describe cultural-heritage resources for exchange. Its model is an application profile based on a streamlined subset of CIDOC CRM 7.1.3, with recommendations for common patterns and vocabulary use. It is not a replacement for RDF, nor a different ontology intended to replace the CRM. It is a profile for using CRM-aligned concepts consistently, and it has a JSON-LD representation and a separately documented API.

## RDF, CIDOC CRM, Linked Art, and JSON-LD: different roles

These terms describe related but distinct layers:

| Layer | What it does | In this repository |
|---|---|---|
| **RDF** | A data model of resources and statements (subject, predicate, object) forming a graph. RDF has multiple serializations. | The case-study graphs are RDF. |
| **CIDOC CRM** | An ontology: classes and properties for describing cultural-heritage entities, events, and relationships. | The shared semantic backbone of the case studies, written as Turtle using CRM classes and properties. |
| **Linked Art** | A cultural-heritage application profile based on a streamlined CRM, with agreed patterns, vocabulary guidance, and core entity descriptions. | A possible profile for exposing selected project data consistently to other systems. |
| **JSON-LD** | A JSON syntax for expressing linked data, including RDF graphs. | Linked Art's core serialization; Turtle remains the existing serialization used by the examples. |
| **Linked Art API 1.0** | Web API conventions for retrieving and discovering Linked Art records. | A publishing and access layer, not a replacement for the underlying model or RDF. |

JSON-LD and Turtle can express RDF; converting between syntaxes does not by itself change the graph's meaning. But mapping a detailed, source-grounded CRM graph into a Linked Art record can require modelling choices: the profile has its own patterns, scope, and constraints. A JSON document is not automatically Linked Art merely because it uses JSON syntax, and a Turtle graph does not become a Linked Art record through serialization alone.

## What Linked Art covers

Linked Art's model is organized around physical objects and digital content, collections and sets, and related entities. Its documentation has focused topics for **People and Organizations** (agential entities), **Places** (spatial entities), **Concepts** (the conceptual or subject layer, including classifications, materials, and languages), **Events** (temporal entities), and **Textual Documents**. Its vocabulary guidance complements these topics. They are useful entry points for the people, places, subjects, documents, and activities encountered in Persian heritage records. The groupings are a documentation and modelling guide, not a claim that every entity belongs to only one conceptual category.

Linked Art is designed for interoperability and practical reuse, not to replace every institution's full catalogue or archival system. Its own documentation describes textual-document patterns as a way to identify and reference texts in relation to more specific systems; it does not aim to provide a complete archival finding aid or library-management model. For archival collections such as the Iran 1947 correspondence example, use it as an exchange profile alongside specialist archival description, local metadata requirements, and IIIF—not as a reason to discard those details.

### Documents: turn source material into explicit claims

Creating a knowledge graph from unstructured source material is an interpretive workflow, not a mechanical conversion of prose into triples. Linked Art's [Textual Documents model](https://linked.art/model/document/) is useful because it distinguishes a physical or digital carrier from the linguistic content it carries. A manuscript, letter, telegram, scan, and transcription can be related without treating them as the same thing.

For the [Iran 1947 correspondence case study](../examples/iran-1947-correspondence/README.md), a cautious workflow is:

1. **Preserve and identify the source.** Keep the QDL record, IIIF Manifest, Canvas, source labels, and transcription distinct; retain their source identifiers and provenance.
2. **Separate entities.** Distinguish the archival file, a particular telegram (when identified), its physical or digital carrier, a Canvas showing it, and the transcription text.
3. **Extract only supported statements.** A statement in the telegram may support a reported activity, participant, or time-span. Link the interpretation back to the source document; do not silently turn the source's claim into an independently verified fact.
4. **Record uncertainty and absence honestly.** The case study does not invent a permitting authority or location where its source text supplies neither.
5. **Add controlled links and review.** Reconcile names, places, and document types to suitable authority terms only when evidence supports the match.
6. **Publish an exchange view.** Map the reviewed graph to Linked Art patterns if needed, then serialize that profile as JSON-LD. Keep the source graph and mapping decisions available for inspection.

The case study already demonstrates this evidence-first approach in RDF/Turtle: the sample telegram, OCR text, Canvas, reported permission, person, and time-span have separate identities and explicit links. Linked Art offers an additional, reusable vocabulary and document pattern for an exchange representation; it does not decide the historical interpretation for us.

A deliberately small Linked Art-shaped illustration of the carrier/content distinction is:

```json
{
  "@context": "https://linked.art/ns/v1/linked-art.json",
  "id": "https://example.org/entity/telegram-561",
  "type": "HumanMadeObject",
  "_label": "Telegram No. 561",
  "carries": [
    {
      "id": "https://example.org/text/telegram-561-transcription",
      "type": "LinguisticObject",
      "_label": "Transcription of Telegram No. 561",
      "content": "Transcription text goes here."
    }
  ]
}
```

This is a teaching sketch, not a claim that the example record is already Linked Art API conformant. Replace the example namespace, retain the original transcription and its provenance, and only describe a `HumanMadeObject` carrier when the physical document is in scope. If only a digital transcription or image is being described, model the available resource accurately instead of implying that the physical item was inspected. The linked.art document examples show fuller patterns, including identifiers, classifications, and digital carriers.

## Collections, sets, and IIIF collections

Collections matter to this repository's albums, archival files, and curated examples. Linked Art's [Collections model](https://linked.art/model/collection/) uses **`Set`** for a conceptual grouping—such as an exhibition selection, a set of related people, or an arbitrary collection of objects. A set is not itself a physical assemblage: membership in it does not physically alter its members. The Linked Art API's member pattern is expressed from an entity using `member_of`; order can be represented with sort identifiers where needed.

Do not conflate this `Set` with every other use of the word “collection”:

- CIDOC CRM `E78 Collection` is a CRM class for a collection as a curated or accumulated group of physical items, with CRM semantics.
- A Linked Art `Set` is a conceptual grouping and Linked Art documents its own pattern for membership.
- A IIIF `Collection` is a presentation resource for organizing IIIF resources, such as Manifests; it is not automatically a CRM `E78 Collection` or a Linked Art `Set`.

Choose the representation according to what the source and use case mean. In the TÜYEK example, keep the source IIIF Collection, its Manifests, the physical manuscripts/pages, and seal impressions distinct. In the Aitchison Album example, the physical album, its leaves and prints, and the QDL Manifest/Canvases have separate identities. A Linked Art exchange view can link or group these resources, but should not collapse their different physical, conceptual, and presentation roles.

## Controlled vocabularies: a recommended combination, not a single authority

Linked Art uses CIDOC CRM concepts together with vocabulary guidance; it treats Getty AAT as an important source for concepts, but does not require AAT for every concept. Its concept model supports references to external authorities and local concept descriptions with equivalence links. For Persian heritage, select the authority that best fits the question:

| Need | Candidate authority or source |
|---|---|
| Object types, materials, techniques, and general concepts | Getty AAT |
| Geographic names and historical place identities | Getty TGN, Wikidata, or another suitable gazetteer |
| People and organizations | ULAN, Wikidata, or another identity authority |
| Iconographic and narrative subjects | Iconclass, when its concepts fit the evidence |
| Language identifiers | A suitable language authority |
| Project-specific page types or local concepts | A documented local scheme, linked to external concepts only when a reliable match exists |

This is a custom combination of CRM structure, AAT, and other controlled vocabularies—not an expectation that all facts be forced into AAT. Preserve source wording and local concepts when necessary; distinguish an exact match from a close match; and avoid asserting an equivalence solely to make a field look complete. The [controlled-vocabularies chapter](04-controlled-vocabularies.md) describes the repository's existing authority practice.

## JSON-LD in practice

The Linked Art model uses JSON-LD 1.1 as its core serialization. Its context maps compact JSON terms such as `HumanMadeObject`, `carries`, and `LinguisticObject` to linked-data terms so that software can interpret the JSON as a graph. The JSON-LD context is not itself the full CRM ontology or the Linked Art profile: the data still needs to follow the model's patterns.

The [Linked Art API 1.0 documentation](https://linked.art/api/1.0/) specifies how conforming publishers expose entity records and provide API/discovery behavior. It is separate from the conceptual model. A project can use Linked Art patterns and JSON-LD for a data exchange without implementing every API endpoint; conversely, an API response requires more than choosing a JSON serialization.

For this repository:

- Keep the case-study Turtle as the current, reviewable source graph.
- Use JSON-LD when a consumer or publishing workflow needs it; it represents RDF and does not inherently carry more or less information than Turtle.
- Treat conversion to Linked Art as an explicit mapping to a profile, not a file-extension change.
- Document which source statements were mapped, which concepts were reconciled, what was omitted, and how uncertainty was preserved.
- Validate the intended output against the relevant Linked Art model/API guidance and local requirements.

## Further reading

- [Linked Art Model 1.0](https://linked.art/model/)
- [Linked Art API 1.0](https://linked.art/api/1.0/)
- [Textual Documents](https://linked.art/model/document/)
- [Collections and Sets](https://linked.art/model/collection/)
- [People and Organizations](https://linked.art/model/actor/)
- [Places](https://linked.art/model/place/)
- [Concepts](https://linked.art/model/concept/)
- [Events](https://linked.art/model/event/)
- [Linked Art specification and examples repository](https://github.com/linked-art/linked.art)
- [JSON-LD 1.1 specification](https://www.w3.org/TR/json-ld11/)

---

Linked Art adds a useful shared profile and JSON-LD publication path to the repository's toolkit. RDF remains the graph model, CIDOC CRM remains the case studies' common ontology, and source evidence remains the basis for what the graph can responsibly claim.
