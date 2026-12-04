# Aitchison Album: seventeen IIIF Canvas records

This report indexes the seventeen selected Canvases in the QDL Manifest. The
captions, folio locators, and pixel dimensions come from the Manifest. The
subject terms are cautious readings of the captions. Image inspection was
possible for Canvases 8, 16, and 17; the other image requests failed in this
environment, so no additional visual claims are made for them. A Canvas and
its image service are digital resources; each refers to a distinct physical
album print in the Turtle graph.

The table embeds a 360-pixel Image API preview for each Canvas; click a preview
to open its 1200-pixel derivative. These are remote QDL images, not copies
stored in this repository.

## SPARQL projection queries

These SPARQL 1.1 queries project the Canvas, album-structure, and actor/event
data from the [Turtle graph](aitchison-album.ttl). They are also saved as
`.rq` files under [`queries/aitchison-album-report`](../../queries/aitchison-album-report/).
The Canvas query returns one row per selected image; the other queries
aggregate physical details and select documented historical events.

| Step | Query | Projection |
|---:|---|---|
| 1 | [`01-canvases.rq`](../../queries/aitchison-album-report/01-canvases.rq) | Canvas, image URLs and dimensions, print identifier, caption, subject, place, and archive source |
| 2 | [`02-album-structure.rq`](../../queries/aitchison-album-report/02-album-structure.rq) | Album, selected leaves and prints, dimensions, materials, condition, and collection context |
| 3 | [`03-actors-and-events.rq`](../../queries/aitchison-album-report/03-actors-and-events.rq) | Production and service events, actors, time-spans, places, and candidate compiler attribution |

### Query texts

#### Step 1. Canvas and image projection

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX crmdig: <http://www.cidoc-crm.org/cidoc-crm/CRMdig/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX schema: <https://schema.org/>

SELECT DISTINCT
  ?canvas ?canvasLabel ?photoID ?captionText ?subjectLabel ?placeLabel
  ?width ?height ?service ?preview ?record
WHERE {
  ?canvas a crmdig:D1_Digital_Object ;
          rdfs:label ?canvasLabel ;
          crm:P67_refers_to ?photo ;
          schema:image ?preview ;
          schema:width ?width ;
          schema:height ?height ;
          rdfs:seeAlso ?service .
  ?photo a crm:E84_Information_Carrier ;
         crm:P1_is_identified_by ?identifier ;
         crm:P65_shows ?visual ;
         dcterms:source ?record .
  ?identifier rdfs:label ?photoID .
  ?visual crm:P1_is_identified_by ?caption ;
          crm:P2_has_type ?subject ;
          crm:P138_represents ?place .
  ?caption crm:P190_has_symbolic_content ?captionText .
  ?subject rdfs:label ?subjectLabel .
  ?place rdfs:label ?placeLabel .
  FILTER(STRSTARTS(
    STR(?canvas),
    "https://example.org/cidoc_crm_persian_heritage/entity/aitchison_album/canvas_"
  ))
}
ORDER BY ?canvas
```

#### Step 2. Album structure and physical description

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT
  ?album ?albumLabel ?archiveID ?collectionLabel
  (GROUP_CONCAT(DISTINCT ?leafLabel; SEPARATOR="; ") AS ?selectedLeaves)
  (GROUP_CONCAT(DISTINCT ?printID; SEPARATOR="; ") AS ?selectedPrints)
  (GROUP_CONCAT(DISTINCT ?dimensionText; SEPARATOR="; ") AS ?dimensions)
  (GROUP_CONCAT(DISTINCT ?materialLabel; SEPARATOR="; ") AS ?materials)
  (GROUP_CONCAT(DISTINCT ?conditionNote; SEPARATOR="; ") AS ?condition)
WHERE {
  ?album a crm:E84_Information_Carrier ;
         rdfs:label ?albumLabel ;
         crm:P1_is_identified_by ?albumIdentifier .
  ?albumIdentifier rdfs:label ?archiveID .
  OPTIONAL {
    ?collection crm:P46_is_composed_of ?album ;
                rdfs:label ?collectionLabel .
  }
  OPTIONAL {
    ?album crm:P46_is_composed_of ?leaf .
    ?leaf rdfs:label ?leafLabel ;
          crm:P46_is_composed_of ?print .
    ?print crm:P1_is_identified_by ?printIdentifier .
    ?printIdentifier rdfs:label ?printID .
  }
  OPTIONAL {
    ?album crm:P43_has_dimension ?dimension .
    ?dimension crm:P2_has_type ?dimensionType ;
               crm:P90_has_value ?value ;
               crm:P91_has_unit ?unit .
    ?dimensionType rdfs:label ?dimensionLabel .
    ?unit rdfs:label ?unitLabel .
    BIND(CONCAT(
      STR(?dimensionLabel), ": ", STR(?value), " ", STR(?unitLabel)
    ) AS ?dimensionText)
  }
  OPTIONAL {
    ?album crm:P45_consists_of ?material .
    ?material rdfs:label ?materialLabel .
  }
  OPTIONAL {
    ?album crm:P44_has_condition ?condition .
    ?condition crm:P3_has_note ?conditionNote .
  }
  FILTER(STRSTARTS(
    STR(?album),
    "https://example.org/cidoc_crm_persian_heritage/entity/aitchison_album/album"
  ))
}
GROUP BY ?album ?albumLabel ?archiveID ?collectionLabel
```

