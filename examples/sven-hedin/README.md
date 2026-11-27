# Sven Hedin: a CRM-based case study

This is the first worked case study in the learning path. It starts with Sven Hedin as a persistent person, models documented life events and expeditions as events, and adds source-qualified Persia route activities from the Sven Hedin Foundation's KML. It also establishes a work-level scaffold for *Through Asia* so bibliographic detail and future text harvesting can be added without conflating the work, editions, scans, or extracted entities.

![Sven Hedin](https://iiif.archive.org/image/iiif/3/arkivkopia.se-digmus-nm-NMA.0033027%2F032s8YmUMfi2.jpg/full/1700,/0/default.jpg)

## Selected model relationships

This Mermaid diagram is a reading aid, not a complete graph export. The tree-like layout starts at Hedin, so person-to-event arrows are labelled as the inverse of the CRM properties; the 1906 route segment is nested under the expedition using `P5`. Dashed arrows show documentary evidence.

```mermaid
flowchart TB
    Hedin["Sven Hedin<br/>E21 Person"]

    Birth["Birth<br/>E67 · 1865-02-19"]
    Death["Death<br/>E69 · 1952-11-26"]
    Hedin -->|"inverse P98"| Birth
    Hedin -->|"inverse P100"| Death

    subgraph Travel["Travel activities"]
        Persia1886["Persia journey<br/>E7 · 1886"]
        Persia1890["Persia journey<br/>E7 · 1890-1891"]
        Expedition1["Central Asian expedition<br/>E7 · 1893-1897"]
        Expedition2["Central Asian expedition<br/>E7 · 1899-1902"]
        Expedition3["Central Asian expedition<br/>E7 · 1905-1909"]
        Persia1906["Persia route segment<br/>E7 · 1906"]
        MiddleEast1916["Middle East journey<br/>E7 · 1916"]
        Expedition3 -->|"P5 consists of"| Persia1906
    end

    Hedin -->|"inverse P14"| Persia1886
    Hedin -->|"inverse P14"| Persia1890
    Hedin -->|"inverse P14"| Expedition1
    Hedin -->|"inverse P14"| Expedition2
    Hedin -->|"inverse P14"| Expedition3
    Hedin -->|"inverse P14"| MiddleEast1916

    Creation["Creation<br/>E65"]
    Work["Through Asia<br/>E73 Information Object"]
    Creation -->|"P14 carried out by"| Hedin
    Creation -->|"P94 has created"| Work

    KML["Foundation route KML<br/>E31 Document"]
    KML -.->|"P70 documents"| Persia1886
    KML -.->|"P70 documents"| Persia1890
    KML -.->|"P70 documents"| Persia1906

    subgraph Photographs["Rabat-gur photograph selection"]
        Selection["Project-curated selection<br/>E78 Collection"]
        Production["Six photographic production events<br/>E12 Production"]
        Photo0239["1026.0239<br/>E84 Information Carrier"]
        Photo0240["1026.0240<br/>E84 Information Carrier"]
        Photo0265["1026.0265<br/>E84 Information Carrier"]
        Photo0266["1026.0266<br/>E84 Information Carrier"]
        Photo0602["1026.0602<br/>E84 Information Carrier"]
        Photo0647["1026.0647<br/>E84 Information Carrier"]
        Selection -->|"P46 is composed of"| Photo0239
        Selection -->|"P46 is composed of"| Photo0240
        Selection -->|"P46 is composed of"| Photo0265
        Selection -->|"P46 is composed of"| Photo0266
        Selection -->|"P46 is composed of"| Photo0602
        Selection -->|"P46 is composed of"| Photo0647
        Production -->|"P108 has produced"| Photo0239
        Production -->|"P108 has produced"| Photo0240
        Production -->|"P108 has produced"| Photo0265
        Production -->|"P108 has produced"| Photo0266
        Production -->|"P108 has produced"| Photo0602
        Production -->|"P108 has produced"| Photo0647
    end

    Hedin -->|"inverse P14"| Production
    DigitalImages["Six catalogue web images<br/>CRMdig D1 Digital Object"]
    Carlotta["Six Carlotta records<br/>E31 Documents"]
    Carlotta -.->|"P70 documents"| Selection
    Carlotta -.->|"P70 documents"| DigitalImages
    DigitalImages -.->|"refers to, P67"| Site["Candidate site identification<br/>Rabat-gur / Robat-e Shur"]
    PlannedManifest["Future Internet Archive IIIF Manifest<br/>CRMdig D1 · not yet created"]
    PlannedManifest -.->|"future grouping"| DigitalImages
```

## Shared modelling conventions

CIDOC CRM is the common ontology across case studies. Reuse shared project terms from [`case_study_types.ttl`](../../controlled-vocabularies/case_study_types.ttl) with `P2 has type`; do not create a duplicate local "journey" or "expedition" type in each case study. Project-minted URI identifiers use underscores. Canonical CRM, Wikidata, and other external URIs must not be rewritten.

## Scope and evidence

The Turtle model records source-supported claims and marks the KML-derived route activities as leads for further verification:

- The Wikidata record identifies Sven Hedin as a Swedish geographer, explorer, photographer, travel writer, and illustrator, and gives his life years as 1865–1952.
- The Foundation page gives his birth and death dates as 19 February 1865 and 26 November 1952.
- The Swedish National Museums' person record describes three Central Asian expeditions (1893–1897, 1899–1902, and 1905–1909), as well as a separate 1916 journey to the Middle East.
- The museum's record for the 1899–1902 expedition provides a more detailed itinerary and narrative. Its description cites Wikipedia (2015), so it should be treated as a source to investigate and cross-check, not as unquestionable primary evidence.
- The Foundation article links a KML whose folders are labelled 1886, 1890–1891, 1893–1897, 1899–1902, and 1906–1908. Within those folders, placemarks include "Persia" routes for 1886, a route to Damavand for 1890–1891, and "Persien" for 1906.

The KML is a cartographic representation, not by itself proof of a complete historical itinerary. Its labels support three Persia-related route leads (1886, 1890–1891, and 1906), but detailed stops, dates, and geometry-to-place alignments still need corroboration. The KML's 1906 Persia route is modelled as an event contained in the third Central Asian expedition using CRM `P5 consists of`. The Foundation describes four Central Asian expeditions, while the museum record describes three early expeditions and later expeditions separately; these source categories should not be assumed to match one-to-one.

## Initial event decomposition

| Entity or event | CRM class | What the initial model says |
|---|---|---|
| Sven Hedin | `E21 Person` | Identified and aligned with Wikidata `Q154759` |
| Birth and death | `E67 Birth`, `E69 Death` | Recorded with dates stated by the Foundation page; no birth or death place is asserted |
| Central Asian expeditions | `E7 Activity` | Three distinct activities, each with a source-reported year range and Hedin as actor |
| 1916 Middle East journey | `E7 Activity` | Kept separate from the Central Asian expeditions and from any unverified Iran itinerary |
| Persia route leads | `E7 Activity` | KML-labelled episodes in 1886 and 1890–1891, plus a 1906 segment within the third expedition |
| Activity categories | `E55 Type` via `P2 has type` | Shared project vocabulary terms for "expedition" and "journey" |
| Catalogue records | `E31 Document` | Linked as evidence using `P70 documents` |

The expedition year bounds express the full possible interval for each year, not exact start or end dates. Route lines and locations are not yet decomposed into individual `E9 Move` events: the KML coordinate geometry must first be checked, divided into meaningful legs, and aligned to place authorities.

### Route modelling to add next

Once an Iran itinerary is supported by sources, represent each evidenced movement as an `E9 Move`, using `P25 moved` for Hedin and `P27 moved from` / `P26 moved to` for the endpoints. Use a separate time-span for each leg only where the evidence supports that precision. Keep the expedition (`E7 Activity`), its movements, and field activities such as surveying or photography distinct; do not treat a map depicting a route as the route event itself.

The photographs section below models six catalogue-selected objects and their production events. The map, drawings, and publications can be added as separate information or physical objects, linked to the activities they document or result from. Any Internet Archive upload and IIIF link should be added only after the rights for that particular item are confirmed. The cited museum records have item-specific rights statements; a rights notice on one record does not automatically apply to its references or related objects.

## Rabat-gur photographs and digital resources

Six Carlotta catalogue photographs are now represented individually as `E84 Information Carrier` objects, each with its own `E42 Identifier` containing the museum's image-archive number. Each is the output of a distinct `E12 Production` activity carried out by Hedin, without an unverified date. The submitted AAT type (`300046300`) is used as the photograph type; its Getty label should be checked before publication. Each catalogue record is an `E31 Document` that documents its physical photograph, production activity, and corresponding web-accessible digital image. Those digital images are modelled separately as CRMdig `D1 Digital Object` resources: they are not the glass-plate objects, and a digitisation event has not been inferred from the catalogue pages.

| Carlotta image-archive number | Carlotta record | Catalogue description |
|---|---|---|
| `1026.0239` | [1543528](https://collections.smvk.se/carlotta-em/web/object/1543528) | *Rabat-gur (Coloured)* |
| `1026.0240` | [1543529](https://collections.smvk.se/carlotta-em/web/object/1543529) | Caravanserai, arch seen at a distance |
| `1026.0265` | [1543531](https://collections.smvk.se/carlotta-em/web/object/1543531) | Trade caravan ready to set out from Rabat-gur |
| `1026.0266` | [1543532](https://collections.smvk.se/carlotta-em/web/object/1543532) | Caravanserai arch seen at close range |
| `1026.0602` | [1559661](https://collections.smvk.se/carlotta-em/web/object/1559661) | Rabat-gur caravanserai |
| `1026.0647` | [1543572](https://collections.smvk.se/carlotta-em/web/object/1543572) | Rabat-gur with the old caravanserai in the background |

The six objects are grouped in an `E78 Collection` created for this case study; this does not assert that the museum or Hedin assembled them as a historical album. The candidate place is deliberately cautious: the catalogue spells the name “Rabat-gur” and at least one record places it in South Khorasan, while the proposed Wikidata match, [Robat-e Shur Caravanserai (Q138647507)](https://www.wikidata.org/wiki/Q138647507), gives the supplied matching coordinates but places it in Razavi Khorasan. “Rabat-gur” may reflect a transcription, transliteration, or local pronunciation reported to Hedin; the available sources do not establish which. The project preserves the catalogue spelling and records the potential identity as a note and reference, not as `owl:sameAs` or an unqualified identity. Razavi Khorasan is separately aligned to [Getty TGN 7564929](http://vocab.getty.edu/page/tgn/7564929); it is not asserted as the region for all six photographs.

The Carlotta pages display a Public Domain Mark 1.0 and identify Sven Hedin's Foundation under media copyright; each record's rights and attribution details must be checked before reuse or Internet Archive upload. A rights notice on the catalogue page is not by itself permission to treat every derivative or related record as unrestricted.

### IIIF / Internet Archive album scaffold

No Internet Archive album or IIIF Manifest is asserted in the Turtle model: the catalogue records currently provide web images, not a IIIF collection. Once an upload has been made and its manifest and Canvas URLs are known, the following pattern can represent the digital Manifest and the per-photograph Canvases. Replace the example URLs and ensure the Manifest actually includes those Canvases before publishing the triples:

```turtle
@prefix crm: <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix crmdig: <http://www.cidoc-crm.org/cidoc-crm/CRMdig/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix ex: <https://example.org/cidoc_crm_persian_heritage/entity/sven_hedin/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

ex:robat_gur_iiif_manifest
    a crmdig:D1_Digital_Object ;
    rdfs:label "IIIF Manifest for the Rabat-gur photograph selection"@en ;
    rdfs:seeAlso <REPLACE_WITH_THE_INTERNET_ARCHIVE_MANIFEST_URL> ;
    dcterms:hasPart
        ex:iiif_canvas_1026_0239,
        ex:iiif_canvas_1026_0240,
        ex:iiif_canvas_1026_0265,
        ex:iiif_canvas_1026_0266,
        ex:iiif_canvas_1026_0602,
        ex:iiif_canvas_1026_0647 .

ex:iiif_canvas_1026_0239
    a crmdig:D1_Digital_Object ;
    rdfs:seeAlso <REPLACE_WITH_CANVAS_URL_FOR_1026_0239> ;
    crm:P67_refers_to ex:photograph_1026_0239 .
```

Repeat the Canvas pattern for the other five identifiers. CRMdig `D1 Digital Object` describes the digital resources; the IIIF Presentation API provides the Manifest/Canvas structure. If digitisation provenance is later documented, add a sourced CRMdig digitisation activity and its input/output relations rather than inferring a process from the existence of image files.

## Book and future text enrichment

The Turtle file includes a provisional `E73 Information Object` for *Through Asia* and an `E65 Creation` event attributed to Hedin. It intentionally does not assert an original-language title, edition, publisher, or date. Add those from bibliographic sources, keeping these levels distinct:

1. **Work/content**: the intellectual work (`E73 Information Object`; use `E33 Linguistic Object` for a language-specific text when the edition is known).
2. **Edition or physical copy**: a separately identified information carrier (`E84 Information Carrier`) and its production/publication event.
3. **Digital source**: the scan or IIIF resource, linked to the edition or copy it digitises; do not treat OCR text as the physical book.
4. **Harvested text and NER output**: retain the text version, page/chapter or IIIF Canvas, extraction activity and software/model version. Represent each detected mention as an annotation anchored to a text span or Canvas, and link its body to a resolved CRM entity only after entity resolution.

For the annotation layer, use the W3C Web Annotation model for text selectors and CRMdig or PROV-O for the harvesting/extraction activity and generated outputs. This keeps mention offsets, confidence, and pipeline provenance available for later enrichment without turning every string match into a new CRM person or place. No extracted text or NER assertions are included yet.

The following is a copy-ready pattern; the quote and offsets are illustrative, not extracted from *Through Asia*. Replace the example canvas, text, entity, and run identifiers and selector values with records for the selected edition and pipeline output:

```turtle
@prefix crm: <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix ex: <https://example.org/cidoc_crm_persian_heritage/entity/sven_hedin/> .
@prefix oa: <http://www.w3.org/ns/oa#> .
@prefix prov: <http://www.w3.org/ns/prov#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

ex:through_asia_mention_001
    a oa:Annotation, prov:Entity ;
    oa:hasTarget [
        a oa:SpecificResource ;
        oa:hasSource <https://example.org/iiif/through_asia/canvas_001> ;
        oa:hasSelector [
            a oa:TextQuoteSelector ;
            oa:exact "Sven Hedin"
        ] ;
        oa:hasSelector [
            a oa:TextPositionSelector ;
            oa:start "120"^^xsd:nonNegativeInteger ;
            oa:end "130"^^xsd:nonNegativeInteger
        ]
    ] ;
    oa:hasBody ex:resolved_entity_001 ;
    prov:wasGeneratedBy ex:ner_run_001 .

ex:ner_run_001
    a prov:Activity ;
    prov:used ex:through_asia_text_version_001 ;
    prov:wasAssociatedWith ex:ner_software_version_001 .

ex:ner_software_version_001
    a prov:SoftwareAgent .
```

Keep the annotation separate from the resolved CRM entity: the annotation records *where and how* a mention was found, while its body points to the person, place, event, or concept the pipeline resolved it to. Preserve the source text version and pipeline/model version so future reprocessing remains auditable.

## Sources

- [Wikidata: Sven Hedin (Q154759)](https://www.wikidata.org/wiki/Q154759) — identity and life-year summary.
- [Sven Hedin Foundation: Explore Hedin's expeditions](https://svenhedinfoundation.org/explore-hedins-expeditions-in-google-earth/) — biographical dates and route-map context.
- [Sven Hedin Foundation KML route file](https://svenhedinfoundation.org/wp-content/uploads//kml/exp_routes_v2.kml) — route visualization and Persia-related placemark labels.
- [Swedish National Museums: Sven Hedin person record and references](https://collections.smvk.se/carlotta-vkm/web/object/1238679/REFERENCES/1441) — biographical summary and expedition date ranges.
- [Swedish National Museums: second Central Asian expedition, 1899–1902](https://collections.smvk.se/carlotta-em/web/object/2778964/REFERENCES/6054449) — expedition description and itinerary; description includes a Wikipedia 2015 citation.
- [Getty Thesaurus of Geographic Names: Razavi Khorasan (7564929)](http://vocab.getty.edu/page/tgn/7564929) — geographic authority alignment supplied for this case study.
- [Wikidata: Robat-e Shur Caravanserai (Q138647507)](https://www.wikidata.org/wiki/Q138647507) — proposed candidate site match; its location and the Carlotta regional description require further reconciliation.
- [Carlotta: photograph 1026.0239](https://collections.smvk.se/carlotta-em/web/object/1543528), [1026.0240](https://collections.smvk.se/carlotta-em/web/object/1543529), [1026.0265](https://collections.smvk.se/carlotta-em/web/object/1543531), [1026.0266](https://collections.smvk.se/carlotta-em/web/object/1543532), [1026.0602](https://collections.smvk.se/carlotta-em/web/object/1559661), and [1026.0647](https://collections.smvk.se/carlotta-em/web/object/1543572) — item identifiers, descriptions, and catalogue web images.
- [CRMdig](https://www.cidoc-crm.org/crmdig/) — ontology for digital objects and digitisation provenance; the case study uses `D1 Digital Object` for catalogue web images and does not infer a digitisation event.
- [CIDOC CRM periodic table](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E1) — visual exploration aid.

## Modelling status

This is a teaching model, not a complete biography or a definitive reconstruction of Hedin's travels. The `example.org` namespace in the Turtle and shared vocabulary is a placeholder and must be replaced with a project-controlled persistent namespace before publication. The next enrichment pass should corroborate the KML routes, align places to stable authorities such as TGN or Wikidata, and add sourced bibliographic records for *Through Asia*.
