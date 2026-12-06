# Report: QDL’s Iran 1947 correspondence and reports

## Scope and evidence

This report models QDL’s Presentation API 2.0 Manifest for **Ext 5000/47/1,
“Persian situation: miscellaneous reports”**. The supplied Manifest has 702
Canvases, each with one image annotation/resource and a page-record URL. Its
sequence labels run out of 704: the source labels **301/704** and **302/704**
are absent. The transition is `[149v] (300/704)` to `[151r] (303/704)`;
therefore `[150r]` and `[150v]` are plausible missing folio labels, not
reconstructed Canvas records.

The Manifest contains no OCR. It does contain the archive reference, QDL
description, foliation/arrangement notes, page labels, image dimensions,
Image API service identifiers, and page-record links. QDL catalogue requests
returned HTTP 403 in this environment, so this graph does not claim to have
extracted OCR or page classifications from those pages. The supplied OCR for
the sample is preserved verbatim in the graph.

The Manifest has one IIIF `sc:Range` table of contents, which references the
same 702 Canvases as the sequence. The graph retains that Range as a separate
navigation resource rather than treating it as another set of pages.

### File-level description

QDL describes the file as mostly secret diplomatic reports and correspondence
between the British ambassador in Tehran and the Foreign Office in London,
with some Iranian newspaper clippings. Its description discusses the 1947
constitutional crisis, Soviet occupation of Iranian territory in Azerbaijan,
Prime Minister Ahmad Qavam, the Shah, British forces, political factions,
Anglo-Persian Oil Company, Mohammed Mossaddegh, and the Persian Government's
seven-year development plan. These are **file-level subjects**; they are not
asserted as subjects of every page or of the sample telegram.

The catalogue metadata dates the file **8 January 1947–23 June 1948** and
states that it is arranged in approximate chronological order from rear to
front. Its physical-characteristics note says pencil foliation begins at the
front cover with 1 and ends at the inside back cover with 350. The graph
preserves these as file-level metadata; it does not assign that date range or
chronological order to individual Canvases.

## Canvas inventory and type status

The graph has one `crmdig:D1_Digital_Object` per supplied Canvas and a
separate Range resource for the table of contents. Each Canvas node keeps:

- The array position (`schema:position`) independently from its source
  sequence label such as `579/704`.
- The original Canvas label and the folio locator extracted from that label.
- Manifest width and height, the source page-record URL, the Image API service
  ID, and the requested `full/1200,/0/default.jpg` derivative.
- A sequence identifier and a distinct folio-locator identifier.

| Classification | Count | Evidence |
|---|---:|---|
| Cover | 4 | Source labels explicitly mark front, front-i, back-i, and back |
| Telegrams | 1 | User-supplied OCR and sample image, Canvas position 577 |
| Blank | 0 | No evidence inspected to support assignments |
| Handwriting Note | 0 | No evidence inspected to support assignments |
| Newspaper Clipping | 0 | Mentioned at file level, not identified page by page |
| Letters | 0 | No evidence inspected to support assignments |
| Awaiting page-level classification | 697 | No supported page type currently assigned |

The local type scheme contains exactly the six requested terms. The completion
SHACL shape flags the 697 pending classifications; a second shape restricts
any assigned Canvas type to the permitted values. No “unknown” seventh type
is used.

The folio label is retained as a locator, not a unique physical-leaf key:
`197r` and `198r` each occur more than once, while labels such as `1ar` and
`138ar` are irregular. The graph therefore does not merge Canvases into
physical leaves or infer recto/verso pairs from those labels.

## Sample Canvas: telegram No. 561

The sample is distinct across several numbering systems:

| Identifier | Value |
|---|---|
| Manifest array position (one-based) | 577 |
| Source Canvas sequence label | 579/704 |
| Image filename suffix | 0579 |
| Folio locator | 288r |
| Telegram number | 561 |
| Canvas dimensions | 4416 × 5746 pixels |
| QDL page record | `https://www.qdl.qa/en/archive/81055/vdc_100076654928.0x0000b4` |