#### Step 3. Actors, events, and attribution

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT
  ?event ?eventType ?eventLabel ?actor ?actorLabel ?sourceRecord
  ?timeSpanLabel ?placeLabel ?producedID
  ?assignedTargetLabel ?assignedAttributeLabel ?assignedRoleLabel
  ?assertingActorLabel
WHERE {
  {
    VALUES ?eventType { crm:E7_Activity crm:E12_Production }
    ?event a ?eventType ;
           rdfs:label ?eventLabel ;
           crm:P14_carried_out_by ?actor ;
           crm:P70i_is_documented_in ?sourceRecord .
    ?actor rdfs:label ?actorLabel .
    OPTIONAL {
      ?event crm:P4_has_time-span ?timeSpan .
      ?timeSpan rdfs:label ?timeSpanLabel .
    }
    OPTIONAL {
      ?event crm:P7_took_place_at ?place .
      ?place rdfs:label ?placeLabel .
    }
    OPTIONAL {
      ?event crm:P108_has_produced ?produced .
      ?produced crm:P1_is_identified_by ?identifier .
      ?identifier rdfs:label ?producedID .
    }
  }
  UNION
  {
    ?event a crm:E13_Attribute_Assignment ;
           rdfs:label ?eventLabel ;
           crm:P140_assigned_attribute_to ?target ;
           crm:P141_assigned ?actor ;
           crm:P177_assigned_property ?role ;
           crm:P14_carried_out_by ?assertingActor ;
           crm:P70i_is_documented_in ?sourceRecord .
    BIND(crm:E13_Attribute_Assignment AS ?eventType)
    ?actor rdfs:label ?actorLabel .
    ?target rdfs:label ?assignedTargetLabel .
    ?role rdfs:label ?assignedRoleLabel .
    ?assertingActor rdfs:label ?assertingActorLabel .
    BIND("compiler attribution" AS ?assignedAttributeLabel)
  }
}
ORDER BY ?eventType ?event
```

| # | Physical print | QDL caption | Caption-derived subject and place | Pixels | Canvas preview (click for 1200px) |
|---:|---|---|---|---:|---|
| 1 | `Photo 355/1/1`, fol. 19r-a | “Entrance to Bushire Residency” | Residency; entrance; Bushire (Bushehr) | 7802 × 5997 | [![Canvas 1: Entrance to Bushire Residency](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0001.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0001.jp2/full/1200,/0/default.jpg) |
| 2 | `Photo 355/1/2`, fol. 19r-b | “Bushire Resident’s Country House” | Country house; Bushire (Bushehr) | 7918 × 5278 | [![Canvas 2: Bushire Resident’s Country House](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0002.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0002.jp2/full/1200,/0/default.jpg) |
| 3 | `Photo 355/1/3`, fol. 19r-c | “Bushire sea-side view.” | Coastal view; Bushire (Bushehr) | 8317 × 5631 | [![Canvas 3: Bushire sea-side view](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0003.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0003.jp2/full/1200,/0/default.jpg) |
| 4 | `Photo 355/1/4`, fol. 20r-a | “Governor’s House Bushire” | Government residence; Bushire (Bushehr) | 7752 × 5942 | [![Canvas 4: Governor’s House Bushire](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0004.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0004.jp2/full/1200,/0/default.jpg) |
| 5 | `Photo 355/1/5`, fol. 20r-b | “Bahrein” | Place view; Bahrain (broad identification) | 8249 × 4849 | [![Canvas 5: Bahrein](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0005.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0005.jp2/full/1200,/0/default.jpg) |
| 6 | `Photo 355/1/6`, fol. 20r-c | “Old Portuguese Fort, Bahrein” | Fortification; Bahrain (pictured site unresolved) | 8481 × 5660 | [![Canvas 6: Old Portuguese Fort, Bahrein](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0006.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0006.jp2/full/1200,/0/default.jpg) |
| 7 | `Photo 355/1/7`, fol. 21r-a | “Ruffar Fort, Bahrein” | Fortification; Bahrain (retain source spelling “Ruffar”) | 8717 × 5617 | [![Canvas 7: Ruffar Fort, Bahrein](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0007.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0007.jp2/full/1200,/0/default.jpg) |
| 8 | `Photo 355/1/8`, fol. 21r-b | “Telegraph Station, Jask” | Telegraph station; Jask, Iran | 8766 × 6053 | [![Canvas 8: Telegraph Station, Jask](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0008.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0008.jp2/full/1200,/0/default.jpg) |
| 9 | `Photo 355/1/9`, fol. 22r-a | “Sultan’s Palace, Muscat” | Palace; Muscat, Oman | 7636 × 5956 | [![Canvas 9: Sultan’s Palace, Muscat](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0009.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0009.jp2/full/1200,/0/default.jpg) |
| 10 | `Photo 355/1/10`, fol. 22r-b | “Muscat Consulate & Agency” | Consulate/agency; Muscat, Oman | 7316 × 6156 | [![Canvas 10: Muscat Consulate and Agency](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0010.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0010.jp2/full/1200,/0/default.jpg) |
| 11 | `Photo 355/1/11`, fol. 23r-a | “Town of Muscat from inland plain.” | Townscape; Muscat, Oman | 7983 × 6330 | [![Canvas 11: Town of Muscat from inland plain](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0011.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0011.jp2/full/1200,/0/default.jpg) |
| 12 | `Photo 355/1/12`, fol. 23r-b | “Fort Capitano, Muscat” | Fortification; Muscat, Oman | 7819 × 6098 | [![Canvas 12: Fort Capitano, Muscat](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0012.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0012.jp2/full/1200,/0/default.jpg) |
| 13 | `Photo 355/1/13`, fol. 24r-a | “Fort Jellalee, Muscat” | Fortification; Muscat, Oman | 7577 × 6050 | [![Canvas 13: Fort Jellalee, Muscat](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0013.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0013.jp2/full/1200,/0/default.jpg) |
| 14 | `Photo 355/1/14`, fol. 24r-b | “Muscat Cove” | Cove/coastal view; Muscat, Oman | 7625 × 6098 | [![Canvas 14: Muscat Cove](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0014.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0014.jp2/full/1200,/0/default.jpg) |
| 15 | `Photo 355/1/15`, fol. 25r-a | “Minaret in Ormuz” | Minaret; Ormuz (candidate match: Hormuz Island) | 5358 × 8382 | [![Canvas 15: Minaret in Ormuz](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0015.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0015.jp2/full/1200,/0/default.jpg) |
| 16 | `Photo 355/1/16`, fol. 25r-b | “Bassidore Station” | Station; Bassidore (precise location unresolved) | 7615 × 6436 | [![Canvas 16: Bassidore Station](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0016.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0016.jp2/full/1200,/0/default.jpg) |
| 17 | `Photo 355/1/17`, fol. 55r | “Zanzibar”. Photographer: Sir John Kirk | Place view; Zanzibar (referent unresolved); photographer named by source | 8707 × 1401 | [![Canvas 17: Zanzibar](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0017.jp2/full/360,/0/default.jpg)](https://iiif.qdl.qa/iiif/images/81055/vdc_100023281998.0x000001/Photo%20355_1_0017.jp2/full/1200,/0/default.jpg) |

## Notes

- The source labels include ` (1/1)` after each caption; that indicates the
  source’s image sequence and is omitted from the table’s display caption.
  Folio locators in brackets are transcribed from the source labels.
- Canvases 1–16 have no named photographer in their labels. Canvas 17 explicitly
  names Sir John Kirk; that attribution is limited to print 17.
- Canvas pixel dimensions are those of the IIIF image resource, not physical
  print dimensions. The source provides physical measurements only for the
  album.
- Visual details verified from the accessible image derivatives:
  - **Canvas 8:** a long low building with repeated arched openings stands in
    sparse, sandy ground; a handwritten “Telegraph Station, Jask” caption is
    visible on the mount.
  - **Canvas 16:** a large building, a group of people outside it, and a ship
    by the water are visible. The image does not identify the people or their
    roles.
  - **Canvas 17:** a panoramic waterfront scene with numerous boats or ships
    and built structures along the shore. This visual reading does not
    disambiguate which Zanzibar location is shown.
- “Ruffar”, “Capitano”, and “Jellalee” are retained as captioned; identifying
  them with modern sites needs further evidence.
- The Manifest’s `license` value links to QDL’s `#share` anchor. Check QDL’s
  terms before image reuse; this report links to derivatives and does not
  redistribute them.
