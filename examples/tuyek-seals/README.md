# TÜYEK Seal Database: a IIIF and CIDOC CRM case study

This is the second worked case study in the learning path. It uses a curated
sample from the [TÜYEK IIIF Collection](https://muhur.yek.gov.tr/iiif/koleksiyon/muhurler.json)
to show how a seal record, its manuscript page, and their digital images can be
described without treating them as the same thing.

The collection listed 3,600 Manifests when checked on 30 November 2026. This
case study selects 40 records to demonstrate different catalogue categories only for `educational purpose`.
It is a teaching sample, not a statistically representative sample of the
database: less common categories are deliberately included.

## The simple model

For each selected entry, the Turtle file keeps the source JSON record and its
IIIF Manifest as separate digital resources. The project sample contains the
40 records; the original IIIF Collection remains the source collection and
contains many more Manifests.

The graph gives the selected records and Manifests readable local identifiers,
such as `ex:record_yekmu2020` and `ex:manifest_yekmu1281`. Each local node
retains the original TÜYEK URL through `dcterms:source`, so the dot-free
identifiers do not replace or alter the source URLs.

```mermaid
flowchart TD
    Collection["TÜYEK IIIF Collection"]
    Manifest["IIIF Manifest"]
    SealCanvas["Canvas: seal close-up"]
    PageCanvas["Canvas: manuscript page"]
    Sample["Curated project sample (40 records)"]
    Record["TÜYEK JSON catalogue record"]
    Manuscript["Physical manuscript"]
    Folio["Physical folio / leaf"]
    Impression["Candidate seal impression"]
    Inscription["Inscription"]

    Collection -->|"includes"| Manifest
    Manifest -->|"has part"| SealCanvas
    Manifest -->|"has part"| PageCanvas
    Sample -->|"contains"| Record
    Record -.->|"points to"| Manifest
    Record -->|"documents"| Manuscript
    Manuscript -->|"P46 is composed of"| Folio
    Folio -->|"P56 bears feature"| Impression
    Folio -->|"P128 carries"| Inscription
    SealCanvas -.->|"P67 refers to"| Impression
    PageCanvas -.->|"P67 refers to"| Folio
```

In CIDOC CRM, the manuscript can be linked to its physical leaf with
[`P46 is composed of`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P46).
The leaf can be linked to the seal impression it bears with
[`P56 bears feature`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P56).
The physical leaf can also carry an
[`E34 Inscription`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E34)
through [`P128 carries`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P128).
The `1a` reference is kept as the leaf's location in the manuscript; it is not
assumed to be a separate piece of paper.

The graph applies this pattern to all 40 selected records. Each record documents
a candidate seal impression, its source manuscript and folio, and an
inscription. Its IIIF Manifest has separate seal and page Canvases that refer
to the corresponding physical features. The graph treats each seal as a
**candidate impression on the page**. This is a working interpretation of the
record, not a claim that the database has identified a surviving seal matrix.

The graph also represents the metadata fields that are present: inscription
text and available transliterations or translations, script and calligraphic
style, language, shape, physical structure, decorative elements, dimensions,
dates, and recorded owners and places. A source record documents owner and
place entries; the graph does not infer an ownership or origin relationship
that the source does not state. Missing values are left unspecified. One
record, `yekmu1637`, has no stable manuscript catalogue identifier, so its
manuscript node is kept local to that source record.

The two Canvases are separate digital views. The Manifest does not provide a
coordinate annotation locating the seal close-up on the page Canvas, so the
graph does not invent one. If the physical object turns out to be a seal
matrix rather than an impression, model that matrix as a separate object and
link it to the impression only when evidence supports the connection.

## Selected records

The selection was made from the Collection's Manifest labels, favouring
variety in record category, names, inscriptions, and dates where the labels
provided them. The 40 selected records are:

| Catalogue category | Count | Record identifiers |
|---|---:|---|
| Individual seal (*Şahıs mührü*) | 18 | `yekmu1904`, `yekmu2020`, `yekmu2648`, `yekmu0513`, `yekmu0610`, `yekmu1184`, `yekmu2094`, `yekmu0164`, `yekmu0060`, `yekmu3303`, `yekmu1249`, `yekmu1281`, `yekmu0828`, `yekmu3267`, `yekmu1363`, `yekmu1637`, `yekmu0149`, `yekmu1677` |
| Endowment seal (*Vakıf mührü*) | 8 | `yekmu0001`, `yekmu0002`, `yekmu0120`, `yekmu0127`, `yekmu0344`, `yekmu0708`, `yekmu0745`, `yekmu1503` |
| Ownership seal (*Temellük mührü*) | 4 | `yekmu0061`, `yekmu0084`, `yekmu0194`, `yekmu0166` |
| Institution seal (*Kurum mührü*) | 3 | `yekmu0363`, `yekmu0812`, `yekmu3289` |
| Library seal (*Kütüphane mührü*) | 2 | `yekmu1405`, `yekmu0041` |
| Printing-house seal (*Matbaa mührü*) | 2 | `yekmu0412`, `yekmu0395` |
| Inspection seal (*Teftiş mührü*) | 2 | `yekmu2232`, `yekmu1661` |
| Correction seal (*Tashih mührü*) | 1 | `yekmu0331` |
| **Total** | **40** | |

The RDF sample is a model of the selected records, not a replacement
catalogue. It represents the verified fields described above and links back to
each source JSON record and Manifest. The original JSON remains the place to
consult the complete catalogue metadata. Repeated external identifiers use
underscore-named Turtle prefixes, which abbreviate their full URIs without
changing them. Triples with the same subject are grouped together; each
predicate-object pair appears as a separate clause, joined with semicolons.
Canonical source IRIs retain their original punctuation; the colon in a
Turtle prefixed name is syntax, not part of the expanded IRI.
The [generated report](report.md) is a human-readable view of the same RDF graph.
It documents the SPARQL queries used to project the records and embeds linked
page and seal image previews from the IIIF Manifests. The previews are subject
to the source's InC-NC/1.0 image rights statement. Regenerate it from the
repository root (with network access for the previews) using:

```bash
python scripts/rdf_to_markdown_report.py --graph examples/tuyek-seals/tuyek-seals.ttl --view seals --online --output examples/tuyek-seals/report.md
```

## Reconciliation notes

The graph includes the supplied Getty AAT mappings for “seal” and the Arabic
script and calligraphic-style terms. It keeps script and calligraphic style
separate: “Arabic script” describes the writing system, while Kufic, Naskhi,
Thuluth, Nastaliq, and Divani describe styles. A style is attached to a record
only when that record's metadata supports it.
The source metadata uses `Taliq` for many records; it is kept as a separate
local term rather than equated with the supplied AAT term for Nastaliq.

Two supplied identifiers are retained as candidate references:

- Wikidata `Q162919` is linked to the seal concept.
- `Iconclass 44B195` is kept as a candidate reference, not treated as an
  equivalent of the AAT seal type. Iconclass is used for subject
  classification, which is a different role.
- `Biblissima Q295346` is retained as a supplied identifier, but its canonical
URI and exact semantic match still need verification.

## Publisher and citations

The publisher is the Turkish Manuscripts Authority
(*Türkiye Yazma Eserler Kurumu Başkanlığı*). The Turtle file records the
publisher and the source-provided English bibliographic citation for each
selected JSON record.

For the collection, cite: TÜYEK Seal Database, “TÜYEK Seal Database IIIF
Collection,” Turkish Manuscripts Authority, accessed 30 November 2026,
<https://muhur.yek.gov.tr/iiif/koleksiyon/muhurler.json>.

For an individual seal, use that record's `citation.en` value in its JSON
record. It includes the record-specific title, publisher, identifier, URL, and
access date.

## Rights and validation status

The source records identify CC BY 4.0 for metadata. Image rights are separate:
the Manifest states `InC-NC/1.0` and the JSON points to the institution's image
terms. Attribute the metadata to the TÜYEK Seal Database, Turkish Manuscripts
Authority. Check the image terms before reusing images.

All 40 selected JSON records were retrieved on 30 November 2026; some requests
were rate-limited and succeeded on retry. The graph records their supplied
values without normalizing them. For example, `yekmu1637` is labelled as Latin
script even though its `inscription.arabic` field contains Arabic characters;
confirm that cataloguing value before drawing conclusions about the script.
All 40 JSON records provide separate seal and page image data and a Manifest
URI. The Canvas URL pattern was checked against sample Manifests, but every
Manifest has not been independently dereferenced. The project namespace in
the Turtle uses `example.org` and must be replaced before publication.