![QDL Canvas at position 577, labelled 579/704 and 288r](https://iiif.qdl.qa/iiif/images/81055/vdc_100000000517.0x00020c/IOR_L_PS_12_1223_0579.jp2/full/600,/0/default.jpg)

The image shows a “FILE COPY” stamp. That is not treated as a secrecy
classification. The file-level statement “mostly secret” is not propagated
to this page.

### Supplied OCR

OCR is split into header, distribution instructions, and body `E33
Linguistic Object` instances. Text is preserved exactly as supplied, including
apparent OCR errors; it is not silently corrected.

**Header**

> DEPAHTrEM'AL NO.l  
> FHOaVi TEHRAN TO FOK.'MGN OFFICE  
> Mr. Le Rougetel.  
> N o>56 1 D. 5.37 p.m. 20th March, 1947  
> 20th March, 1947 R. 9.30 p.tn. 20th March, 1947

**Distribution instructions**

> Repeated to British Middle East Office Cairo  
> Copies to Bagdad and Governaient of India.  
> [Copies sent to Middle East Secretariat].

**Body**

> Sayed Zia was permitted to leave prison  
> to go to his house on March 18th where he remains  
> under guard. He is said to be seriously ill,

The page is typed **Telegrams**. Its document is an `E31 Document` identified
by telegram number 561 and linked to its three transcription segments. The
body is about Seyed Zia (`wd:Q793889`) and reports that he was permitted to
leave prison for his house on 18 March 1947, where he remained under guard.
That reported occurrence is represented as an `E7 Activity` with Zia as
participant and an 18 March time-span. No prison, house location, or
permitting authority is supplied by the OCR, so none is asserted.

This is a modelling decision, not a claim that the graph independently proves
the event occurred. The graph retains the supplied OCR as the evidence, models
the reported occurrence separately, and links the occurrence back to its
telegram. A reader can inspect the evidence and challenge or refine the
interpretation without confusing the document, its text, and the event it
describes. See the [plain-language modelling rationale and entity-chain
walkthrough](README.md#from-a-historical-account-to-a-machine-readable-model)
for the decisions made at each step.

The header gives dispatch (`D.`) at 5:37 p.m. and receipt (`R.`) at 9:30 p.m.
on 20 March 1947. The graph models them as separate events and time-spans;
neither is assigned a timezone. The source identifies the message as from
Tehran to the Foreign Office and names Mr. Le Rougetel. It identifies John
Helier Le Rougetel (`wd:Q1472638`) as the sender based on that header and the
user-supplied identity. The listed copy recipients are retained, but
“Bagdad” is not converted into an institution or a specific place.

Ahmad Qavam (`wd:Q400712`) appears in QDL’s file-level description, not in the
supplied sample OCR; the graph does not connect him to the sample telegram.
Likewise, topics or people mentioned in the file description are not
automatically asserted as page-level subjects.

## Entity and property structure

| Property | CRM domain → range | Use in this graph |
|---|---|---|
| `P148 has component` | `E89 Propositional Object` → `E89 Propositional Object` | Manifest to its 702 Canvas resources |
| `P1 is identified by` | `E1 CRM Entity` → `E41 Appellation` | Canvas/file/document identifiers |
| `P2 has type` | `E1 CRM Entity` → `E55 Type` | Canvas page type; constrained to six local concepts |
| `P67 refers to` | `E89 Propositional Object` → `E1 CRM Entity` | Canvas to identified page document; document to text segments |
| `P70 documents` | `E31 Document` → `E1 CRM Entity` | QDL record to file; telegram to source-reported activities |
| `P190 has symbolic content` | `E90 Symbolic Object` → `E62 String` | Literal content of identifiers and OCR segments |
| `P129 is about` | `E89 Propositional Object` → `E1 CRM Entity` | Telegram document to Seyed Zia and the reported activity |
| `P14 carried out by` | `E7 Activity` → `E39 Actor` | Telegram dispatch sender and receipt actor |
| `P11 had participant` | `E5 Event` → `E39 Actor` | Recipients and participant in the reported activity |
| `P4 has time-span` | `E2 Temporal Entity` → `E52 Time-Span` | Dispatch, receipt, reported occurrence, and file date range |
| `P7 took place at` | `E4 Period` → `E53 Place` | Dispatch from Tehran |
| `P82a/b` | `E52 Time-Span` → `E61 Time Primitive` | Date/time bounds without inventing timezone data |

The Manifest and IIIF Canvas are digital resources. The archival file is an
`E84 Information Carrier`; the page-level telegram is a separate `E31
Document`; each OCR segment is an `E33 Linguistic Object`. This separation
allows a future human to connect one document to multiple Canvases or split a
Canvas into multiple documents without conflating the image with its content.

## Reconciliation and confidence

| Resource | Current treatment |
|---|---|
| John Helier Le Rougetel | Linked to user-supplied Wikidata `Q1472638` |
| Ahmad Qavam | Linked to user-supplied Wikidata `Q400712`; file-level only |
| Seyed Zia / Ziya’eddin Tabatabaei | Linked to user-supplied Wikidata `Q793889` |
| Six page types | Local `E55 Type`/SKOS concepts; AAT matching not yet verified |
| Confidentiality | No per-page level assigned; “FILE COPY” is not a level |
| Other people, events, and places | Not inferred beyond the supplied OCR and file description |

The AAT lookup returned HTTP 403. No `skos:exactMatch` or `skos:closeMatch`
is asserted without checking the target AAT concept. Once authority access is
available, add verified AAT matches to the six local concepts; do not broaden
the allowed Canvas type list.

## SPARQL projections

Run the following queries against `iran-1947-correspondence.ttl`:

1. [`01-canvases.rq`](../../queries/iran-1947-correspondence-report/01-canvases.rq):
   retrieve all 702 canvases with source sequence, folio, dimensions, type,
   image service, preview, and QDL page record. Expected rows: **702**.
2. [`02-unclassified-canvases.rq`](../../queries/iran-1947-correspondence-report/02-unclassified-canvases.rq):
   list pages with no allowed type. Expected rows: **697**.
3. [`03-sample-document-and-events.rq`](../../queries/iran-1947-correspondence-report/03-sample-document-and-events.rq):
   project the sample telegram's identifiers and OCR segments.
4. [`04-sample-events.rq`](../../queries/iran-1947-correspondence-report/04-sample-events.rq):
   project its source-reported events, participants, time-spans, and place.
5. [`05-reported-permission-chain.rq`](../../queries/iran-1947-correspondence-report/05-reported-permission-chain.rq):
   retrieve and label the page-record, Canvas, telegram, OCR, reported-event,
   person, and time-span relationships shown in the README's Mermaid diagram.

Each query is a projection for review or publication; it does not replace the
source graph or SHACL validation.
