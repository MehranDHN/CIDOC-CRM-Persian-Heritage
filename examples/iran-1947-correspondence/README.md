# Iran 1947 correspondence: a QDL IIIF and CIDOC CRM case study

This case study models the Qatar Digital Library (QDL) IIIF Manifest for
**Ext 5000/47/1, “Persian situation: miscellaneous reports.”** The attached
Manifest contains 702 Canvas objects, although their labels enumerate
positions out of 704. It describes a British Library archival file containing
diplomatic reports, correspondence, notes, and newspaper clippings concerning
the political situation in Iran.

The [Turtle graph](iran-1947-correspondence.ttl) preserves all 702 Canvas
records, their source labels, sequence positions, folio locators, pixel
dimensions, QDL page-record links, and Image API URLs. The
[report](report.md) explains the sequence discrepancy and works through the
user-supplied OCR for one telegram. The
[Canvas type shapes](page-type-shapes.ttl) constrain page classification to
the six requested values.

The [Linked Art comparison](linked-art-report.md) maps the case study's
Manifest, Canvas Set, archival file, document, and event patterns to Linked
Art, with a representative [JSON-LD example](linked-art-example.jsonld).
It also contrasts this 702-Canvas Manifest with the TÜYEK source Collection
of 3,600 Manifests.

## What the Manifest establishes

- IIIF Presentation API 2.0; one sequence; 702 Canvas resources, each with
  one image resource.
- One IIIF `sc:Range` table of contents references the same 702 Canvases; it
  is modeled separately from the Manifest's Canvas composition.
- QDL label and archive reference `IOR/L/PS/12/1223`; original held by the
  British Library: India Office Records and Private Papers.
- QDL Date metadata: **8 January 1947–23 June 1948**. The wider description
  says the file concerns a constitutional crisis in Iran during 1947. The
  broader date field is retained without assigning it to every page.
- Approximate chronological arrangement from the rear of the file toward the
  front; the foliation labels are source locators, not reliable unique keys.
- No OCR text is present in the Manifest. The page-level QDL catalogue links
  are preserved, but QDL catalogue requests returned HTTP 403 in this
  environment.

The sequence labels skip **301/704 and 302/704**: after `[149v] (300/704)`,
the next supplied Canvas is `[151r] (303/704)`. The missing folio labels
would likely be `[150r]` and `[150v]`; only the sequence gap itself is certain,
so no Canvas or page is invented for either position. The sample image
`IOR_L_PS_12_1223_0579.jp2` is Canvas array position **577**, source sequence
position **579/704**, and folio locator **288r**. These are three distinct
identifiers. The source also repeats the folio locators `[197r]` and
`[198r]`; the graph retains each Canvas separately instead of merging those
labels into a presumed unique physical leaf.

## From a historical account to a machine-readable model

The purpose of the model is not to turn history into computer code or to make
the graph decide what happened. It is to preserve what the sources say in a
form that people can inspect and software can search, compare, and reuse.
Think of the source file as a box of papers: the catalogue describes the box,
each scanned page is a view of one part of it, and the words on a page may
describe events involving people. Those are related facts, but they are not
the same thing.

We therefore work from evidence outward, asking a sequence of ordinary
questions:

1. **What did we actually receive?** The QDL Manifest supplies 702 digital
   page views and identifiers. We preserve those instead of making up the two
   missing sequence entries.
2. **What does each identifier identify?** Array position 577, source label
   579/704, folio 288r, image filename suffix 0579, and telegram number 561
   answer different questions. Giving each its own identifier prevents a
   researcher or a computer from treating them as interchangeable.
3. **What is the thing, and what is only a view or description of it?** The
   IIIF Canvas is a digital view; the telegram is a document; the OCR is text
   taken from that document. Keeping them separate means the image is not
   mistaken for the paper or for the message's meaning.
4. **What does the text claim happened?** The body says Seyed Zia was
   permitted to leave prison and go to his house on 18 March 1947. We model
   that reported occurrence as an activity with a participant and a time-span.
   The telegram documents the activity; it is not the activity itself.
5. **What do we not know?** The OCR does not identify who granted permission
   or where the prison and house were. The graph leaves those details absent
   instead of filling the gaps with plausible guesses.

In everyday terms, the Turtle graph writes statements like “this page view
refers to this telegram,” “this telegram refers to this text,” and “this
reported activity involved this person at this time.” CIDOC CRM gives those
statements shared names—such as `P67 refers to`, `P70 documents`, and `P4 has
time-span`—so a query can find the same kind of relationship across many
examples. A person does not need to know RDF or ontology theory to follow the
reasoning: each link answers a question about how two identified things are
connected.

This is also why the graph distinguishes **what the source says** from
**what the modeller asserts**. The OCR is preserved as supplied, including
recognition errors. The activity and participant are our structured
interpretation of that text, labelled as reported and linked back to the
telegram. Other researchers can check that interpretation against the source
and revise it without losing the underlying transcription or image reference.
The model is useful precisely because its decisions and gaps are visible.

## Page typing and enrichment

