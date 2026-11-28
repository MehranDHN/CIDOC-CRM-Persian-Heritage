# Sven Hedin: a CRM graph rendered as a report

*Generated 2026-11-28 12:40 UTC from the case-study Turtle graph.*

This file is not a second catalogue and it is not a sample. It is a
**projection of the whole loaded graph**: SPARQL lenses select persons,
events, every collection member, every access image, places, AAT/TGN
references, and Wikidata subjects. Markdown is only one possible output.

Query files live in [`queries/sven-hedin-report/`](../../queries/sven-hedin-report/).
They are run in the sequence below.

## Projection sequence

| Step | Query | Role |
|---:|---|---|
| 1 | load | Load RDF. Parse `examples/sven-hedin/sven-hedin.ttl` and `controlled-vocabularies/case_study_types.ttl` into one in-memory graph. |
| 2 | `01-person.rq` | Person and life events. Select every `E21 Person` with optional Wikidata alignment and birth/death time-spans. |
| 3 | `02-travel.rq` | Travel activities. Select typed `E7 Activity` expeditions and journeys, including `P5` containment. |
| 4 | `03-work.rq` | Work. Select the `E73 Information Object` and its `E65 Creation`. |
| 5 | `04-collections.rq` | Collections. Select every `E78 Collection` member. No gallery cap is applied. |
| 6 | `05-digital-images.rq` | Digital images. Select every `crmdig:D1` access-image URL so each carrier can render all of its images. |
| 7 | walk | Per-object CRM walks. For each collection member, follow identifiers, catalogue notes, `P2` AAT types, `P138` motifs/Wikidata, related `E13`/`P67` carriers, and every linked `D1` image. |
| 8 | `06-register.rq` | Register. Select register pages, transcribed entries, and IIIF canvases. |
| 9 | `07-places.rq` | Places. Select `E53 Place` nodes, coordinates, and `skos:exactMatch` authorities. |
| 10 | `08-aat-tgn.rq` | AAT and TGN references. Collect Getty AAT object types (`P2`) and TGN place alignments. |
| 11 | `09-wikidata-subjects.rq` | Wikidata subjects. Collect Wikidata URIs represented by `E36 Visual Item` nodes. |
| 12 | external | Authority labels. Ask the Wikidata MediaWiki API (`wbgetentities`) for English labels of each Q-id, and Getty SPARQL for AAT and TGN preferred English labels (with built-in fallbacks). |
| 13 | `10-sources.rq` | Sources. Select documentary `E31` nodes for the person, travel, and Internet Archive item. |
| 14 | `11-stats.rq` | Class inventory. Count instances by RDF class as a completeness check on the same graph. |

Rights remain source-specific. Catalogue pages and RDF records state Public
Domain or CC0 for many items; verify attribution before reuse.

### SPARQL lenses

#### Step 2. Person and life events

Select every `E21 Person` with optional Wikidata alignment and birth/death time-spans.

File: [`queries/sven-hedin-report/01-person.rq`](../../queries/sven-hedin-report/01-person.rq)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX crmdig: <http://www.cidoc-crm.org/cidoc-crm/CRMdig/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX vocab: <https://example.org/cidoc_crm_persian_heritage/vocab/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?person ?label ?wikidata ?birthBegin ?deathEnd
WHERE {
  ?person a crm:E21_Person ;
          rdfs:label ?label .
  OPTIONAL { ?person skos:exactMatch ?wikidata . }
  OPTIONAL {
    ?birth a crm:E67_Birth ;
           crm:P98_brought_into_life ?person ;
           crm:P4_has_time-span ?bts .
    ?bts crm:P82a_begin_of_the_begin ?birthBegin .
  }
  OPTIONAL {
    ?death a crm:E69_Death ;
           crm:P100_was_death_of ?person ;
           crm:P4_has_time-span ?dts .
    ?dts crm:P82b_end_of_the_end ?deathEnd .
  }
}
```

#### Step 3. Travel activities

Select typed `E7 Activity` expeditions and journeys, including `P5` containment.

File: [`queries/sven-hedin-report/02-travel.rq`](../../queries/sven-hedin-report/02-travel.rq)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX crmdig: <http://www.cidoc-crm.org/cidoc-crm/CRMdig/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX vocab: <https://example.org/cidoc_crm_persian_heritage/vocab/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?activity ?label ?typeLabel ?begin ?end ?parent ?parentLabel
WHERE {
  ?activity a crm:E7_Activity ;
            rdfs:label ?label ;
            crm:P2_has_type ?type .
  ?type rdfs:label ?typeLabel .
  OPTIONAL {
    ?activity crm:P4_has_time-span ?ts .
    OPTIONAL { ?ts crm:P82a_begin_of_the_begin ?begin . }
    OPTIONAL { ?ts crm:P82b_end_of_the_end ?end . }
  }
  OPTIONAL {
    ?parent crm:P5_consists_of ?activity ;
            rdfs:label ?parentLabel .
  }
  FILTER(LANG(?label) = "en" || LANG(?label) = "")
  FILTER(LANG(?typeLabel) = "en" || LANG(?typeLabel) = "")
}
ORDER BY ?begin ?label
```

#### Step 4. Work

Select the `E73 Information Object` and its `E65 Creation`.

File: [`queries/sven-hedin-report/03-work.rq`](../../queries/sven-hedin-report/03-work.rq)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX crmdig: <http://www.cidoc-crm.org/cidoc-crm/CRMdig/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX vocab: <https://example.org/cidoc_crm_persian_heritage/vocab/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?work ?workLabel ?creation ?creationLabel ?note
WHERE {
  ?creation a crm:E65_Creation ;
            crm:P94_has_created ?work ;
            rdfs:label ?creationLabel .
  ?work a crm:E73_Information_Object ;
        rdfs:label ?workLabel .
  OPTIONAL { ?work crm:P3_has_note ?note . }
  FILTER(LANG(?workLabel) = "en" || LANG(?workLabel) = "")
}
```

#### Step 5. Collections

Select every `E78 Collection` member. No gallery cap is applied.

File: [`queries/sven-hedin-report/04-collections.rq`](../../queries/sven-hedin-report/04-collections.rq)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX crmdig: <http://www.cidoc-crm.org/cidoc-crm/CRMdig/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX vocab: <https://example.org/cidoc_crm_persian_heritage/vocab/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?collection ?label ?note ?member
WHERE {
  ?collection a crm:E78_Collection ;
              rdfs:label ?label ;
              crm:P46_is_composed_of ?member .
  OPTIONAL { ?collection crm:P3_has_note ?note . }
  FILTER(LANG(?label) = "en" || LANG(?label) = "")
}
ORDER BY ?label
```

#### Step 6. Digital images

Select every `crmdig:D1` access-image URL so each carrier can render all of its images.

File: [`queries/sven-hedin-report/05-digital-images.rq`](../../queries/sven-hedin-report/05-digital-images.rq)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX crmdig: <http://www.cidoc-crm.org/cidoc-crm/CRMdig/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX vocab: <https://example.org/cidoc_crm_persian_heritage/vocab/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT DISTINCT ?digital ?url ?carrier
WHERE {
  ?digital a crmdig:D1_Digital_Object ;
           rdfs:seeAlso ?url .
  OPTIONAL { ?digital crm:P67_refers_to ?carrier . }
  FILTER(
    CONTAINS(LCASE(STR(?url)), "/image/")
    || CONTAINS(LCASE(STR(?url)), ".jpg")
    || CONTAINS(LCASE(STR(?url)), ".jpeg")
    || CONTAINS(LCASE(STR(?url)), "/iiif/")
  )
}
ORDER BY ?carrier ?url
```

#### Step 8. Register

Select register pages, transcribed entries, and IIIF canvases.

File: [`queries/sven-hedin-report/06-register.rq`](../../queries/sven-hedin-report/06-register.rq)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX crmdig: <http://www.cidoc-crm.org/cidoc-crm/CRMdig/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX vocab: <https://example.org/cidoc_crm_persian_heritage/vocab/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?page ?pageLabel ?pageId ?entry ?entryLabel ?entryText
       ?photo ?photoLabel ?photoId ?canvas ?manifestUrl
WHERE {
  ?page a crm:E84_Information_Carrier ;
        rdfs:label ?pageLabel ;
        crm:P128_carries ?pageText .
  ?pageText crm:P106_is_composed_of ?entry .
  ?entry a crm:E33_Linguistic_Object ;
         rdfs:label ?entryLabel ;
         crm:P190_has_symbolic_content ?entryText .
  OPTIONAL { ?entry crm:P67_refers_to ?photo .
             ?photo rdfs:label ?photoLabel .
             OPTIONAL { ?photo crm:P1_is_identified_by ?pid .
                        ?pid crm:P190_has_symbolic_content ?photoId . } }
  OPTIONAL { ?page crm:P1_is_identified_by ?pgid .
             ?pgid crm:P190_has_symbolic_content ?pageId . }
  OPTIONAL {
    ?canvas a crmdig:D1_Digital_Object ;
            crm:P67_refers_to ?page .
    OPTIONAL {
      ?manifest crm:P106_is_composed_of ?canvas ;
                rdfs:seeAlso ?manifestUrl .
    }
  }
  FILTER(LANG(?pageLabel) = "en" || LANG(?pageLabel) = "")
}
```

#### Step 9. Places

Select `E53 Place` nodes, coordinates, and `skos:exactMatch` authorities.

File: [`queries/sven-hedin-report/07-places.rq`](../../queries/sven-hedin-report/07-places.rq)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX crmdig: <http://www.cidoc-crm.org/cidoc-crm/CRMdig/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX vocab: <https://example.org/cidoc_crm_persian_heritage/vocab/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?place ?label ?lat ?long ?note ?match
WHERE {
  ?place a crm:E53_Place ;
         rdfs:label ?label .
  OPTIONAL { ?place geo:lat ?lat ; geo:long ?long . }
  OPTIONAL { ?place crm:P3_has_note ?note . }
  OPTIONAL { ?place skos:exactMatch ?match . }
  FILTER(LANG(?label) = "en" || LANG(?label) = "")
}
ORDER BY ?label
```

#### Step 10. AAT and TGN references

Collect Getty AAT object types (`P2`) and TGN place alignments.

File: [`queries/sven-hedin-report/08-aat-tgn.rq`](../../queries/sven-hedin-report/08-aat-tgn.rq)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX crmdig: <http://www.cidoc-crm.org/cidoc-crm/CRMdig/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX vocab: <https://example.org/cidoc_crm_persian_heritage/vocab/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT DISTINCT ?resource ?resourceLabel ?property ?authority
WHERE {
  {
    ?resource crm:P2_has_type ?authority .
    BIND(crm:P2_has_type AS ?property)
    FILTER(CONTAINS(STR(?authority), "vocab.getty.edu/aat"))
  }
  UNION
  {
    ?resource skos:exactMatch ?authority .
    BIND(skos:exactMatch AS ?property)
    FILTER(
      CONTAINS(STR(?authority), "vocab.getty.edu/tgn")
      || CONTAINS(STR(?authority), "vocab.getty.edu/page/tgn")
    )
  }
  OPTIONAL { ?resource rdfs:label ?resourceLabel . }
}
ORDER BY ?authority ?resource
```

#### Step 11. Wikidata subjects

Collect Wikidata URIs represented by `E36 Visual Item` nodes.

