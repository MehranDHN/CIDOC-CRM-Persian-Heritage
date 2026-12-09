# Getty Vocabularies API: Current Status and Query Examples

**Status checked:** 9 December 2026  
**Scope:** Getty Vocabularies, especially the Art & Architecture Thesaurus (AAT)

## Executive summary

Getty's redesigned Vocabularies services are publicly available. The current API documentation describes:

- Record retrieval through a REST-style API, with Linked Art JSON-LD records.
- A public SPARQL endpoint and browser-based SPARQL editor for searching and querying the linked data.
- An Activity Streams API for following record changes.
- Backward-compatible record URIs at `vocab.getty.edu`.
- Full data downloads in progress, according to the documentation.

For finding a concept by a word or phrase, use SPARQL: the documentation does not describe a separate keyword-search REST endpoint. A SPARQL `SELECT` query returns rows (commonly SPARQL Results JSON); a `CONSTRUCT` query returns an RDF graph that can be serialized as Turtle. To retrieve a known concept record as JSON-LD, request its record URI instead.

## Services and status

| Service | Endpoint | Current status / purpose |
|---|---|---|
| Getty Vocabularies API documentation | [data.getty.edu/vocabularies/docs](https://data.getty.edu/vocabularies/docs/) | Documentation marked as a work in progress; last updated 3 December 2026. |
| REST-style record access | `https://data.getty.edu/vocab/{VOCAB_ID}/{ENTITY_ID}` | Retrieve a known AAT, TGN, or ULAN record. AAT records are JSON-LD. |
| SPARQL endpoint | [data.getty.edu/vocab/sparql](https://data.getty.edu/vocab/sparql) | Query the vocabulary knowledge graph. |
| SPARQL user interface | [data.getty.edu/vocab/sparql-ui](https://data.getty.edu/vocab/sparql-ui) | Browser-based interface for writing and running SPARQL queries. |
| Activity Stream | [data.getty.edu/vocab/activity-stream](https://data.getty.edu/vocab/activity-stream) | Follow published record changes; pages of activities are available. |
| Legacy record URIs | `https://vocab.getty.edu/{VOCAB_ID}/{ENTITY_ID}` | Backward-compatible AAT, TGN, and ULAN record URIs. |
| Full data downloads | Linked Art JSON-LD and CSV | Documentation describes the downloads as in progress. |

The revision history lists **version 1.0, First Public Release, 3 December 2026**. The documentation says the dataset is available under **CC0** and asks users to acknowledge Getty where possible.

## Two different kinds of JSON

It helps to distinguish the following:

1. **SPARQL Results JSON** is a table-like response to a `SELECT` query. It contains variables and their bindings, such as a matching concept URI and label.
2. **JSON-LD** is a graph-shaped representation of a concept record. Retrieve it from the concept's record URI.

Similarly, a SPARQL `CONSTRUCT` query returns an RDF graph. Request Turtle to serialize that graph as Turtle. The returned graph is defined by the query; it is not automatically the complete record.

## Searching for AAT concepts by keyword

Use the SPARQL UI for interactive searches, or send a GET request to the endpoint with a SPARQL query in the `query` parameter. The query below searches Getty AAT labels for the phrase `Persian rugs`:

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>

SELECT DISTINCT ?aat ?label
WHERE {
  ?aat crm:P1_is_identified_by ?name .
  ?name crm:P190_has_symbolic_content ?label .
  FILTER(
    STRSTARTS(STR(?aat), "https://data.getty.edu/vocab/aat/") ||
    STRSTARTS(STR(?aat), "http://vocab.getty.edu/aat/")
  )
  FILTER(CONTAINS(LCASE(STR(?label)), "persian rugs"))
}
LIMIT 25
```

The result includes the concept URI and matching term. `CONTAINS` is a case-insensitive substring check here; it is not fuzzy matching, stemming, or a full-text search service. Change the text in the last `FILTER` to try terms such as `"safavid carpets"`, `"kufic"`, or another English term. Labels may be available in multiple languages; the filter above searches their text without restricting language.

### Sending the keyword query as a URL query string

The endpoint accepts the query in the `query` parameter and the requested result format in `format`. The following PowerShell-friendly `curl.exe` command safely URL-encodes both parameters:

```powershell
curl.exe --get "https://data.getty.edu/vocab/sparql" `
  --data-urlencode 'query=PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
SELECT DISTINCT ?aat ?label
WHERE {
  ?aat crm:P1_is_identified_by ?name .
  ?name crm:P190_has_symbolic_content ?label .
  FILTER(
    STRSTARTS(STR(?aat), "https://data.getty.edu/vocab/aat/") ||
    STRSTARTS(STR(?aat), "http://vocab.getty.edu/aat/")
  )
  FILTER(CONTAINS(LCASE(STR(?label)), "persian rugs"))
}
LIMIT 25' `
  --data-urlencode 'format=application/sparql-results+json'
```

This is an HTTP GET request: `--get` puts the encoded parameters into the query string. A browser or HTTP client can use the same endpoint and parameters, provided the SPARQL query is URL-encoded. The SPARQL UI is more convenient for longer queries.

## Persian art example: find Persian rugs and retrieve the concept

The AAT concept for **Persian rugs** is `300451764`; Getty's current record identifies the preferred label as “Persian rugs” and includes alternate labels such as “Persian rug” and “Persian carpet.”

### Fetch the whole concept record as JSON-LD

Use the known AAT identifier:

```text
https://data.getty.edu/vocab/aat/300451764
```

The backward-compatible JSON URL also works:

```text
https://vocab.getty.edu/aat/300451764.json
```

For an example concept closely related to Persian art and material culture, Getty also publishes **Safavid carpets**, AAT `300451765`:

```text
https://vocab.getty.edu/aat/300451765.json
```

Its broader concept is Persian rugs (`300451764`).

### Retrieve a selected graph as Turtle

To serialize the Persian rugs concept's direct triples and its term-label strings as Turtle, use a `CONSTRUCT` query:

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>

CONSTRUCT {
  <https://data.getty.edu/vocab/aat/300451764> ?p ?o .
  ?name crm:P190_has_symbolic_content ?label .
}
WHERE {
  <https://data.getty.edu/vocab/aat/300451764> ?p ?o .
  OPTIONAL {
    <https://data.getty.edu/vocab/aat/300451764>
      crm:P1_is_identified_by ?name .
    ?name crm:P190_has_symbolic_content ?label .
  }
}
```

Request Turtle with `format=text/turtle`:

```powershell
curl.exe --get "https://data.getty.edu/vocab/sparql" `
  --data-urlencode 'query=PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
CONSTRUCT {
  <https://data.getty.edu/vocab/aat/300451764> ?p ?o .
  ?name crm:P190_has_symbolic_content ?label .
}
WHERE {
  <https://data.getty.edu/vocab/aat/300451764> ?p ?o .
  OPTIONAL {
    <https://data.getty.edu/vocab/aat/300451764>
      crm:P1_is_identified_by ?name .
    ?name crm:P190_has_symbolic_content ?label .
  }
}' `
  --data-urlencode 'format=text/turtle'
```

To save the Turtle result to a file, append `-o persian-rugs.ttl` to the command. The constructed graph above includes direct statements about the concept and label strings it finds. It is an intentionally bounded graph, not necessarily every statement and nested term-detail included in the full JSON-LD record.

## Other Persian culture and art query patterns

The keyword query above searches labels attached to AAT concepts. Use these terms as discovery candidates, not as claims that every phrase has an exact Getty match:

| Candidate label text | Example research angle |
|---|---|
| `Nastaliq`, `Nasta'liq` | Search for the calligraphic hand and spelling variants; also try broader `Persian scripts` |
| `miniature painting`, `Persian miniature`, `miniature paintings` | Search art-form and manuscript-illumination terminology |
| `Farsi`, `Persian language` | Search language names; `fa` is a language code, not a label to expect in a text search |
| `caravanserai`, `caravanserais` | Search architectural and accommodation terminology |
| `Persian rugs`, `Safavid carpets`, `Kufic` | Existing examples elsewhere in this report |
| `Isfahan` | Search TGN for the geographic place; AAT is for generic concepts |

For each candidate, replace the final string in the `FILTER` with the phrase to search, for example `"nastaliq"` or `"miniature painting"`. Getty's current record for **caravanserais** is AAT `300007148`; the redesigned record is available at [data.getty.edu/vocab/aat/300007148](https://data.getty.edu/vocab/aat/300007148), and the backward-compatible URI is [vocab.getty.edu/aat/300007148.json](https://vocab.getty.edu/aat/300007148.json). Its preferred term is plural; the singular string `caravanserai` is also a substring of `caravanserais` for the `CONTAINS` query used here, but exact-label and token-based searches may behave differently.

### When an AAT search returns no rows

A successful `SELECT` can return an empty result set (`results.bindings: []`). For example, try a narrow search for the exact phrase `"Persian miniature painting"` using the query above. An empty set means that this query found no AAT label containing that exact contiguous text; it does **not** prove that Getty has no related concept. The endpoint may also be temporarily unavailable or the query may have an error, which is different from a valid empty result.

For a valid empty result:

1. Check that the endpoint returned a successful response and that the SPARQL query has no syntax error.
2. Try likely variants and related terms: `"Persian miniature"`, `"miniature"`, `"manuscript illumination"`, or alternate transliterations such as `"Nasta'liq"` and `"Nastaliq"`.
3. Check language and vocabulary scope. Searching AAT labels is not a search across TGN places, ULAN people/groups, every language code, or all cultural-heritage sources.
4. If Getty still has no useful match, use another authority such as Wikidata as a discovery source, then assess its scope, labels, references, and identifiers before deciding whether it suits the catalog.

The Getty SPARQL endpoint timed out during a live check for this report update. The candidate searches above are therefore query examples, not claims about current hit counts; rerun them in the [Getty SPARQL UI](https://data.getty.edu/vocab/sparql-ui) before relying on result counts or absence.

## Similar discovery query with Wikidata

Wikidata's Query Service can search both labels and alternate labels using SPARQL. This query searches English and Persian labels for the four example themes. It can return multiple items for broad terms, so inspect each item's description and statements rather than treating a text match as an authority decision:

```sparql
PREFIX wikibase: <http://wikiba.se/ontology#>
PREFIX bd: <http://www.bigdata.com/rdf#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX schema: <http://schema.org/>

SELECT DISTINCT ?term ?item ?matchedLabel ?itemLabel ?description
WHERE {
  VALUES ?term { "nastaliq" "miniature" "farsi" "caravanserai" }
  ?item (rdfs:label|skos:altLabel) ?matchedLabel .
  FILTER(LANG(?matchedLabel) IN ("en", "fa"))
  FILTER(CONTAINS(LCASE(STR(?matchedLabel)), ?term))
  OPTIONAL {
    ?item schema:description ?description .
    FILTER(LANG(?description) = "en")
  }
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "en,fa" .
  }
}
LIMIT 100
```

Run it in the [Wikidata Query Service](https://query.wikidata.org/). This is still a literal substring search, not fuzzy matching. It searches Wikidata labels and aliases, which differ from Getty's AAT label data; results should not be assumed equivalent or interchangeable. Useful starting records found in Wikidata include [Nastaʿlīq (Q1133121)](https://www.wikidata.org/wiki/Q1133121), [Persian miniature (Q678664)](https://www.wikidata.org/wiki/Q678664), [Persian language (Q9168)](https://www.wikidata.org/wiki/Q9168), and [caravanserai (Q186347)](https://www.wikidata.org/wiki/Q186347). The caravanserai record cites Getty AAT `300007148`. Wikidata's Query Service is also migrating its backend; check the current [migration guidance](https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/WDQS_backend_update) if an endpoint or query feature changes.

### Wikidata entity search API: JSON results

For a simpler keyword lookup, Wikidata also exposes the MediaWiki `wbsearchentities` API. Unlike the SPARQL query above, this is a search endpoint: it returns a ranked list of likely entities as JSON, including each entity ID, label, description, and match details. It is useful for interactive lookup, but a text match is only a candidate, not an authority decision.

For example, search for Persian miniature terminology from PowerShell:

```powershell
curl.exe --get "https://www.wikidata.org/w/api.php" `
  --data-urlencode "action=wbsearchentities" `
  --data-urlencode "search=Persian miniature" `
  --data-urlencode "language=en" `
  --data-urlencode "uselang=en" `
  --data-urlencode "format=json"
```

`language=en` controls the language used to select matching entities; `uselang=en` requests English labels and descriptions in the response.

An abbreviated response for that query looks like:

```json
{
  "searchinfo": {
    "search": "Persian miniature"
  },
  "search": [
    {
      "id": "Q678664",
      "concepturi": "http://www.wikidata.org/entity/Q678664",
      "label": "Persian miniature",
      "description": "small Persian painting on paper",
      "match": {
        "type": "label",
        "language": "en",
        "text": "Persian miniature"
      }
    }
  ],
  "success": 1
}
```

The API's search results for the other candidate terms also provide useful starting points:

| `search` value | Example result | Match note |
|---|---|---|
| `Nastaliq` | [Nastaʿlīq (Q1133121)](https://www.wikidata.org/wiki/Q1133121) | Result label uses a diacritic; inspect the description and item statements |
| `Persian miniature` | [Persian miniature (Q678664)](https://www.wikidata.org/wiki/Q678664) | Described as a small Persian painting on paper |
| `Farsi language` | [Persian language (Q9168)](https://www.wikidata.org/wiki/Q9168) | The search matched the English alias “Farsi language” |
| `Caravanserai` | [caravanserai (Q186347)](https://www.wikidata.org/wiki/Q186347) | A generic type of roadside inn; Getty AAT alignment is recorded on the item |

This endpoint can also return an empty list. For example, the English search `Persian miniature painting` returned:

```json
{
  "searchinfo": {
    "search": "Persian miniature painting"
  },
  "search": [],
  "success": 1
}
```

An empty `search` array means that this API search found no candidates for that wording and language; it does not prove that the concept is absent from Wikidata. Try alternate labels such as `Persian miniature`, then inspect and verify a candidate's item page. Once an ID is selected, retrieve the entity's full Wikibase JSON with:

```text
https://www.wikidata.org/w/api.php?action=wbgetentities&ids=Q678664&format=json
```

```text
https://www.wikidata.org/w/api.php?action=wbsearchentities&search=Sven%20Hedin&language=en&format=json
```


That entity JSON is not Linked Art JSON-LD. Also distinguish it from Wikidata Query Service output: a SPARQL `SELECT` request with `format=json` returns SPARQL Results JSON (variables and row bindings), while `wbsearchentities` returns ranked entity-search matches.

For Farsi specifically, Wikidata also records the ISO 639-1 code `fa` on the Persian language item. Query by the code rather than searching for the string `fa` in labels:

```sparql
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wikibase: <http://wikiba.se/ontology#>
PREFIX bd: <http://www.bigdata.com/rdf#>

SELECT ?language ?languageLabel
WHERE {
  ?language wdt:P218 "fa" .
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "en,fa" .
  }
}
```

This distinction is useful in catalogs: store `fa` in the language-code field, while linking the language entity (for example Wikidata Q9168) as a controlled concept when appropriate.

### Exact AAT concept lookup by identifier

Once you know an AAT identifier, query its labels directly instead of searching all labels:

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>

SELECT ?label
WHERE {
  <https://data.getty.edu/vocab/aat/300194434>
    crm:P1_is_identified_by ?name .
  ?name crm:P190_has_symbolic_content ?label .
}
LIMIT 30
```

This returns labels for **Kufic**, AAT `300194434`, including alternative terms. Its record can be fetched as JSON-LD at [vocab.getty.edu/aat/300194434.json](https://vocab.getty.edu/aat/300194434.json). Use this exact-ID pattern when an existing catalog record already stores the Getty identifier.

## Choosing the response format

### SPARQL query results

For a `SELECT` query, request SPARQL Results JSON:

```text
format=application/sparql-results+json
```

The response has a `head.vars` section and `results.bindings` containing the rows. For example, the keyword query can return `aat` and `label` columns.

### RDF graph results

For a `CONSTRUCT` query, request Turtle:

```text
format=text/turtle
```

The response is RDF triples in Turtle/N-Triples-compatible syntax. `CONSTRUCT` is appropriate when you need a graph rather than a table. Keep the construct template focused so the response contains the triples your application needs.

### Record content negotiation

The legacy base record URI supports HTTP content negotiation as documented by Getty:

```powershell
curl.exe -L -H "Accept: application/json" `
  "https://vocab.getty.edu/aat/300451764"
```

Getty documents that requesting `text/html` routes to the human-readable Getty record page, while requesting `application/json` returns its Linked Art JSON-LD representation. The `.json` convenience URL is simpler and avoids relying on the client to set an `Accept` header:

```text
https://vocab.getty.edu/aat/300451764.json
```

Use the SPARQL `format` parameter to select SPARQL result serialization, and record URI content negotiation (or `.json`) to select a record representation. These are related but distinct interfaces.

## A small Python reconciliation pipeline

A lightweight OpenRefine-like workflow can accept a list of source terms, search Getty's AAT, TGN, and ULAN through SPARQL, and search Wikidata with `wbsearchentities`. Normalize the different response shapes into candidate records, but keep the source and original match details so a curator can compare them:

1. Read each term with optional context such as entity kind, source language, and collection.
2. Query the relevant Getty vocabularies and Wikidata; use bounded results and a timeout.
3. Normalize each hit to a common structure (`source`, `uri`, `label`, `description`, and `matched term`); preserve a search rank only when the service supplies one.
4. Present candidates for human review. Save an accepted URI and label only after review; keep the original string and record the selected vocabulary and review decision.

This standard-library example shows the main request and normalization steps. It deliberately does not calculate a confidence score: service ranking and string similarity are not evidence that two cultural concepts are equivalent.

```python
import json
from urllib.error import URLError
from urllib.parse import urlencode
from urllib.request import Request, urlopen

GETTY = "https://data.getty.edu/vocab/sparql"
WIKIDATA = "https://www.wikidata.org/w/api.php"
VOCABULARIES = ("aat", "tgn", "ulan")
USER_AGENT = "HeritageReconciliation/0.1 (replace-with-project-contact)"


def get_json(endpoint, params):
    request = Request(
        endpoint + "?" + urlencode(params),
        headers={"User-Agent": USER_AGENT},
    )
    with urlopen(request, timeout=20) as response:
        return json.load(response)


def search_getty(term, vocabulary):
    if vocabulary not in VOCABULARIES:
        raise ValueError("Unsupported Getty vocabulary")
    literal = json.dumps(term)
    query = f"""
        PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
        SELECT DISTINCT ?entity ?label WHERE {{
          ?entity crm:P1_is_identified_by ?name .
          ?name crm:P190_has_symbolic_content ?label .
          FILTER(
            STRSTARTS(STR(?entity), "https://data.getty.edu/vocab/{vocabulary}/") ||
            STRSTARTS(STR(?entity), "https://vocab.getty.edu/{vocabulary}/") ||
            STRSTARTS(STR(?entity), "http://vocab.getty.edu/{vocabulary}/")
          )
          FILTER(CONTAINS(LCASE(STR(?label)), LCASE({literal})))
        }}
        LIMIT 10
    """
    data = get_json(GETTY, {
        "query": query,
        "format": "application/sparql-results+json",
    })
    bindings = data.get("results", {}).get("bindings")
    if bindings is None:
        raise ValueError("Unexpected Getty SPARQL response")
    return [
        {
            "source": "Getty " + vocabulary.upper(),
            "uri": row["entity"]["value"],
            "label": row["label"]["value"],
            "description": None,
            "matched_term": row["label"]["value"],
        }
        for row in bindings
    ]


def search_wikidata(term):
    data = get_json(WIKIDATA, {
        "action": "wbsearchentities",
        "search": term,
        "language": "en",
        "uselang": "en",
        "format": "json",
    })
    hits = data.get("search")
    if hits is None:
        raise ValueError("Unexpected Wikidata search response")
    return [
        {
            "source": "Wikidata",
            "id": hit["id"],
            "uri": hit.get("concepturi"),
            "label": hit.get("label"),
            "description": hit.get("description"),
            "matched_term": (hit.get("match") or {}).get("text"),
            "rank": rank,
        }
        for rank, hit in enumerate(hits, 1)
    ]


def reconcile(term):
    candidates, errors, successful_searches = [], [], 0
    for vocabulary in VOCABULARIES:
        try:
            found = search_getty(term, vocabulary)
            successful_searches += 1
            candidates.extend(found)
        except (URLError, TimeoutError, json.JSONDecodeError, ValueError) as exc:
            errors.append({"source": "Getty " + vocabulary.upper(), "error": str(exc)})
    try:
        found = search_wikidata(term)
        successful_searches += 1
        candidates.extend(found)
    except (URLError, TimeoutError, json.JSONDecodeError, ValueError) as exc:
        errors.append({"source": "Wikidata", "error": str(exc)})

    status = (
        "partial" if errors and successful_searches else
        "error" if errors else
        "candidates" if candidates else
        "no_match"
    )
    return {
        "input": term,
        "status": status,
        "candidates": candidates,
        "errors": errors,
    }


if __name__ == "__main__":
    for term in ("Nastaliq", "Persian miniature", "Farsi language", "Caravanserai"):
        print(json.dumps(reconcile(term), ensure_ascii=False))
```

Each printed line is a JSON record suitable for a review queue or conversion to CSV. `no_match` means all queried services responded successfully but returned no candidates; `error` means no source completed successfully; `partial` records a mixture of successful queries and failures. In a production tool, add caching, polite request pacing, retry/backoff for transient failures, a configurable result limit, and input language/context. Use exact identifiers for later record retrieval, and let a reviewer accept or reject a candidate; do not silently replace source terms based only on similar labels.

## Recommendations and caveats

- **Use the SPARQL UI first** to iterate on query syntax, then automate with GET requests and URL-encoded parameters.
- **Use keyword SPARQL for discovery** and the record URI for full JSON-LD retrieval after selecting a concept.
- **Use `SELECT` for result rows and `CONSTRUCT` for RDF graphs.** Do not expect a `SELECT` response to be a complete concept record.
- **Use AAT, TGN, and ULAN for their respective entities.** AAT represents generic concepts; TGN places; ULAN people and groups. For Isfahan as a place, search TGN rather than restricting the query to AAT.
- **Use AAT URIs as identifiers, not labels alone**, in catalog data. Getty recommends citing the URI and acknowledging the vocabulary.
- **Bound and narrow queries.** Include a vocabulary URI filter, a specific term, and a `LIMIT`; avoid unbounded whole-graph requests.
- **Do not assume the initial release is feature-complete.** The API documentation is explicitly marked as a work in progress, and the full-data download section is still in progress.
- **Respect the distinction between Getty AAT and local extensions.** A local project term that is aligned to AAT is not automatically an official Getty AAT concept.

## Official references

- [Getty Vocabularies API documentation](https://data.getty.edu/vocabularies/docs/)
- [Getty Vocabularies revision history](https://data.getty.edu/vocabularies/docs/revision/)
- [Getty SPARQL UI](https://data.getty.edu/vocab/sparql-ui)
- [Getty Vocabularies SPARQL endpoint](https://data.getty.edu/vocab/sparql)
- [Persian rugs, AAT 300451764](https://vocab.getty.edu/aat/300451764.json)
- [Safavid carpets, AAT 300451765](https://vocab.getty.edu/aat/300451765.json)
- [Kufic, AAT 300194434](https://vocab.getty.edu/aat/300194434.json)
- [Caravanserais, AAT 300007148](https://data.getty.edu/vocab/aat/300007148)
- [Wikidata Query Service](https://query.wikidata.org/)
- [Wikidata SPARQL query service help](https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service)
- [Wikidata Query Service backend migration](https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/WDQS_backend_update)
- [Wikidata `wbsearchentities` API](https://www.wikidata.org/w/api.php?action=help&modules=wbsearchentities)
- [Wikidata `wbgetentities` API](https://www.wikidata.org/w/api.php?action=help&modules=wbgetentities)