Every page type is intended to be a `crm:P2_has_type` value on its Canvas,
from this six-term local scheme:

1. Cover
2. Blank
3. Handwriting Note
4. Newspaper Clipping
5. Letters
6. Telegrams

The type constraint is intentionally **not** expanded with an “unknown” or
“other” value. From the evidence currently available, the four explicitly
labelled front/back cover Canvases and the supplied telegram page can be
typed. The other **697 Canvases remain unclassified** rather than receiving
guessed values. The completion shape makes this unfinished classification
visible; the allowed-value shape ensures any assigned type is from the six
permitted choices. Reconcile each local concept to AAT after verification.
QDL returned HTTP 403 during the AAT lookup attempt, so the graph asserts no
unverified AAT matches.

The page classification is distinct from a document's **confidentiality
marking**. QDL's statement that the papers are “mostly secret” is collection
level; it does not establish that every page, or the sample telegram, is
secret. The sample bears a visible “FILE COPY” stamp, which is not treated as
a confidentiality level.

Each Canvas keeps the page's QDL service URL and source record URL, plus a
stable local identifier and source-provided sequence/folio identifiers.
When a human identifies an item, its type can be assigned on the Canvas and
its content represented as a separate `E31 Document`; a transcription can be
represented by an `E33 Linguistic Object`. This avoids asserting that every
single page is a complete letter or telegram: a multi-page document may be
linked to several Canvases once its boundaries are established.

The sample telegram demonstrates the extension pattern:

- The page is typed **Telegrams**; its `E31 Document` carries the telegram
  number and links to the transcription segments.
- Header, distribution instructions, and message body are separate `E33
  Linguistic Object` instances. The supplied OCR is preserved as supplied,
  including apparent recognition errors.
- Sender/recipient and dispatch/receipt details are modeled as communication
  activities, with separate time-spans. The timezone is not stated.
- The body refers to Seyed Zia (`wd:Q793889`). The reported permission to
  leave prison on 18 March 1947 is modeled as a source-reported `E7 Activity`
  with him as participant. The permitting authority and place are not
  invented.
- “Bagdad” and the listed copy recipients are retained as source text where
  the institution or recipient cannot be identified confidently.

## CRM structure

```mermaid
flowchart LR
    Manifest["QDL Manifest<br/>E73 / D1"]
    Range["IIIF table-of-contents Range<br/>E73 / D1"]
    Canvas["702 IIIF Canvases<br/>D1"]
    File["Physical archival file<br/>E84"]
    Record["QDL catalogue record<br/>E31"]
    Telegram["Sample telegram No. 561<br/>E31"]
    Header["Header and distribution text<br/>E33"]
    Body["Telegram body OCR<br/>E33"]
    Dispatch["Telegram dispatch<br/>E7"]
    Receipt["Telegram receipt<br/>E7"]
    ReportedEvent["Reported permission to leave prison<br/>E7"]
    Rougetel["John Le Rougetel<br/>E21"]
    ForeignOffice["Foreign Office<br/>E40"]
    Zia["Seyed Zia<br/>E21"]
    PageType["One of six permitted page types<br/>E55"]
    DispatchTime["Dispatch time-span<br/>E52"]
    ReceiptTime["Receipt time-span<br/>E52"]
    EventTime["Reported-event time-span<br/>E52"]

    Manifest -->|"P148 has component"| Canvas
    Manifest -->|"P67 refers to"| File
    Manifest -->|"P67 refers to"| Range
    Range -->|"P148 has component"| Canvas
    Record -->|"P70 documents"| File
    Canvas -.->|"P67 refers to when identified"| Telegram
    Canvas -->|"P2 has type"| PageType
    Telegram -->|"P67 refers to"| Header
    Telegram -->|"P67 refers to"| Body
    Telegram -->|"P70 documents"| Dispatch
    Telegram -->|"P70 documents"| Receipt
    Telegram -->|"P70 documents"| ReportedEvent
    Dispatch -->|"P14 carried out by"| Rougetel
    Dispatch -->|"P11 had participant"| ForeignOffice
    Dispatch -->|"P4 has time-span"| DispatchTime
    Receipt -->|"P14 carried out by"| ForeignOffice
    Receipt -->|"P4 has time-span"| ReceiptTime
    ReportedEvent -->|"P11 had participant"| Zia
    ReportedEvent -->|"P4 has time-span"| EventTime
    Body -->|"P67 refers to"| Zia
```

The dotted Canvas-to-document link is populated only where a page has been
identified as part of a document. `P148` expresses the Manifest's digital
composition; the page's archival document and OCR are separate from the
Canvas image.

## Following `reported_permission_0579` through the graph

The word “hierarchy” is a helpful starting picture, but the model is really a
**network of named relationships**, not a strict parent/child tree. The page
record can document both a Canvas and a telegram; the telegram refers to its
text and is also about the reported activity. The activity then connects to
the person and time-span. These links let us start from the historical claim
and follow its evidence in either direction.