File: [`queries/sven-hedin-report/09-wikidata-subjects.rq`](../../queries/sven-hedin-report/09-wikidata-subjects.rq)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX crmdig: <http://www.cidoc-crm.org/cidoc-crm/CRMdig/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX vocab: <https://example.org/cidoc_crm_persian_heritage/vocab/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT DISTINCT ?carrier ?wikidata
WHERE {
  ?carrier crm:P65_shows_visual_item ?visual .
  ?visual crm:P138_represents ?wikidata .
  FILTER(CONTAINS(STR(?wikidata), "wikidata.org/entity/"))
}
ORDER BY ?carrier ?wikidata
```

#### Step 13. Sources

Select documentary `E31` nodes for the person, travel, and Internet Archive item.

File: [`queries/sven-hedin-report/10-sources.rq`](../../queries/sven-hedin-report/10-sources.rq)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX crmdig: <http://www.cidoc-crm.org/cidoc-crm/CRMdig/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX vocab: <https://example.org/cidoc_crm_persian_heritage/vocab/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT DISTINCT ?doc ?label ?url
WHERE {
  ?doc a crm:E31_Document ;
       rdfs:label ?label .
  OPTIONAL { ?doc rdfs:seeAlso ?url . }
  {
    ?doc crm:P70_documents ?person .
    ?person a crm:E21_Person .
  } UNION {
    ?doc crm:P70_documents ?activity .
    ?activity crm:P2_has_type ?type .
    VALUES ?type { vocab:expedition vocab:journey }
  } UNION {
    ?doc crm:P70_documents ?life .
    { ?life a crm:E67_Birth } UNION { ?life a crm:E69_Death }
  } UNION {
    ?doc crm:P70_documents ?item .
    ?item a crmdig:D1_Digital_Object .
    FILTER(CONTAINS(LCASE(STR(?label)), "internet archive"))
  }
  FILTER(LANG(?label) = "en" || LANG(?label) = "")
}
ORDER BY ?label
```

#### Step 14. Class inventory

Count instances by RDF class as a completeness check on the same graph.

File: [`queries/sven-hedin-report/11-stats.rq`](../../queries/sven-hedin-report/11-stats.rq)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX crmdig: <http://www.cidoc-crm.org/cidoc-crm/CRMdig/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX vocab: <https://example.org/cidoc_crm_persian_heritage/vocab/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?class (COUNT(DISTINCT ?s) AS ?n)
WHERE { ?s a ?class }
GROUP BY ?class
ORDER BY DESC(?n)
```

## Person

![Sven Hedin](https://commons.wikimedia.org/wiki/Special:FilePath/Sven_Hedin_01.jpg?width=900)

*Portrait retrieved from Wikidata `Q154759` (`wdt:P18`), following `skos:exactMatch` on the CRM person entity.*

[Sven Hedin](https://www.wikidata.org/wiki/Q154759) is modelled as `crm:E21_Person`. The Foundation-documented life dates are **1865-02-19 – 1952-11-26**. Wikidata alignment: [Sven Hedin](https://www.wikidata.org/wiki/Q154759) (`Q154759`).

## Travel activities

These rows are `E7 Activity` instances typed with the shared project
vocabulary (`expedition`, `journey`). Photographic productions are kept
out of this view even though they are also events in the same graph.

```mermaid
timeline
    title Documented life and travel events
    1865 : Birth
    1886 : Hedin's 1886 Persia journey as represented in the Foundation KML
    1890 : Hedin's 1890-1891 journey with a route to Damavand in the Foundation KML
    1893 : First Central Asian expedition of Sven Hedin
    1899 : Second Central Asian expedition of Sven Hedin
    1905 : Third Central Asian expedition of Sven Hedin
    1906 : Persia route segment labelled 1906 in the Foundation KML
    1916 : Sven Hedin's 1916 journey to the Middle East
    1952 : Death
