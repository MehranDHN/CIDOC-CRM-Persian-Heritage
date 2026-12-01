# SPARQL lenses for the Sven Hedin Markdown report

These queries are the projection sequence used by `scripts/rdf_to_markdown_report.py`. Run them in this order against the loaded Turtle (`examples/sven-hedin/sven-hedin.ttl` plus `controlled-vocabularies/case_study_types.ttl`).

| Step | File | What it selects |
|---:|---|---|
| 1 | RDF load | Parse the Turtle files into one graph |
| 2 | `01-person.rq` | `E21 Person` with birth, death, and Wikidata alignment |
| 3 | `02-travel.rq` | Typed `E7 Activity` travel events |
| 4 | `03-work.rq` | `E73` work and `E65` creation |
| 5 | `04-collections.rq` | Every `E78 Collection` member |
| 6 | `05-digital-images.rq` | Every `crmdig:D1` access image URL |
| 7 | Graph walks | For each member: identifiers, notes, `P138`, AAT `P2`, related carriers |
| 8 | `06-register.rq` | Register pages, entries, and IIIF canvases |
| 9 | `07-places.rq` | `E53 Place` nodes and authority matches |
| 10 | `08-aat-tgn.rq` | Getty AAT types and TGN alignments |
| 11 | `09-wikidata-subjects.rq` | Wikidata URIs represented by visual items |
| 12 | External APIs | Wikidata `wbgetentities` labels; Getty SPARQL AAT/TGN labels |
| 13 | `10-sources.rq` | Documentary `E31` nodes |
| 14 | `11-stats.rq` | Class inventory |

Steps 7 and 12 are not SPARQL against the local graph. Step 7 walks CRM properties already selected by steps 5–6 so that every collection image is rendered. Step 12 asks the Wikidata MediaWiki API (`wbgetentities`) and Getty SPARQL for human-readable labels of URIs found in steps 10–11.