The [SPARQL chain query](../../queries/iran-1947-correspondence-report/05-reported-permission-chain.rq)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX ex: <https://example.org/cidoc_crm_persian_heritage/entity/iran_1947_correspondence/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT DISTINCT
  ?from ?fromLabel ?predicate ?to
  (COALESCE(STR(?toLabel), STR(?to)) AS ?toLabelOrValue)
WHERE {
  VALUES (?from ?predicate ?to) {
    (ex:qdl_page_record_0579 crm:P70_documents ex:canvas_000577)
    (ex:qdl_page_record_0579 crm:P70_documents ex:telegram_0579)
    (ex:canvas_000577 crm:P67_refers_to ex:telegram_0579)
    (ex:telegram_0579 crm:P67_refers_to ex:telegram_body_0579)
    (ex:telegram_0579 crm:P129_is_about ex:reported_permission_0579)
    (ex:telegram_body_0579 crm:P67_refers_to ex:reported_permission_0579)
    (ex:telegram_body_0579 crm:P67_refers_to wd:Q793889)
    (ex:reported_permission_0579 crm:P11_had_participant wd:Q793889)
    (ex:reported_permission_0579 crm:P4_has_time-span ex:reported_permission_time_0579)
    (ex:reported_permission_time_0579 crm:P82a_begin_of_the_begin "1947-03-18"^^xsd:date)
    (ex:reported_permission_time_0579 crm:P82b_end_of_the_end "1947-03-18"^^xsd:date)
  }
  ?from ?predicate ?to .
  OPTIONAL { ?from rdfs:label ?fromLabel . }
  OPTIONAL { ?to rdfs:label ?toLabel . }
}
ORDER BY ?from ?predicate ?to

```
returns the relationships used in the diagram below. It checks each proposed
edge against the graph and returns readable labels alongside the identifiers.
To run it, load `iran-1947-correspondence.ttl` into a SPARQL-capable RDF tool
and run the query.

![Sample](https://iiif.qdl.qa/iiif/images/81055/vdc_100000000517.0x00020c/IOR_L_PS_12_1223_0579.jp2/800,1300,2600,2500/,1200/0/default.jpg)

The short codes in the diagram identify broad kinds of things: `E31` is a
document, `D1` a digital object, `E33` text, `E7` an activity or event, `E21`
a person, and `E52` a time-span. The `P` codes are the labelled verbs between
them. The query returns one row per relationship; read together, those rows
form the connected picture below.

```mermaid
flowchart TD
    PageRecord["QDL page record<br/>E31 Document"]
    Canvas["Canvas position 577<br/>579/704 · folio 288r<br/>D1 Digital Object"]
    Telegram["Telegram No. 561<br/>E31 Document"]
    Body["Telegram body OCR<br/>E33 Linguistic Object"]
    ReportedEvent["reported_permission_0579<br/>E7 Activity"]
    Person["Seyed Zia<br/>E21 Person"]
    Time["18 March 1947<br/>E52 Time-Span"]
    Begin["Beginning bound<br/>1947-03-18"]
    End["Ending bound<br/>1947-03-18"]

    PageRecord -->|"P70 documents"| Canvas
    PageRecord -->|"P70 documents"| Telegram
    Canvas -->|"P67 refers to"| Telegram
    Telegram -->|"P67 refers to"| Body
    Telegram -->|"P129 is about"| ReportedEvent
    Body -->|"P67 refers to"| ReportedEvent
    Body -->|"P67 refers to"| Person
    ReportedEvent -->|"P11 had participant"| Person
    ReportedEvent -->|"P4 has time-span"| Time
    Time -->|"P82a begin"| Begin
    Time -->|"P82b end"| End
```

Read from left/top toward the activity: the QDL record points to the page
view and telegram; the page view refers to the telegram; the telegram's OCR
body refers to the reported event and person. Read from the event outward:
the model records Seyed Zia as its participant and 18 March 1947 as its
time-span. The text itself is kept on the `E33` body; the event's time bounds
are machine-readable values on the `E52` time-span.

The two date bounds express the day reported in the telegram, not a more
precise time. The event has no asserted location or granting authority because
the source text does not supply them. The diagram does not claim that every
link is a causal or containment relationship: each arrow is specifically
labelled with the CRM property that supports that connection.

## Sources and rights

- Qatar Digital Library, [IIIF Manifest](https://www.qdl.qa/en/iiif/81055/vdc_100000000517.0x00020c/manifest).
- Qatar Digital Library, [archive record](https://www.qdl.qa/en/archive/81055/vdc_100000000517.0x00020c).
- Wikidata: [John Helier Le Rougetel (Q1472638)](https://www.wikidata.org/entity/Q1472638), [Ahmad Qavam (Q400712)](https://www.wikidata.org/entity/Q400712), and [Seyed Zia (Q793889)](https://www.wikidata.org/entity/Q793889). These identifiers were supplied for this study.

The Manifest's licence points to QDL's `#share` anchor, not a standardized
open licence. Check QDL's current terms before reusing or redistributing
images. The repository does not include copies of the Manifest or image
files.

The `example.org` project namespace is provisional and must be replaced
before publication.