```

| Date | Type | Activity | Contained in |
|---|---|---|---|
| 1886 | journey | Hedin's 1886 Persia journey as represented in the Foundation KML |  |
| 1890–1891 | journey | Hedin's 1890-1891 journey with a route to Damavand in the Foundation KML |  |
| 1893–1897 | expedition | First Central Asian expedition of Sven Hedin |  |
| 1899–1902 | expedition | Second Central Asian expedition of Sven Hedin |  |
| 1905–1909 | expedition | Third Central Asian expedition of Sven Hedin |  |
| 1906 | journey | Persia route segment labelled 1906 in the Foundation KML | Third Central Asian expedition of Sven Hedin |
| 1916 | journey | Sven Hedin's 1916 journey to the Middle East |  |

## Work

Through Asia is an `E73 Information Object` created in an `E65 Creation` event (Creation of the work Through Asia). Bibliographic detail is intentionally thin in the graph, so this view stays thin as well.

> Provisional work-level record. Verify the bibliographic identity, original title, languages, editions, and publication dates against catalog records before adding those claims.

## Illustrated selections

Each `E78 Collection` is a project grouping, not a historical album.
Images are `crmdig:D1 Digital Object` resources already linked from the
graph. **Every collection member and every access image is included.**
Each card lists AAT type, catalogue keywords, CRM motifs, Wikidata
subjects with labels, leftover source motif terms, and referenced images.

## Project-curated selection of six Rabat-gur photographs

A project grouping of separately catalogued photographs; this is not asserted to be a historical album or a published digital collection. The AAT type 300046300 was supplied for this case study; verify its current Getty label before publication.

**6** of **6** members in this grouping.

### 1026.0239

![Photograph 1026.0239](https://collections.smvk.se/carlotta-em/web/image/zoom/4290949/1026.0239_na.jpg)

![Photograph 1026.0239 (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/1543349/image.jpg)

![Photograph 1026.0239 (3)](https://collections.smvk.se/carlotta-em/web/image/zoom/25768197/text-onr%3B0005_bak.jpg)

![Photograph 1026.0239 (4)](https://collections.smvk.se/carlotta-em/web/image/zoom/25768193/text-onr%3B0005.jpg)

*Photograph 1026.0239*  
1906-02-25 – 1906-02-26 · Rabat-gur, Iran (catalogue place-name) · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543528)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Rabat-gur, Iran (catalogue place-name)

**Motifs (`P138`)**

- arch / valv
- baggage / packning
- brick / tegel
- building / byggnad
- camel / kamel
- caravanserai / karavanseraj
- men / män
- mountain / berg
- saddle / sadel
- sacks / säckar
- turban

**References**

<img src="https://collections.smvk.se/carlotta-em/web/image/zoom/25765231/onr%3B0005.jpg" alt="onr;0005" width="180" />

- onr;0005 (drawing) — Catalogue related to

<img src="https://iiif.archive.org/iiif/text-SHv1_images$39/full/240,/0/default.jpg" alt="text-SHv1.0039" width="180" />

- text-SHv1.0039 (register page) — register entry refers to this image
  - 494 Karavanseraj Rabat-gur

**Identifiers**

- 1026.0239
- H.494
- 1021.III.0239
- OLTI:71

### 1026.0240

![Photograph 1026.0240](https://collections.smvk.se/carlotta-em/web/image/zoom/1543353/image.jpg)

*Photograph 1026.0240*  
photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543529)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Rabat-gur, Iran (catalogue place-name)

**Motifs (`P138`)**

- arch / valv
- baggage / packning
- brick / tegel
- building / byggnad
- camel / kamel
- caravanserai / karavanseraj
- men / män
- saddle / sadel
- sacks / säckar

### 1026.0265

![Photograph 1026.0265](https://collections.smvk.se/carlotta-em/web/image/zoom/4291712/1026.0265_na.jpg)

![Photograph 1026.0265 (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/26884465/1026.0265_1021.III-bearb.jpg)

![Photograph 1026.0265 (3)](https://collections.smvk.se/carlotta-em/web/image/zoom/1543361/image.jpg)

*Photograph 1026.0265*  
Rabat-gur, Iran (catalogue place-name) · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543531)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Rabat-gur, Iran (catalogue place-name)

**Motifs (`P138`)**

- caravan / karavan

### 1026.0266

![Photograph 1026.0266](https://collections.smvk.se/carlotta-em/web/image/zoom/4291721/1026.0266_na.jpg)

![Photograph 1026.0266 (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/1543365/image.jpg)

*Photograph 1026.0266*  
Rabat-gur, Iran (catalogue place-name) · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543532)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Rabat-gur, Iran (catalogue place-name)

**Motifs (`P138`)**

- arch / valv
- baggage / packning
- brick / tegel
- building / byggnad
- camel / kamel
- caravanserai / karavanseraj
- headwear / huvudbonad
- men / män
- saddle / sadel
- sacks / säckar
- turban

### 1026.0602

![Photograph 1026.0602](https://collections.smvk.se/carlotta-em/web/image/zoom/4293185/1026.0602_na.jpg)

![Photograph 1026.0602 (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/1559623/image.jpg)

*Photograph 1026.0602*  
Rabat-gur, Iran (catalogue place-name) · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1559661)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Rabat-gur, Iran (catalogue place-name)

**Motifs (`P138`)**

- alcove / alkov
- arch / valv
- baggage / packning
- camel / kamel
- caravanserai / karavanseraj
- group portrait / gruppbild

### 1026.0647

![Photograph 1026.0647](https://collections.smvk.se/carlotta-em/web/image/zoom/4293218/1026.0647_na.jpg)

![Photograph 1026.0647 (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/1543517/image.jpg)

*Photograph 1026.0647*  
Rabat-gur, Iran (catalogue place-name) · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543572)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Rabat-gur, Iran (catalogue place-name)

**Motifs (`P138`)**

- arch / valv
- baggage / packning
- camel / kamel
- caravanserai / karavanseraj
- desert / öken
- dromedary / dromedar

## Project-curated Tabas photograph and drawing selection

A research selection of 64 Carlotta photograph records and 3 drawing records for the Tabas case study. This is not asserted to be a historical album assembled by Hedin or the museum.

**67** of **67** members in this grouping.

### 1026.0160a

![Hästar passerar tältet i Tekkieh-trädgården.](https://collections.smvk.se/carlotta-em/web/image/zoom/4289558/1026.0160a_nd.jpg)

*Hästar passerar tältet i Tekkieh-trädgården.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4287992)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Motifs (`P138`)**

- arch / valv
- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- architectural structure
- Torg
- tent
- shelter
- horse
- Equidae

**Wikidata subjects (`P138`)**

- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [square (`Q174782`)](https://www.wikidata.org/wiki/Q174782)
- [tent (`Q170544`)](https://www.wikidata.org/wiki/Q170544)
- [horse (`Q726`)](https://www.wikidata.org/wiki/Q726)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

### 1026.0160b

![Häst med korgar på ryggen framför tältet i Tekkieh-trädgården.](https://collections.smvk.se/carlotta-em/web/image/zoom/4289562/1026.0160b_nd.jpg)

*Häst med korgar på ryggen framför tältet i Tekkieh-trädgården.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4287993)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- palmträd
- byggnad
- liggande bild

**Motifs (`P138`)**

- baggage / packning
- group portrait / gruppbild

**Further source motif terms**

- horse
- Equidae
- crowd
- group of humans
- Equus africanus asinus
- gasket
- tent
- shelter

**Wikidata subjects (`P138`)**

- [horse (`Q726`)](https://www.wikidata.org/wiki/Q726)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [donkey (`Q19707`)](https://www.wikidata.org/wiki/Q19707)
- [gasket (`Q1132541`)](https://www.wikidata.org/wiki/Q1132541)
- [tent (`Q170544`)](https://www.wikidata.org/wiki/Q170544)

### 1026.0161a

![Barn rider på hästar/åsnor framför tältet i Tekkieh-trädgården.](https://collections.smvk.se/carlotta-em/web/image/zoom/4289566/1026.0161a_nd.jpg)

*Barn rider på hästar/åsnor framför tältet i Tekkieh-trädgården.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4287994)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild
- barn

**Motifs (`P138`)**

- group portrait / gruppbild

**Further source motif terms**

- hinny
- child
- human
- tent
- shelter

**Wikidata subjects (`P138`)**

- [hinny (`Q217584`)](https://www.wikidata.org/wiki/Q217584)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [child (`Q7569`)](https://www.wikidata.org/wiki/Q7569)
- [tent (`Q170544`)](https://www.wikidata.org/wiki/Q170544)

### 1026.0161b

![Pojke leder en häst bredvid tältet i Tekkieh-trädgården.](https://collections.smvk.se/carlotta-em/web/image/zoom/4289570/1026.0161b_nd.jpg)

*Pojke leder en häst bredvid tältet i Tekkieh-trädgården.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4287995)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Motifs (`P138`)**

- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- tent
- shelter
- architectural structure
- crowd
- group of humans
- horse
- Equidae

**Wikidata subjects (`P138`)**

- [tent (`Q170544`)](https://www.wikidata.org/wiki/Q170544)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [horse (`Q726`)](https://www.wikidata.org/wiki/Q726)

### 1026.0223

![A harem cortyard in Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/4290945/1026.0223_na.jpg)

*A harem cortyard in Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4287996)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild
- innergård
- fönsterlucka

**Motifs (`P138`)**

- arch / valv
- group portrait / gruppbild
- headwear / huvudbonad

**Further source motif terms**

- veil
- headcloth
- woman
- doorway

**Wikidata subjects (`P138`)**

- [veil (`Q6497446`)](https://www.wikidata.org/wiki/Q6497446)
- [woman (`Q467`)](https://www.wikidata.org/wiki/Q467)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [doorway (`Q21263223`)](https://www.wikidata.org/wiki/Q21263223)

**Identifiers**

- 1026.0223
- H.487 [skiopt]
- OLTI:48
- III.a.223

### 1026.0268

![Tebbes, Persia](https://collections.smvk.se/carlotta-em/web/image/zoom/4291739/1026.0268_na.jpg)

*Tebbes, Persia*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4287997)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien

**Motifs (`P138`)**

- building / byggnad

**Further source motif terms**

- man
- crowd
- group of humans
- architectural structure
- Torg

**Wikidata subjects (`P138`)**

- [man (`Q8441`)](https://www.wikidata.org/wiki/Q8441)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [square (`Q174782`)](https://www.wikidata.org/wiki/Q174782)

**Identifiers**

- 1026.0268
- III.a.268

### 1026.0272

![Tebbes, Persia. In the middle the great mosque and the minaret.](https://collections.smvk.se/carlotta-em/web/image/zoom/1543385/image.jpg)

![Tebbes, Persia. In the middle the great mosque and the minaret. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291970/1026.0272_na.jpg)

*Tebbes, Persia. In the middle the great mosque and the minaret.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543537)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Motifs (`P138`)**

- arch / valv
- brick / tegel
- building / byggnad

**Further source motif terms**

- Lerhus
- mosque
- tree
- woody plant
- city
- town
- tower
- steeple

**Wikidata subjects (`P138`)**

- [mud building (`Q10559584`)](https://www.wikidata.org/wiki/Q10559584)
- [mosque (`Q32815`)](https://www.wikidata.org/wiki/Q32815)
- [tree (`Q10884`)](https://www.wikidata.org/wiki/Q10884)
- [desert (`Q8514`)](https://www.wikidata.org/wiki/Q8514)
- [city (`Q515`)](https://www.wikidata.org/wiki/Q515)
- [tower (`Q12518`)](https://www.wikidata.org/wiki/Q12518)
- [steeple (`Q5191724`)](https://www.wikidata.org/wiki/Q5191724)

**References**

<img src="https://iiif.archive.org/iiif/text-SHv1_images$39/full/240,/0/default.jpg" alt="text-SHv1.0039" width="180" />

- text-SHv1.0039 (register page) — register entry refers to this image
  - 507 Vy över " " 80

- text-SHv2.0149 (register page) — register entry refers to this image
  - 272 . / D:o. Stora moskén och minare-ten. / D:o 80.

**Identifiers**

- 1026.0272
- H.507 [skiopt]
- 1021.III.0272
- OLTI:150

### 1026.0274

![Street leading to the mosque in Tebbes, Persia](https://collections.smvk.se/carlotta-em/web/image/zoom/1543389/image.jpg)

![Street leading to the mosque in Tebbes, Persia (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291784/1026.0274_na.jpg)

*Street leading to the mosque in Tebbes, Persia*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543538)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- stående bild

**Motifs (`P138`)**

- arch / valv
- building / byggnad
- group portrait / gruppbild
- headwear / huvudbonad
- turban

**Further source motif terms**

- architectural structure
- transport infrastructure
- street
- tower
- steeple

**Wikidata subjects (`P138`)**

- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [street (`Q79007`)](https://www.wikidata.org/wiki/Q79007)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [tower (`Q12518`)](https://www.wikidata.org/wiki/Q12518)
- [steeple (`Q5191724`)](https://www.wikidata.org/wiki/Q5191724)

**Identifiers**

- 1026.0274
- H.509 [skiopt]
- OLTI:151
- 1021.III.0274

### 1026.0275

![Palms in a garden in Tebbes, Persia](https://collections.smvk.se/carlotta-em/web/image/zoom/4291793/1026.0275_na.jpg)

*Palms in a garden in Tebbes, Persia*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4287998)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- stående bild

**Further source motif terms**

- soil
- granular material
- garden

**Wikidata subjects (`P138`)**

- [soil (`Q36133`)](https://www.wikidata.org/wiki/Q36133)
- [garden (`Q1107656`)](https://www.wikidata.org/wiki/Q1107656)

**Identifiers**

- 1026.0275
- III.a.275
- OLTI:155

### 1026.0276

![Venue: Baq-i No Divan Khana Saray [Iranian spelling Bagh-e No Saray-e Divan Khaneh ie. Government's New Garden or how Hedin wrote in his book Governor's Garden]
People: (right to left) Holding the chair standing guy in white or light colored cloth is Mirza Muhammad Ali Munshibashi (Governor's Secretary), Boy sitting on the chair is most likely Muhammad Hasan Khan (Governor's son), next to him Abul Qasim Khan Imad ul-Mulk III (Governor of Tun and Tabas), next to him the cleric is Mirza Ghulam Hussein Mutevali Haqi (Chief Custodian of the shrine of Imamzada Hussein Ibn Kazim in Tabas), next to him the young man is most likely Ibrahim Khan (Governor's eldest son), standing behind Ibrahim Khan is most likely Mihdi Bek and the white turbaned cleric ie second guy standing to his left is most likely Haj Asadullah (only Haj Asadullah's white turban is visible).
Name of the Dynasty: Arab Sheibani Zangooyi, Arab Sheybani Zangooyi, Bani Sheyban, Bani Sheiban.](https://collections.smvk.se/carlotta-em/web/image/zoom/1543393/image.jpg)

![Venue: Baq-i No Divan Khana Saray [Iranian spelling Bagh-e No Saray-e Divan Khaneh ie. Government's New Garden or how Hedin wrote in his book Governor's Garden]
People: (right to left) Holding the chair standing guy in white or light colored cloth is Mirza Muhammad Ali Munshibashi (Governor's Secretary), Boy sitting on the chair is most likely Muhammad Hasan Khan (Governor's son), next to him Abul Qasim Khan Imad ul-Mulk III (Governor of Tun and Tabas), next to him the cleric is Mirza Ghulam Hussein Mutevali Haqi (Chief Custodian of the shrine of Imamzada Hussein Ibn Kazim in Tabas), next to him the young man is most likely Ibrahim Khan (Governor's eldest son), standing behind Ibrahim Khan is most likely Mihdi Bek and the white turbaned cleric ie second guy standing to his left is most likely Haj Asadullah (only Haj Asadullah's white turban is visible).
Name of the Dynasty: Arab Sheibani Zangooyi, Arab Sheybani Zangooyi, Bani Sheyban, Bani Sheiban. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291802/1026.0276_na.jpg)

*Venue: Baq-i No Divan Khana Saray [Iranian spelling Bagh-e No Saray-e Divan Khaneh ie. Government's New Garden or how Hedin wrote in his book Governor's Garden]
People: (right to left) Holding the chair standing guy in white or light colored cloth is Mirza Muhammad Ali Munshibashi (Governor's Secretary), Boy sitting on the chair is most likely Muhammad Hasan Khan (Governor's son), next to him Abul Qasim Khan Imad ul-Mulk III (Governor of Tun and Tabas), next to him the cleric is Mirza Ghulam Hussein Mutevali Haqi (Chief Custodian of the shrine of Imamzada Hussein Ibn Kazim in Tabas), next to him the young man is most likely Ibrahim Khan (Governor's eldest son), standing behind Ibrahim Khan is most likely Mihdi Bek and the white turbaned cleric ie second guy standing to his left is most likely Haj Asadullah (only Haj Asadullah's white turban is visible).
Name of the Dynasty: Arab Sheibani Zangooyi, Arab Sheybani Zangooyi, Bani Sheyban, Bani Sheiban.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543539)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Mohammad Hassan Khan Emadolmamalek
- Mutevali
- Mirza Gholam Hossein Motevali Haghi
- Salar-i Arfa
- Imad ul-Mamalik
- Ebrahim Khan Sardar-e Mokarram
- Mehdi Beyk
- Abolghasem Khan Emadolmolk
- Imad ul-Mulk III
- Haj Asadollah
- Asien
- liggande bild

**Motifs (`P138`)**

- group portrait / gruppbild

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

**Identifiers**

- 1026.0276
- OLTI:152
- H.510 [skiopt]
- 1021.III.0276

### 1026.0279

![The big tamarisk tree outside Tebbes, Persia](https://collections.smvk.se/carlotta-em/web/image/zoom/3257164/1026.0279_011.jpg)

![The big tamarisk tree outside Tebbes, Persia (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291829/1026.0279_na.jpg)

*The big tamarisk tree outside Tebbes, Persia*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/3257161)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Motifs (`P138`)**

- camel / kamel

**Further source motif terms**

- tree
- woody plant
- Camelus
- ungulate

**Wikidata subjects (`P138`)**

- [tree (`Q10884`)](https://www.wikidata.org/wiki/Q10884)
- [Camelus (`Q7375`)](https://www.wikidata.org/wiki/Q7375)

**Identifiers**

- 1026.0279
- III.a.279

### 1026.0280

![The tekkieh place in Tebbes, Persia, place of the Hussein rituals](https://collections.smvk.se/carlotta-em/web/image/zoom/4291838/1026.0280_na.jpg)

*The tekkieh place in Tebbes, Persia, place of the Hussein rituals*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4287999)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- barn
- kvinnor
- män
- liggande bild
- Träd

**Motifs (`P138`)**

- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- architectural structure
- Torg
- crowd
- group of humans

**Wikidata subjects (`P138`)**

- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [square (`Q174782`)](https://www.wikidata.org/wiki/Q174782)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)

**Identifiers**

- 1026.0280
- III.a.280
- OLTI:156

### 1026.0281

![The market square in Tebbes, Persia](https://collections.smvk.se/carlotta-em/web/image/zoom/1543401/image.jpg)

![The market square in Tebbes, Persia (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291847/1026.0281_na.jpg)

*The market square in Tebbes, Persia*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543543)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Motifs (`P138`)**

- arch / valv
- building / byggnad
- camel / kamel
- group portrait / gruppbild
- headwear / huvudbonad
- turban

**Further source motif terms**

- economy
- market
- architectural structure
- hookah
- child
- human
- woman
- Camelus
- ungulate
- man
- Torg
- crowd
- group of humans
- veil
- headcloth

**Wikidata subjects (`P138`)**

- [market (`Q37654`)](https://www.wikidata.org/wiki/Q37654)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [hookah (`Q105397`)](https://www.wikidata.org/wiki/Q105397)
- [child (`Q7569`)](https://www.wikidata.org/wiki/Q7569)
- [woman (`Q467`)](https://www.wikidata.org/wiki/Q467)
- [Camelus (`Q7375`)](https://www.wikidata.org/wiki/Q7375)
- [man (`Q8441`)](https://www.wikidata.org/wiki/Q8441)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [square (`Q174782`)](https://www.wikidata.org/wiki/Q174782)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)
- [veil (`Q6497446`)](https://www.wikidata.org/wiki/Q6497446)

**Identifiers**

- 1026.0281
- H.512 [skiopt]
- OLTI:162
- 1021.III.0281

### 1026.0282

![The tomb of Imamsadeh Sultan Hussein Risa outside Tebbes, Persia](https://collections.smvk.se/carlotta-em/web/image/zoom/1543405/image.jpg)

![The tomb of Imamsadeh Sultan Hussein Risa outside Tebbes, Persia (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291856/1026.0282_na.jpg)

*The tomb of Imamsadeh Sultan Hussein Risa outside Tebbes, Persia*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543544)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Motifs (`P138`)**

- arch / valv
- brick / tegel
- building / byggnad

**Further source motif terms**

- architectural structure
- wall
- grave
- cultural property
- granular material
- sand

**Wikidata subjects (`P138`)**

- [wall (`Q42948`)](https://www.wikidata.org/wiki/Q42948)
- [grave (`Q173387`)](https://www.wikidata.org/wiki/Q173387)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [desert (`Q8514`)](https://www.wikidata.org/wiki/Q8514)
- [sand (`Q34679`)](https://www.wikidata.org/wiki/Q34679)

**Identifiers**

- 1026.0282
- OLTI:165
- 1021.III.0282

### 1026.0283

![The minaret in Tebbes, Persia](https://collections.smvk.se/carlotta-em/web/image/zoom/1543409/image.jpg)

![The minaret in Tebbes, Persia (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291865/1026.0283_na.jpg)

*The minaret in Tebbes, Persia*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543545)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- stående bild

**Motifs (`P138`)**

- arch / valv
- brick / tegel
- group portrait / gruppbild
- headwear / huvudbonad

**Further source motif terms**

- road
- thoroughfare
- headgear
- clothing
- mosque
- granular material
- sand

**Wikidata subjects (`P138`)**

- [road (`Q34442`)](https://www.wikidata.org/wiki/Q34442)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [headgear (`Q14952`)](https://www.wikidata.org/wiki/Q14952)
- [mosque (`Q32815`)](https://www.wikidata.org/wiki/Q32815)
- [sand (`Q34679`)](https://www.wikidata.org/wiki/Q34679)

**Identifiers**

- 1026.0283
- 1021.III.0283
- OLTI:154

### 1026.0284

![Street in Tebbes, Persia](https://collections.smvk.se/carlotta-em/web/image/zoom/4291874/1026.0284_na.jpg)

*Street in Tebbes, Persia*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288000)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- stående bild

**Motifs (`P138`)**

- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- transport infrastructure
- street
- architectural structure
- Lerhus

**Wikidata subjects (`P138`)**

- [street (`Q79007`)](https://www.wikidata.org/wiki/Q79007)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [mud building (`Q10559584`)](https://www.wikidata.org/wiki/Q10559584)

**Identifiers**

- 1026.0284
- OLTI:169
- H.513 [skiopt]
- III.a.284

### 1026.0285

![The daughter of the seid, Tebbes, Persia](https://collections.smvk.se/carlotta-em/web/image/zoom/1559234/image.jpg)

![The daughter of the seid, Tebbes, Persia (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291883/1026.0285_na.jpg)

*The daughter of the seid, Tebbes, Persia*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1526585)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- stående bild

**Further source motif terms**

- child
- human
- girl
- chair
- seat

**Wikidata subjects (`P138`)**

- [child (`Q7569`)](https://www.wikidata.org/wiki/Q7569)
- [girl (`Q3031`)](https://www.wikidata.org/wiki/Q3031)
- [chair (`Q15026`)](https://www.wikidata.org/wiki/Q15026)

**Identifiers**

- 1026.0285
- H.514 [skiopt]
- 1021.III.0285
- OLTI:170

### 1026.0286

![Venue: unknown. Mirza Ghulam Hussein Mutevali Haqi [Mirza Gholam Hossein Motevali Haghi] (Chief Custodian of the shrine Imamzada Hussein Ibn Kazim in Tabas]. Alternative spellings for the name of the shrine: Emamzadeh Hossein Ibn Kazem or Imamzadeh Hossein Ibn Kazem](https://collections.smvk.se/carlotta-em/web/image/zoom/1543413/image.jpg)

![Venue: unknown. Mirza Ghulam Hussein Mutevali Haqi [Mirza Gholam Hossein Motevali Haghi] (Chief Custodian of the shrine Imamzada Hussein Ibn Kazim in Tabas]. Alternative spellings for the name of the shrine: Emamzadeh Hossein Ibn Kazem or Imamzadeh Hossein Ibn Kazem (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291892/1026.0286_na.jpg)

*Venue: unknown. Mirza Ghulam Hussein Mutevali Haqi [Mirza Gholam Hossein Motevali Haghi] (Chief Custodian of the shrine Imamzada Hussein Ibn Kazim in Tabas]. Alternative spellings for the name of the shrine: Emamzadeh Hossein Ibn Kazem or Imamzadeh Hossein Ibn Kazem*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543546)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Mutevali
- Mirza Gholam Hossein Motevali Haghi
- Asien
- liggande bild

**Motifs (`P138`)**

- group portrait / gruppbild
- headwear / huvudbonad

**Further source motif terms**

- child
- human
- tree
- woody plant
- headgear
- clothing
- garden
- fountain
- architectural structure
- man
- oxide
- water

**Wikidata subjects (`P138`)**

- [child (`Q7569`)](https://www.wikidata.org/wiki/Q7569)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [tree (`Q10884`)](https://www.wikidata.org/wiki/Q10884)
- [headgear (`Q14952`)](https://www.wikidata.org/wiki/Q14952)
- [garden (`Q1107656`)](https://www.wikidata.org/wiki/Q1107656)
- [fountain (`Q483453`)](https://www.wikidata.org/wiki/Q483453)
- [man (`Q8441`)](https://www.wikidata.org/wiki/Q8441)
- [water (`Q283`)](https://www.wikidata.org/wiki/Q283)

**Identifiers**

- 1026.0286
- 1021.III.0286
- OLTI:153
- H.515 [skiopt]

### 1026.0287

![Palm trees in Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/1543417/image.jpg)

![Palm trees in Tebbes, Persia. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291901/1026.0287_na.jpg)

*Palm trees in Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543547)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- barn
- liggande bild
- man

**Motifs (`P138`)**

- group portrait / gruppbild

**Further source motif terms**

- field
- arable land
- architectural structure
- wall

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [field (`Q188869`)](https://www.wikidata.org/wiki/Q188869)
- [wall (`Q42948`)](https://www.wikidata.org/wiki/Q42948)

**Identifiers**

- 1026.0287
- OLTI:183
- 1021.III.0287
- H.516 [skiopt]

### 1026.0288

![Boys in Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/1543421/image.jpg)

![Boys in Tebbes, Persia. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291910/1026.0288_na.jpg)

*Boys in Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543548)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild
- man
- pojke

**Motifs (`P138`)**

- brick / tegel
- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- column
- child
- human
- architectural element
- stairs
- architectural structure

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [column (`Q4817`)](https://www.wikidata.org/wiki/Q4817)
- [child (`Q7569`)](https://www.wikidata.org/wiki/Q7569)
- [stairs (`Q12511`)](https://www.wikidata.org/wiki/Q12511)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)

**Identifiers**

- 1026.0288
- OLTI:159
- 1021.III.0288
- H.517 [skiopt]

### 1026.0290

![Alley between palm gardens, Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/1543425/image.jpg)

![Alley between palm gardens, Tebbes, Persia. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291919/1026.0290_na.jpg)

*Alley between palm gardens, Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543549)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- gång
- hål
- man
- träd
- stående bild

**Motifs (`P138`)**

- camel / kamel
- group portrait / gruppbild

**Further source motif terms**

- Camelus
- ungulate
- tree
- woody plant
- architectural structure
- wall

**Wikidata subjects (`P138`)**

- [Camelus (`Q7375`)](https://www.wikidata.org/wiki/Q7375)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [tree (`Q10884`)](https://www.wikidata.org/wiki/Q10884)
- [wall (`Q42948`)](https://www.wikidata.org/wiki/Q42948)

**Identifiers**

- 1026.0290
- 1021.III.0290
- H.519 [skiopt]
- OLTI:175

### 1026.0291

![Portal in the wall, Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/1543429/image.jpg)

![Portal in the wall, Tebbes, Persia. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291928/1026.0291_na.jpg)

*Portal in the wall, Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543550)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- man
- liggande bild
- barn
- kvinna

**Motifs (`P138`)**

- arch / valv
- brick / tegel
- group portrait / gruppbild

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

**Identifiers**

- 1026.0291
- 1021.III.0291
- H.520 [skiopt]
- OLTI:177

### 1026.0292

![Nomad tents at the square in Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/1543433/image.jpg)

![Nomad tents at the square in Tebbes, Persia. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291937/1026.0292_na.jpg)

*Nomad tents at the square in Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543551)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- lerkrus
- palmträd
- barn
- turban
- liggande bild
- huvudbonad
- man
- mur

**Motifs (`P138`)**

- building / byggnad
- headwear / huvudbonad

**Further source motif terms**

- Torg
- tower
- steeple
- tent
- shelter
- Lerhus
- veil
- headcloth
- woman

**Wikidata subjects (`P138`)**

- [square (`Q174782`)](https://www.wikidata.org/wiki/Q174782)
- [tower (`Q12518`)](https://www.wikidata.org/wiki/Q12518)
- [steeple (`Q5191724`)](https://www.wikidata.org/wiki/Q5191724)
- [tent (`Q170544`)](https://www.wikidata.org/wiki/Q170544)
- [mud building (`Q10559584`)](https://www.wikidata.org/wiki/Q10559584)
- [veil (`Q6497446`)](https://www.wikidata.org/wiki/Q6497446)
- [woman (`Q467`)](https://www.wikidata.org/wiki/Q467)

**Identifiers**

- 1026.0292
- 1021.III.0292
- OLTI:185

### 1026.0293

![Nomad tents at the square in Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/4291946/1026.0293_na.jpg)

*Nomad tents at the square in Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288001)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- kvinna
- man
- barn
- slöja
- liggande bild

**Motifs (`P138`)**

- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- tower
- steeple
- tent
- shelter
- city
- town
- architectural structure
- wall
- house

**Wikidata subjects (`P138`)**

- [tower (`Q12518`)](https://www.wikidata.org/wiki/Q12518)
- [steeple (`Q5191724`)](https://www.wikidata.org/wiki/Q5191724)
- [tent (`Q170544`)](https://www.wikidata.org/wiki/Q170544)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [city (`Q515`)](https://www.wikidata.org/wiki/Q515)
- [wall (`Q42948`)](https://www.wikidata.org/wiki/Q42948)
- [house (`Q3947`)](https://www.wikidata.org/wiki/Q3947)

**Identifiers**

- 1026.0293
- III.a.293

### 1026.0294

![The square in Tebbes, Persia](https://collections.smvk.se/carlotta-em/web/image/zoom/1543437/image.jpg)

![The square in Tebbes, Persia (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291950/1026.0294_na.jpg)

*The square in Tebbes, Persia*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543552)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- barn
- liggande bild
- åsna
- man
- djur

**Motifs (`P138`)**

- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- architectural structure
- wall
- Torg

**Wikidata subjects (`P138`)**

- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [wall (`Q42948`)](https://www.wikidata.org/wiki/Q42948)
- [square (`Q174782`)](https://www.wikidata.org/wiki/Q174782)

**Identifiers**

- 1026.0294
- 1021.III.0294

### 1026.0297

![The tent at the tekkieh place in Tebbes, Persia](https://collections.smvk.se/carlotta-em/web/image/zoom/1543441/image.jpg)

![The tent at the tekkieh place in Tebbes, Persia (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291954/1026.0297_na.jpg)

*The tent at the tekkieh place in Tebbes, Persia*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543553)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- barn
- man
- liggande bild

**Motifs (`P138`)**

- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- crowd
- group of humans
- Torg
- tent
- shelter
- architectural structure

**Wikidata subjects (`P138`)**

- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [square (`Q174782`)](https://www.wikidata.org/wiki/Q174782)
- [tent (`Q170544`)](https://www.wikidata.org/wiki/Q170544)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)

**Identifiers**

- 1026.0297
- OLTI:161
- 1021.III.0297

### 1026.0298

![The tekkieh yard in Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/4291958/1026.0298_na.jpg)

*The tekkieh yard in Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288002)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild
- kvinnor
- Män
- barn
- palmträd

**Motifs (`P138`)**

- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- tent
- shelter
- architectural structure
- Torg
- crowd
- group of humans

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [tent (`Q170544`)](https://www.wikidata.org/wiki/Q170544)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [square (`Q174782`)](https://www.wikidata.org/wiki/Q174782)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)

**Identifiers**

- 1026.0298
- III.a.298

### 1026.0299

![Shoemaker at the square in Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/1559238/image.jpg)

![Shoemaker at the square in Tebbes, Persia. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291962/1026.0299_na.jpg)

*Shoemaker at the square in Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1526586)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Motifs (`P138`)**

- headwear / huvudbonad

**Further source motif terms**

- Torg
- headgear
- clothing

**Wikidata subjects (`P138`)**

- [square (`Q174782`)](https://www.wikidata.org/wiki/Q174782)
- [headgear (`Q14952`)](https://www.wikidata.org/wiki/Q14952)

**Identifiers**

- 1026.0299
- OLTI:163
- 1021.III.0299

### 1026.0300

![The west portal in Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/4291966/1026.0300_na.jpg)

*The west portal in Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288003)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- barn
- man
- pinne
- liggande bild
- kvinna

**Motifs (`P138`)**

- arch / valv
- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- tower
- steeple
- architectural structure
- wall
- crowd
- group of humans

**Wikidata subjects (`P138`)**

- [tower (`Q12518`)](https://www.wikidata.org/wiki/Q12518)
- [steeple (`Q5191724`)](https://www.wikidata.org/wiki/Q5191724)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [wall (`Q42948`)](https://www.wikidata.org/wiki/Q42948)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)

**Identifiers**

- 1026.0300
- III.a.300
- OLTI:157

### 1026.0301

![Sunset in Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/4291975/1026.0301_na.jpg)

*Sunset in Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288004)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- kvinna
- man
- liggande bild
- flagga
- barn

**Motifs (`P138`)**

- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- tree
- woody plant
- tower
- steeple
- architectural structure
- wall

**Wikidata subjects (`P138`)**

- [tree (`Q10884`)](https://www.wikidata.org/wiki/Q10884)
- [tower (`Q12518`)](https://www.wikidata.org/wiki/Q12518)
- [steeple (`Q5191724`)](https://www.wikidata.org/wiki/Q5191724)
- [wall (`Q42948`)](https://www.wikidata.org/wiki/Q42948)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

**Identifiers**

- 1026.0301
- OLTI:167
- H.521 [skiopt]
- III.a.301

### 1026.0303

![Imamsadeh Sultan Hussein Risa, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/4291983/1026.0303_na.jpg)

*Imamsadeh Sultan Hussein Risa, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288005)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Motifs (`P138`)**

- arch / valv
- brick / tegel
- building / byggnad

**Further source motif terms**

- granular material
- sand
- architectural structure
- ruins

**Wikidata subjects (`P138`)**

- [sand (`Q34679`)](https://www.wikidata.org/wiki/Q34679)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [ruins (`Q109607`)](https://www.wikidata.org/wiki/Q109607)

**Identifiers**

- 1026.0303
- III.a.303
- OLTI:166

### 1026.0304

![The bazaar in Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/1559242/image.jpg)

![The bazaar in Tebbes, Persia. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291987/1026.0304_na.jpg)

*The bazaar in Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1526587)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Further source motif terms**

- economy
- market
- bazaar

**Wikidata subjects (`P138`)**

- [market (`Q37654`)](https://www.wikidata.org/wiki/Q37654)
- [bazaar (`Q219760`)](https://www.wikidata.org/wiki/Q219760)

**Identifiers**

- 1026.0304
- H.523 [skiopt]
- OLTI:158
- 1021.III.0304

### 1026.0306

![Street in Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/1543445/image.jpg)

![Street in Tebbes, Persia. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4291995/1026.0306_na.jpg)

*Street in Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543554)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Motifs (`P138`)**

- group portrait / gruppbild
- headwear / huvudbonad
- turban

**Further source motif terms**

- transport infrastructure
- street
- Lerhus
- tree
- woody plant
- headgear
- clothing

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [street (`Q79007`)](https://www.wikidata.org/wiki/Q79007)
- [mud building (`Q10559584`)](https://www.wikidata.org/wiki/Q10559584)
- [tree (`Q10884`)](https://www.wikidata.org/wiki/Q10884)
- [headgear (`Q14952`)](https://www.wikidata.org/wiki/Q14952)

**Identifiers**

- 1026.0306
- 1021.III.0306
- OLTI:168
- H.524 [skiopt]

### 1026.0312

![The daughter of the seid and a maid, Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/4291999/1026.0312_na.jpg)

*The daughter of the seid and a maid, Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288006)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Motifs (`P138`)**

- building / byggnad
- headwear / huvudbonad

**Further source motif terms**

- child
- human
- architectural structure
- woman
- veil
- headcloth

**Wikidata subjects (`P138`)**

- [child (`Q7569`)](https://www.wikidata.org/wiki/Q7569)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [woman (`Q467`)](https://www.wikidata.org/wiki/Q467)
- [veil (`Q6497446`)](https://www.wikidata.org/wiki/Q6497446)

**Identifiers**

- 1026.0312
- III.a.312
- OLTI:171

### 1026.0313

![The Hussein ritual in Tebbes, Persia. The first round without knives.](https://collections.smvk.se/carlotta-em/web/image/zoom/4292003/1026.0313_na.jpg)

*The Hussein ritual in Tebbes, Persia. The first round without knives.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288007)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- män
- liggande bild
- kvinnor

**Motifs (`P138`)**

- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- tent
- shelter
- architectural structure
- crowd
- group of humans

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [tent (`Q170544`)](https://www.wikidata.org/wiki/Q170544)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)

**Identifiers**

- 1026.0313
- III.a.313
- H.528 [skiopt]
- OLTI:172

### 1026.0314

![The Hussein ritual in Tebbes, Persia. The first round without knives.](https://collections.smvk.se/carlotta-em/web/image/zoom/4292007/1026.0314_na.jpg)

*The Hussein ritual in Tebbes, Persia. The first round without knives.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288008)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- kvinnor
- Torg
- män
- liggande bild
- barn

**Motifs (`P138`)**

- arch / valv
- group portrait / gruppbild

**Further source motif terms**

- crowd
- group of humans
- tent
- shelter

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)
- [tent (`Q170544`)](https://www.wikidata.org/wiki/Q170544)

**Identifiers**

- 1026.0314
- III.a.314

### 1026.0315

![The Hussein ritual in Tebbes, Persia. The first round without knives.](https://collections.smvk.se/carlotta-em/web/image/zoom/4292011/1026.0315_na.jpg)

*The Hussein ritual in Tebbes, Persia. The first round without knives.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288009)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild
- vagn

**Motifs (`P138`)**

- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- tent
- shelter
- crowd
- group of humans
- architectural structure

**Wikidata subjects (`P138`)**

- [tent (`Q170544`)](https://www.wikidata.org/wiki/Q170544)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

**Identifiers**

- 1026.0315
- III.a.315

### 1026.0316

![The Hussein ritual in Tebbes, Persia. The first round without knives.](https://collections.smvk.se/carlotta-em/web/image/zoom/4292017/1026.0316_na.jpg)

*The Hussein ritual in Tebbes, Persia. The first round without knives.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288010)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- barn
- Ryttare
- män
- palmträd
- liggande bild
- kvinnor
- häst

**Motifs (`P138`)**

- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- crowd
- group of humans
- Torg
- architectural structure
- tent
- shelter

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)
- [square (`Q174782`)](https://www.wikidata.org/wiki/Q174782)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [tent (`Q170544`)](https://www.wikidata.org/wiki/Q170544)

**Identifiers**

- 1026.0316
- III.a.316

### 1026.0317

![The Hussein ritual in Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/4292021/1026.0317_na.jpg)

*The Hussein ritual in Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288011)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- barn
- kvinna
- valv
- slöja
- man
- turban
- liggande bild
- palmträd

**Motifs (`P138`)**

- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- crowd
- group of humans
- architectural structure
- tent
- shelter
- Torg

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [tent (`Q170544`)](https://www.wikidata.org/wiki/Q170544)
- [square (`Q174782`)](https://www.wikidata.org/wiki/Q174782)

**Identifiers**

- 1026.0317
- III.a.317

### 1026.0318

![The Hussein ritual in Tebbes, Persia. The first round without knives.](https://collections.smvk.se/carlotta-em/web/image/zoom/4292025/1026.0318_na.jpg)

*The Hussein ritual in Tebbes, Persia. The first round without knives.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288012)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- kvinna
- liggande bild
- huvudbonad
- man

**Motifs (`P138`)**

- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- tent
- shelter
- crowd
- group of humans
- architectural structure

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [tent (`Q170544`)](https://www.wikidata.org/wiki/Q170544)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)

**Identifiers**

- 1026.0318
- III.a.318

### 1026.0319

![The Hussein ritual in Tebbes, Persia. The first round without knives.](https://collections.smvk.se/carlotta-em/web/image/zoom/4292029/1026.0319_na.jpg)

*The Hussein ritual in Tebbes, Persia. The first round without knives.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288013)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- män
- liggande bild

**Motifs (`P138`)**

- group portrait / gruppbild

**Further source motif terms**

- tent
- shelter
- crowd
- group of humans

**Wikidata subjects (`P138`)**

- [tent (`Q170544`)](https://www.wikidata.org/wiki/Q170544)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

**Identifiers**

- 1026.0319
- III.a.319

### 1026.0320

![The Hussein ritual in Tebbes, Persia. Mortification to honor Hussein.](https://collections.smvk.se/carlotta-em/web/image/zoom/1526656/image.jpg)

![The Hussein ritual in Tebbes, Persia. Mortification to honor Hussein. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4292033/1026.0320_na.jpg)

*The Hussein ritual in Tebbes, Persia. Mortification to honor Hussein.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1526590)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- stående bild

**Motifs (`P138`)**

- group portrait / gruppbild

**Further source motif terms**

- blood

**Wikidata subjects (`P138`)**

- [blood (`Q7873`)](https://www.wikidata.org/wiki/Q7873)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

**Identifiers**

- 1026.0320
- 1021.III.0320
- H.529 [skiopt]
- OLTI:173

### 1026.0324

![The Hussein ritual in Tebbes, Persia. 'Naki' in the Hussein death procession.](https://collections.smvk.se/carlotta-em/web/image/zoom/4292041/1026.0324_na.jpg)

*The Hussein ritual in Tebbes, Persia. "Naki" in the Hussein death procession.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288014)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Motifs (`P138`)**

- arch / valv
- building / byggnad
- group portrait / gruppbild
- headwear / huvudbonad

**Further source motif terms**

- tree
- woody plant
- woman
- man
- Torg
- architectural structure
- crowd
- group of humans
- veil
- headcloth
- mirror
- wall
- child
- human
- headgear
- clothing
- pallbearer

**Wikidata subjects (`P138`)**

- [tree (`Q10884`)](https://www.wikidata.org/wiki/Q10884)
- [woman (`Q467`)](https://www.wikidata.org/wiki/Q467)
- [man (`Q8441`)](https://www.wikidata.org/wiki/Q8441)
- [square (`Q174782`)](https://www.wikidata.org/wiki/Q174782)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)
- [veil (`Q6497446`)](https://www.wikidata.org/wiki/Q6497446)
- [mirror (`Q35197`)](https://www.wikidata.org/wiki/Q35197)
- [wall (`Q42948`)](https://www.wikidata.org/wiki/Q42948)
- [child (`Q7569`)](https://www.wikidata.org/wiki/Q7569)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [headgear (`Q14952`)](https://www.wikidata.org/wiki/Q14952)
- [pallbearer (`Q7127679`)](https://www.wikidata.org/wiki/Q7127679)

**Identifiers**

- 1026.0324
- OLTI:174
- III.a.324

### 1026.0325

![A ruined portal in Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/1559258/image.jpg)

![A ruined portal in Tebbes, Persia. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4292045/1026.0325_na.jpg)

*A ruined portal in Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1526592)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Motifs (`P138`)**

- building / byggnad

**Further source motif terms**

- ruins
- architectural structure
- crowd
- group of humans

**Wikidata subjects (`P138`)**

- [ruins (`Q109607`)](https://www.wikidata.org/wiki/Q109607)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)

**Identifiers**

- 1026.0325
- 1021.III.0325
- OLTI:181
- H.532 [skiopt]

### 1026.0326

![Two old towers in Tebbes, Persia.](https://collections.smvk.se/carlotta-em/web/image/zoom/1526669/image.jpg)

![Two old towers in Tebbes, Persia. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4292049/1026.0326_na.jpg)

*Two old towers in Tebbes, Persia.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1526593)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- stående bild

**Motifs (`P138`)**

- building / byggnad

**Further source motif terms**

- tower
- steeple

**Wikidata subjects (`P138`)**

- [courtyard (`Q10535708`)](https://www.wikidata.org/wiki/Q10535708)
- [tower (`Q12518`)](https://www.wikidata.org/wiki/Q12518)
- [steeple (`Q5191724`)](https://www.wikidata.org/wiki/Q5191724)

**Identifiers**

- 1026.0326
- OLTI:182
- 1021.III.0326

### 1026.0504

![Grupp med 18 pojkar och män längs en vägg.](https://collections.smvk.se/carlotta-em/web/image/zoom/4293125/1026.0504_na.jpg)

*Grupp med 18 pojkar och män längs en vägg.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288016)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- stående bild
- group

**Motifs (`P138`)**

- group portrait / gruppbild

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

**Identifiers**

- 1026.0504
- III.a.504

### 1026.0505

![Grupp med ett 40-tal pojkar och män framför byggnader.](https://collections.smvk.se/carlotta-em/web/image/zoom/4293129/1026.0505_na.jpg)

*Grupp med ett 40-tal pojkar och män framför byggnader.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288017)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- stående bild
- group

**Motifs (`P138`)**

- group portrait / gruppbild

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

**Identifiers**

- 1026.0505
- III.a.505

### 1026.0506

![Folksamling på ett torg med byggnad i bakgrunden.](https://collections.smvk.se/carlotta-em/web/image/zoom/4293133/1026.0506_na.jpg)

*Folksamling på ett torg med byggnad i bakgrunden.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288018)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- exteriör
- barn
- Folksamling
- män
- exterior view
- liggande bild

**Motifs (`P138`)**

- arch / valv
- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- architectural structure
- Torg

**Wikidata subjects (`P138`)**

- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [square (`Q174782`)](https://www.wikidata.org/wiki/Q174782)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

**Identifiers**

- 1026.0506
- III.a.506

### 1026.0507

![Tebbes, grupp med 15 Kvinnor och barn framför ett kupolformad lerhus.](https://collections.smvk.se/carlotta-em/web/image/zoom/4293137/1026.0507_na.jpg)

![Tebbes, grupp med 15 Kvinnor och barn framför ett kupolformad lerhus. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/1559603/image.jpg)

*Tebbes, grupp med 15 Kvinnor och barn framför ett kupolformad lerhus.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1559656)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- group
- liggande bild

**Motifs (`P138`)**

- group portrait / gruppbild

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

**Identifiers**

- 1026.0507
- 1021.III.0507

### 1026.0508

![Tebbes   Tebbes , Grupp med 14 Kvinnor och barn framför ett kupolformad lerhus.](https://collections.smvk.se/carlotta-em/web/image/zoom/4293141/1026.0508_na.jpg)

*Tebbes   Tebbes , Grupp med 14 Kvinnor och barn framför ett kupolformad lerhus.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288019)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- group
- liggande bild

**Motifs (`P138`)**

- group portrait / gruppbild

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

**Identifiers**

- 1026.0508
- III.a.508

### 1026.0509

![Grupp med 21 män och pojkar framför hög portal i ruiner.](https://collections.smvk.se/carlotta-em/web/image/zoom/1543505/image.jpg)

![Grupp med 21 män och pojkar framför hög portal i ruiner. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/4293145/1026.0509_na.jpg)

*Grupp med 21 män och pojkar framför hög portal i ruiner.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543569)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- group
- liggande bild

**Motifs (`P138`)**

- group portrait / gruppbild

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

**Identifiers**

- 1026.0509
- 1021.III.0509

### 1026.0510

![Borg i ruiner.](https://collections.smvk.se/carlotta-em/web/image/zoom/4293149/1026.0510_na.jpg)

![Borg i ruiner. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/1543509/image.jpg)

*Borg i ruiner.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543570)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- exterior view
- liggande bild
- exteriör

**Motifs (`P138`)**

- building / byggnad

**Further source motif terms**

- architectural structure
- ruins
- tower
- steeple
- shrub
- phanerophyte
- wall

**Wikidata subjects (`P138`)**

- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [ruins (`Q109607`)](https://www.wikidata.org/wiki/Q109607)
- [tower (`Q12518`)](https://www.wikidata.org/wiki/Q12518)
- [steeple (`Q5191724`)](https://www.wikidata.org/wiki/Q5191724)
- [shrub (`Q42295`)](https://www.wikidata.org/wiki/Q42295)
- [wall (`Q42948`)](https://www.wikidata.org/wiki/Q42948)

**Identifiers**

- 1026.0510
- 1021.III.0510

### 1026.0511

![Fortet.](https://collections.smvk.se/carlotta-em/web/image/zoom/4293153/1026.0511_na.jpg)

![Fortet. (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/1543513/image.jpg)

*Fortet.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1543571)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild
- exterior view
- exteriör

**Motifs (`P138`)**

- arch / valv
- building / byggnad

**Further source motif terms**

- architectural structure
- wall
- tower
- steeple
- ruins

**Wikidata subjects (`P138`)**

- [wall (`Q42948`)](https://www.wikidata.org/wiki/Q42948)
- [tower (`Q12518`)](https://www.wikidata.org/wiki/Q12518)
- [steeple (`Q5191724`)](https://www.wikidata.org/wiki/Q5191724)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [ruins (`Q109607`)](https://www.wikidata.org/wiki/Q109607)

**Identifiers**

- 1026.0511
- OLTI:164
- 1021.III.0511

### 1026.0512

![Enkla stenhus med cylinderformade lertak.](https://collections.smvk.se/carlotta-em/web/image/zoom/4293157/1026.0512_na.jpg)

*Enkla stenhus med cylinderformade lertak.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288020)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- man
- exterior view
- exteriör
- liggande bild
- gruppbild
- åsna

**Motifs (`P138`)**

- building / byggnad
- mountain / berg

**Further source motif terms**

- house
- elevation
- architectural structure
- wall

**Wikidata subjects (`P138`)**

- [house (`Q3947`)](https://www.wikidata.org/wiki/Q3947)
- [mountain (`Q8502`)](https://www.wikidata.org/wiki/Q8502)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [wall (`Q42948`)](https://www.wikidata.org/wiki/Q42948)
- [desert (`Q8514`)](https://www.wikidata.org/wiki/Q8514)

**Identifiers**

- 1026.0512
- III.a.512

### 1026.0513

![Människor i rörelse framför och bakom en mur.](https://collections.smvk.se/carlotta-em/web/image/zoom/4293161/1026.0513_na.jpg)

*Människor i rörelse framför och bakom en mur.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288021)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- group
- liggande bild

**Motifs (`P138`)**

- group portrait / gruppbild

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

**Identifiers**

- 1026.0513
- III.a.513

### 1026.0514

![Tre män i en trång gränd, med palmer över dem.](https://collections.smvk.se/carlotta-em/web/image/zoom/4293165/1026.0514_na.jpg)

*Tre män i en trång gränd, med palmer över dem.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288022)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- stående bild
- group

**Motifs (`P138`)**

- group portrait / gruppbild

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

**Identifiers**

- 1026.0514
- III.a.514

### 1026.0515

![Palmgårdar   , palm gardens , Palmgård med fyra kvinnor och en pojke, taget från en höjd med utsikt över staden, med berg i bakgrunden.](https://collections.smvk.se/carlotta-em/web/image/zoom/4293169/1026.0515_na.jpg)

*Palmgårdar   , palm gardens , Palmgård med fyra kvinnor och en pojke, taget från en höjd med utsikt över staden, med berg i bakgrunden.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288023)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild
- group

**Motifs (`P138`)**

- group portrait / gruppbild

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

**Identifiers**

- 1026.0515
- III.a.515

### 1026.0516

![Palmer och åkrar med snöhöljda Kuh-i-schuturi i bakgrunden.](https://collections.smvk.se/carlotta-em/web/image/zoom/4293173/1026.0516_na.jpg)

*Palmer och åkrar med snöhöljda Kuh-i-schuturi i bakgrunden.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288024)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- general view
- översikt
- liggande bild

**Motifs (`P138`)**

- mountain / berg

**Further source motif terms**

- elevation
- field
- arable land
- soil
- granular material

**Wikidata subjects (`P138`)**

- [mountain (`Q8502`)](https://www.wikidata.org/wiki/Q8502)
- [field (`Q188869`)](https://www.wikidata.org/wiki/Q188869)
- [soil (`Q36133`)](https://www.wikidata.org/wiki/Q36133)

**Identifiers**

- 1026.0516
- ERDO:24
- III.a.516

### 1026.0605

![Tabes.](https://collections.smvk.se/carlotta-em/web/image/zoom/4293197/1026.0605_na.jpg)

*Tabes.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288025)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Motifs (`P138`)**

- arch / valv
- building / byggnad
- group portrait / gruppbild
- headwear / huvudbonad
- turban

**Further source motif terms**

- architectural structure
- tree
- woody plant
- crowd
- group of humans
- headgear
- clothing
- child
- human
- Lerhus
- thatched roof
- woman
- man
- veil
- headcloth
- Torg

**Wikidata subjects (`P138`)**

- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [tree (`Q10884`)](https://www.wikidata.org/wiki/Q10884)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)
- [headgear (`Q14952`)](https://www.wikidata.org/wiki/Q14952)
- [child (`Q7569`)](https://www.wikidata.org/wiki/Q7569)
- [mud building (`Q10559584`)](https://www.wikidata.org/wiki/Q10559584)
- [thatched roof (`Q874531`)](https://www.wikidata.org/wiki/Q874531)
- [woman (`Q467`)](https://www.wikidata.org/wiki/Q467)
- [man (`Q8441`)](https://www.wikidata.org/wiki/Q8441)
- [veil (`Q6497446`)](https://www.wikidata.org/wiki/Q6497446)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [square (`Q174782`)](https://www.wikidata.org/wiki/Q174782)

**Identifiers**

- 1026.0605
- III.a.605
- ERDO:19

### 1026.0606

![Palmträdgård i Tebbes.](https://collections.smvk.se/carlotta-em/web/image/zoom/4293201/1026.0606_na.jpg)

*Palmträdgård i Tebbes.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288026)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Motifs (`P138`)**

- mountain / berg

**Further source motif terms**

- garden
- soil
- granular material
- architectural structure
- wall
- herbaceous plant
- grass
- grass family
- Poaceae
- elevation

**Wikidata subjects (`P138`)**

- [garden (`Q1107656`)](https://www.wikidata.org/wiki/Q1107656)
- [soil (`Q36133`)](https://www.wikidata.org/wiki/Q36133)
- [wall (`Q42948`)](https://www.wikidata.org/wiki/Q42948)
- [Poaceae (`Q43238`)](https://www.wikidata.org/wiki/Q43238)
- [mountain (`Q8502`)](https://www.wikidata.org/wiki/Q8502)

**Identifiers**

- 1026.0606
- III.a.606
- ERDO:20

### 1026.0607

![Bazaar in Tebbes.](https://collections.smvk.se/carlotta-em/web/image/zoom/4293205/1026.0607_na.jpg)

*Bazaar in Tebbes.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288027)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild
- barn
- huvudbonad
- slöja
- Bisht
- turban
- skärp
- Thawb

**Motifs (`P138`)**

- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- architectural structure
- Lerhus
- woman
- man

**Wikidata subjects (`P138`)**

- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)
- [mud building (`Q10559584`)](https://www.wikidata.org/wiki/Q10559584)
- [woman (`Q467`)](https://www.wikidata.org/wiki/Q467)
- [man (`Q8441`)](https://www.wikidata.org/wiki/Q8441)

**Identifiers**

- 1026.0607
- ERDO:21
- III.a.607

### 1026.0608

![Residents of Tebbes](https://collections.smvk.se/carlotta-em/web/image/zoom/4293209/1026.0608_na.jpg)

*Residents of Tebbes*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4288028)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Motifs (`P138`)**

- building / byggnad
- group portrait / gruppbild

**Further source motif terms**

- city
- town
- crowd
- group of humans
- house
- man

**Wikidata subjects (`P138`)**

- [city (`Q515`)](https://www.wikidata.org/wiki/Q515)
- [crowd (`Q13430821`)](https://www.wikidata.org/wiki/Q13430821)
- [house (`Q3947`)](https://www.wikidata.org/wiki/Q3947)
- [man (`Q8441`)](https://www.wikidata.org/wiki/Q8441)
- [group portrait (`Q1551015`)](https://www.wikidata.org/wiki/Q1551015)

**Identifiers**

- 1026.0608
- III.a.608
- ERDO:23

### 1026.0632

![Palmer i oasen Tjur, Tebbes.](https://collections.smvk.se/carlotta-em/web/image/zoom/4293214/1026.0632_na.jpg)

*Palmer i oasen Tjur, Tebbes.*  
1906 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/4293211)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Further source motif terms**

- granular material
- sand

**Wikidata subjects (`P138`)**

- [sand (`Q34679`)](https://www.wikidata.org/wiki/Q34679)
- [desert (`Q8514`)](https://www.wikidata.org/wiki/Q8514)
- [oasis (`Q43742`)](https://www.wikidata.org/wiki/Q43742)

### 1026.2394

![En grupp på haremsgården.](https://collections.smvk.se/carlotta-em/web/image/zoom/1559730/image.jpg)

*En grupp på haremsgården.*  
1906-02-27 – 1906-03-07 · Tabas, South Khorasan, Iran · photograph  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/1559755)

**AAT type (`P2`)**

- [photographs](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) (`aat:300046300`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- Asien
- liggande bild

**Motifs (`P138`)**

- building / byggnad

**Further source motif terms**

- mosque
- woman
- architectural structure

**Wikidata subjects (`P138`)**

- [mosque (`Q32815`)](https://www.wikidata.org/wiki/Q32815)
- [woman (`Q467`)](https://www.wikidata.org/wiki/Q467)
- [building (`Q41176`)](https://www.wikidata.org/wiki/Q41176)

**Identifiers**

- 1026.2394
- 1021.III.aa.0151
- OLTI:176

### 12-008

![Tre teckningar. 1 En palmg?rd i Tebbes. I nordost och ?ster en kontur av Kuh-i-schuturi.](https://collections.smvk.se/carlotta-em/web/image/zoom/25902948/12-008.jpg)

*Tre teckningar. 1 En palmg?rd i Tebbes. I nordost och ?ster en kontur av Kuh-i-schuturi.*  
drawing  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/25902945)

**AAT type (`P2`)**

- [drawings (visual works)](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300033973) (`aat:300033973`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- konstverk

**Further source motif terms**

- territory
- landscape

**Wikidata subjects (`P138`)**

- [landscape (`Q107425`)](https://www.wikidata.org/wiki/Q107425)

**Identifiers**

- 12-008
- 12.008

### 1952.56.0035

![Pojke, Gulam Risa, 14 ?r, Tabas (Tebbes).](https://collections.smvk.se/carlotta-em/web/image/zoom/25969050/B%3B8-VI%3B35.jpg)

*Pojke, Gulam Risa, 14 ?r, Tabas (Tebbes).*  
1910 · drawing  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/25973505)

**AAT type (`P2`)**

- [drawings (visual works)](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300033973) (`aat:300033973`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- konstverk

**Further source motif terms**

- portrait
- image

**Wikidata subjects (`P138`)**

- [portrait (`Q134307`)](https://www.wikidata.org/wiki/Q134307)

**Identifiers**

- 1952.56.0035
- B.8.VI.35

### 1952.56.0052

![Portr?tt av pojke, Gulam Hussein, 16 ?r; Tebbes](https://collections.smvk.se/carlotta-em/web/image/zoom/25969220/B%3B8-VI%3B52.jpg)

*Portr?tt av pojke, Gulam Hussein, 16 ?r; Tebbes*  
1905–1908 · drawing  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/25973516)

**AAT type (`P2`)**

- [drawings (visual works)](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300033973) (`aat:300033973`)

**Place represented (`P138`)**

- Tabas, South Khorasan, Iran

**Keywords**

- konstverk

**Identifiers**

- 1952.56.0052
- B.8.VI.52

## Illustrated carriers outside the curated collections

These `E84` objects have access images in the graph but are not `P46` members of an `E78 Collection`.

**8** of **8** members in this grouping.

### 1026.0231

![Image carrier 1026.0231](https://collections.smvk.se/carlotta-em/web/image/zoom/1559226/image.jpg)

*Image carrier 1026.0231*  
photograph

### 1026.0267

![Image carrier 1026.0267](https://collections.smvk.se/carlotta-em/web/image/zoom/4291730/1026.0267_na.jpg)

![Image carrier 1026.0267 (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/1543369/image.jpg)

*Image carrier 1026.0267*  
photograph

### 1026.0269

![Image carrier 1026.0269](https://collections.smvk.se/carlotta-em/web/image/zoom/4291748/1026.0269_na.jpg)

![Image carrier 1026.0269 (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/1543373/image.jpg)

*Image carrier 1026.0269*  
photograph

### 1026.0271

![Image carrier 1026.0271](https://collections.smvk.se/carlotta-em/web/image/zoom/4291766/1026.0271_na.jpg)

![Image carrier 1026.0271 (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/1543381/image.jpg)

*Image carrier 1026.0271*  
photograph

### 1026.0273

![Image carrier 1026.0273](https://collections.smvk.se/carlotta-em/web/image/zoom/4291775/1026.0273_na.jpg)

*Image carrier 1026.0273*  
photograph

### 1026.0278

![Image carrier 1026.0278](https://collections.smvk.se/carlotta-em/web/image/zoom/4291820/1026.0278_na.jpg)

![Image carrier 1026.0278 (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/1559230/image.jpg)

*Image carrier 1026.0278*  
photograph

### 1026.2380

![Image carrier 1026.2380](https://collections.smvk.se/carlotta-em/web/image/zoom/1559722/image.jpg)

*Image carrier 1026.2380*  
photograph

### onr;0005

![Drawing onr;0005: caravanserai with two men and a camel](https://collections.smvk.se/carlotta-em/web/image/zoom/25765231/onr%3B0005.jpg)

![Drawing onr;0005: caravanserai with two men and a camel (2)](https://collections.smvk.se/carlotta-em/web/image/zoom/25768197/text-onr%3B0005_bak.jpg)

![Drawing onr;0005: caravanserai with two men and a camel (3)](https://collections.smvk.se/carlotta-em/web/image/zoom/25768193/text-onr%3B0005.jpg)

*Drawing onr;0005: caravanserai with two men and a camel*  
1905–1908 · drawing  
[catalogue record](https://collections.smvk.se/carlotta-em/web/object/25768363)

**Place represented (`P138`)**

- Rabat-gur, Iran (catalogue place-name)

**Motifs (`P138`)**

- building / byggnad
- camel / kamel
- caravanserai / karavanseraj
- men / män

**References**

<img src="https://collections.smvk.se/carlotta-em/web/image/zoom/4290949/1026.0239_na.jpg" alt="1026.0239" width="180" />

- [1026.0239](#1026.0239) (photograph) — Catalogue related to

## Register reading

The register view follows the linguistic objects, not the photograph
carriers. Canvas 39 is a digital facsimile of the page; it is not the
photographs named in the entries.

### text-SHv1.0039

![Register page text-SHv1.0039](https://iiif.archive.org/iiif/text-SHv1_images$39/full/900,/0/default.jpg)

*IIIF image derived from Canvas `https://iiif.archive.org/iiif/text-SHv1_images$39/canvas` in [the Manifest](https://iiif.archive.org/iiif/3/text-SHv1_images/manifest.json).*

