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