| Entry | Transcribed text | Refers to (`P67`) |
|---|---|---|
| Register entry H.494: caravanserai at Rabat-gur | 494 Karavanseraj Rabat-gur | 1026.0239 |
| Register entry H.507: view over Tebbes | 507 Vy över " " 80 | 1026.0272 |

### text-SHv2.0149

| Entry | Transcribed text | Refers to (`P67`) |
|---|---|---|
| Register entry 272: Great Mosque and minaret at Tebbes | 272 . / D:o. Stora moskén och minare-ten. / D:o 80. | 1026.0272 |

## Places

Place nodes stay distinct: catalogue spellings, TGN alignments,
and source coordinates are not collapsed.

| Place | Coordinates | Authorities |
|---|---|---|
| Carlotta-reported drawing reference point for Tabas | 33.583333333333, 56.666666666667 |  |
| Carlotta-reported photographic reference point near Tabas | 33.600914, 56.942462 |  |
| Rabat-gur, Iran (catalogue place-name) |  |  |
| Razavi Khorasan |  | TGN [Razavi Khorasan](https://www.getty.edu/vow/TGNFullDisplay?find=&place=&nation=&english=Y&subjectid=7564929) (`tgn:7564929`) |
| Tabas, South Khorasan, Iran | 33.5958333333, 56.9244444444 | LOC [n90725425](http://id.loc.gov/authorities/names/n90725425); TGN [Tabas](https://www.getty.edu/vow/TGNFullDisplay?find=&place=&nation=&english=Y&subjectid=8904423) (`tgn:8904423`) |

## AAT and TGN references

These Getty vocabularies are used in the graph as `P2 has type` (AAT)
and `skos:exactMatch` (TGN). Labels come from Getty SPARQL when `--online`
is set, otherwise from the built-in fallback labels.

### AAT

| Identifier | Label | Used as |
|---|---|---|
| [aat:300033973](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300033973) | drawings (visual works) | `crm:P2_has_type` |
| [aat:300046300](https://www.getty.edu/vow/AATFullDisplay?find=&logic=AND&note=&subjectid=300046300) | photographs | `crm:P2_has_type` |

### TGN

| Identifier | Label | Used as |
|---|---|---|
| [tgn:7564929](https://www.getty.edu/vow/TGNFullDisplay?find=&place=&nation=&english=Y&subjectid=7564929) | Razavi Khorasan | `skos:exactMatch` |
| [tgn:8904423](https://www.getty.edu/vow/TGNFullDisplay?find=&place=&nation=&english=Y&subjectid=8904423) | Tabas | `skos:exactMatch` |

### Wikidata subjects

These Q-ids appear as `crm:P138_represents` on `E36 Visual Item` nodes.
Labels are English preferred labels from Wikidata `wbgetentities` when
`--online` is set.

| Identifier | Label | Used as |
|---|---|---|
| [Q107425](https://www.wikidata.org/wiki/Q107425) | landscape | `crm:P138_represents` |
| [Q134307](https://www.wikidata.org/wiki/Q134307) | portrait | `crm:P138_represents` |
| [Q1551015](https://www.wikidata.org/wiki/Q1551015) | group portrait | `crm:P138_represents` |
| [Q170544](https://www.wikidata.org/wiki/Q170544) | tent | `crm:P138_represents` |
| [Q174782](https://www.wikidata.org/wiki/Q174782) | square | `crm:P138_represents` |
| [Q41176](https://www.wikidata.org/wiki/Q41176) | building | `crm:P138_represents` |
| [Q726](https://www.wikidata.org/wiki/Q726) | horse | `crm:P138_represents` |
| [Q1132541](https://www.wikidata.org/wiki/Q1132541) | gasket | `crm:P138_represents` |
| [Q13430821](https://www.wikidata.org/wiki/Q13430821) | crowd | `crm:P138_represents` |
| [Q19707](https://www.wikidata.org/wiki/Q19707) | donkey | `crm:P138_represents` |
| [Q217584](https://www.wikidata.org/wiki/Q217584) | hinny | `crm:P138_represents` |
| [Q7569](https://www.wikidata.org/wiki/Q7569) | child | `crm:P138_represents` |
| [Q21263223](https://www.wikidata.org/wiki/Q21263223) | doorway | `crm:P138_represents` |
| [Q467](https://www.wikidata.org/wiki/Q467) | woman | `crm:P138_represents` |
| [Q6497446](https://www.wikidata.org/wiki/Q6497446) | veil | `crm:P138_represents` |
| [Q8441](https://www.wikidata.org/wiki/Q8441) | man | `crm:P138_represents` |
| [Q10559584](https://www.wikidata.org/wiki/Q10559584) | mud building | `crm:P138_represents` |
| [Q10884](https://www.wikidata.org/wiki/Q10884) | tree | `crm:P138_represents` |
| [Q12518](https://www.wikidata.org/wiki/Q12518) | tower | `crm:P138_represents` |
| [Q32815](https://www.wikidata.org/wiki/Q32815) | mosque | `crm:P138_represents` |
| [Q515](https://www.wikidata.org/wiki/Q515) | city | `crm:P138_represents` |
| [Q5191724](https://www.wikidata.org/wiki/Q5191724) | steeple | `crm:P138_represents` |
| [Q8514](https://www.wikidata.org/wiki/Q8514) | desert | `crm:P138_represents` |
| [Q79007](https://www.wikidata.org/wiki/Q79007) | street | `crm:P138_represents` |
| [Q1107656](https://www.wikidata.org/wiki/Q1107656) | garden | `crm:P138_represents` |
| [Q36133](https://www.wikidata.org/wiki/Q36133) | soil | `crm:P138_represents` |
| [Q7375](https://www.wikidata.org/wiki/Q7375) | Camelus | `crm:P138_represents` |
| [Q105397](https://www.wikidata.org/wiki/Q105397) | hookah | `crm:P138_represents` |
| [Q37654](https://www.wikidata.org/wiki/Q37654) | market | `crm:P138_represents` |
| [Q173387](https://www.wikidata.org/wiki/Q173387) | grave | `crm:P138_represents` |
| [Q34679](https://www.wikidata.org/wiki/Q34679) | sand | `crm:P138_represents` |
| [Q42948](https://www.wikidata.org/wiki/Q42948) | wall | `crm:P138_represents` |
| [Q14952](https://www.wikidata.org/wiki/Q14952) | headgear | `crm:P138_represents` |
| [Q34442](https://www.wikidata.org/wiki/Q34442) | road | `crm:P138_represents` |
| [Q15026](https://www.wikidata.org/wiki/Q15026) | chair | `crm:P138_represents` |
| [Q3031](https://www.wikidata.org/wiki/Q3031) | girl | `crm:P138_represents` |
| [Q283](https://www.wikidata.org/wiki/Q283) | water | `crm:P138_represents` |
| [Q483453](https://www.wikidata.org/wiki/Q483453) | fountain | `crm:P138_represents` |
| [Q188869](https://www.wikidata.org/wiki/Q188869) | field | `crm:P138_represents` |
| [Q12511](https://www.wikidata.org/wiki/Q12511) | stairs | `crm:P138_represents` |
| [Q4817](https://www.wikidata.org/wiki/Q4817) | column | `crm:P138_represents` |
| [Q3947](https://www.wikidata.org/wiki/Q3947) | house | `crm:P138_represents` |
| [Q109607](https://www.wikidata.org/wiki/Q109607) | ruins | `crm:P138_represents` |
| [Q219760](https://www.wikidata.org/wiki/Q219760) | bazaar | `crm:P138_represents` |
| [Q7873](https://www.wikidata.org/wiki/Q7873) | blood | `crm:P138_represents` |
| [Q35197](https://www.wikidata.org/wiki/Q35197) | mirror | `crm:P138_represents` |
| [Q7127679](https://www.wikidata.org/wiki/Q7127679) | pallbearer | `crm:P138_represents` |
| [Q10535708](https://www.wikidata.org/wiki/Q10535708) | courtyard | `crm:P138_represents` |
| [Q42295](https://www.wikidata.org/wiki/Q42295) | shrub | `crm:P138_represents` |
| [Q8502](https://www.wikidata.org/wiki/Q8502) | mountain | `crm:P138_represents` |
| [Q874531](https://www.wikidata.org/wiki/Q874531) | thatched roof | `crm:P138_represents` |
| [Q43238](https://www.wikidata.org/wiki/Q43238) | Poaceae | `crm:P138_represents` |
| [Q43742](https://www.wikidata.org/wiki/Q43742) | oasis | `crm:P138_represents` |

## Sources in the graph

These `E31 Document` nodes document the person, life events, typed
travel activities, or the Internet Archive register item. Individual
photograph catalogue records remain in the graph and appear on object cards.

- **Sven Hedin Foundation KML of expedition routes** — [https://svenhedinfoundation.org/explore-hedins-expeditions-in-google-earth/](https://svenhedinfoundation.org/explore-hedins-expeditions-in-google-earth/), [https://svenhedinfoundation.org/wp-content/uploads//kml/exp_routes_v2.kml](https://svenhedinfoundation.org/wp-content/uploads//kml/exp_routes_v2.kml)
- **Sven Hedin Foundation expedition routes page** — [https://svenhedinfoundation.org/explore-hedins-expeditions-in-google-earth/](https://svenhedinfoundation.org/explore-hedins-expeditions-in-google-earth/)
- **Swedish National Museums record for Sven Hedin** — [https://collections.smvk.se/carlotta-vkm/web/object/1238679](https://collections.smvk.se/carlotta-vkm/web/object/1238679)
- **Swedish National Museums record for the second Central Asian expedition** — [https://collections.smvk.se/carlotta-em/web/object/2778964](https://collections.smvk.se/carlotta-em/web/object/2778964)
- **Wikidata record for Sven Hedin** — [https://www.wikidata.org/wiki/Q154759](https://www.wikidata.org/wiki/Q154759)

## Graph inventory

A class count is another projection of the same RDF. It is useful as a
sanity check and as a reminder that Markdown never replaces the graph.

| CRM / RDF class | Instances |
|---|---:|
| `E42_Identifier` | 205 |
| `D1_Digital_Object` | 172 |
| `E31_Document` | 84 |
| `E84_Information_Carrier` | 84 |
| `E52_Time-Span` | 78 |
| `E12_Production` | 75 |
| `E36_Visual_Item` | 74 |
| `E65_Creation` | 70 |
| `E55_Type` | 24 |
| `E13_Attribute_Assignment` | 23 |
| `E7_Activity` | 7 |
| `E33_Linguistic_Object` | 6 |
| `E53_Place` | 5 |
| `E21_Person` | 2 |
| `E78_Collection` | 2 |
| `E67_Birth` | 1 |
| `E69_Death` | 1 |
| `E73_Information_Object` | 1 |
| `E22_Human-Made_Object` | 1 |

Triples in the loaded graph: **6289**.

## Re-running this projection

```bash
python scripts/rdf_to_markdown_report.py --online
python scripts/rdf_to_markdown_report.py --view timeline
python scripts/rdf_to_markdown_report.py --view catalogue
python scripts/rdf_to_markdown_report.py --view register
```

Change the SPARQL lenses in `scripts/rdf_to_markdown_report.py` to emit a
different narrative, a map list, or HTML. The Turtle does not need to be
rewritten for a new reading.
