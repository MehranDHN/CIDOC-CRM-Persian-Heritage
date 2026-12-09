# Extending AAT Locally and Keeping a Useful Subset in Sync

**Status reviewed:** 9 December 2026  
**Project context:** IIIFDexir's selected AAT graph in [`aat_hierarchy.ttl`](../Ontology/aat_hierarchy.ttl)

## Executive recommendation

Keep a small, curated AAT-aligned vocabulary for IIIFDexir. Use Getty's concepts whenever they cover the subject, and mint project-owned concepts only when a necessary term is missing or needs a more specific local concept. Connect those local concepts to the closest appropriate Getty concept, but never present them as Getty-assigned concepts.

The current single-file approach is useful for visualizing a facet or a complete local hierarchy. There is no need to discard that convenience. The important distinction is between:

1. **The maintained source data**: the selected Getty concepts and the locally authored extensions, with their origins recorded.
2. **The visualization/query graph**: the combined, facet-ready graph that tools can load as `aat_hierarchy.ttl`.

Initially, these can remain in one file if every entry's origin is clear and updates are careful. As synchronization becomes automated, keep source layers separate and regenerate or merge them into the same familiar `aat_hierarchy.ttl` output. This preserves current visualizations and queries while reducing the risk that a Getty refresh overwrites project-specific Persian terminology.

## What the current graph is doing

The current file is not just a Getty export. It is a useful **project-specific subset and hierarchy**:

- The file uses a local `mdhn:` namespace for terms such as `mdhn:aat300194434`.
- It adds project types including `mdhn:ResourceType`, `mdhn:AATSubject`, and `mdhn:ScriptStyleType`.
- It adds local terms, Persian labels, comments, and flags such as `mdhn:isInExtendedScope`.
- It connects terms with `mdhn:hasAATBroader`, declared as a subproperty of `skos:broader`.
- Its AAT-like numeric local IDs include entries such as `mdhn:aat900010155`, representing locally curated script terminology.

For example, the `qalam-e masqi` hierarchy is particularly useful for Persian calligraphy, and its local terms and measurements are not simply a Getty data dump. The current structure supports the project’s local categorization and visualization goals.

One identity detail matters for external data exchange: `mdhn:aat300194434` is a URI in the `mdhn:` namespace, not the Getty URI `http://vocab.getty.edu/aat/300194434`. Matching numeric suffixes do not make those URIs identical. A local node can act as a project proxy for a Getty concept, but the graph should state that mapping explicitly.

Also note that the current namespace declaration is `http://example.com/mdhn/`. If that is a placeholder, replace it with a stable namespace under project control before relying on these URIs as permanent public identifiers. Existing URIs may already be referenced elsewhere, so plan any change as a migration rather than a casual rename.

## Options for representing Getty concepts and local additions

| Approach | How it works | Benefits | Trade-offs |
|---|---|---|---|
| **Use Getty concepts directly** | Reference the canonical AAT URI in resource metadata, for example `aat:300194434`. | Clear authority, less duplicate data, straightforward linking to Getty. | Requires tools and queries to handle external URIs; local labels and application-specific types need a separate layer. |
| **Maintain local proxy records for selected Getty concepts** | Keep project URIs such as `mdhn:aat300194434`, and explicitly map each proxy to the Getty URI. | Minimizes disruption to current data and application code; supports local types and labels. | Adds duplicate identity records that must be reconciled; the proxy must never be mistaken for the Getty record. |
| **Create project-owned extension concepts** | Mint a URI in a project namespace, give it labels and a definition, and connect it to an appropriate broader Getty concept. | Supports precise local terms absent from AAT, including specialist Persian cultural terminology. | The project owns maintenance and must record sources, scope, and mapping quality. |
| **Maintain a fork of AAT** | Copy and revise a large portion of Getty's vocabulary as an independent authority. | Maximum independence and custom control. | High synchronization, provenance, and maintenance costs; local edits can diverge from Getty and are easily confused with official terms. |
| **Use labels without minting new concepts** | Add project-specific preferred or alternative labels to an existing concept in a project overlay. | Simple when the local wording is only a synonym, spelling, or translation for the same concept. | Not suitable when the local term denotes a narrower or culturally distinct concept. |

### Recommended representation rules

1. **If a Getty concept is the concept you mean, use its Getty URI.** The current Getty API documents AAT records at `https://data.getty.edu/vocab/aat/{ID}` and backward-compatible URIs at `https://vocab.getty.edu/aat/{ID}`.
2. **If a local URI is retained for compatibility, make the mapping explicit.** Use `skos:exactMatch` only where the concepts are genuinely interchangeable. Prefer `skos:closeMatch`, `skos:broadMatch`, or `skos:narrowMatch` when that is more accurate.
3. **Do not use `owl:sameAs` as a general reconciliation shortcut.** It says the two URIs identify the same thing and can have stronger consequences for graph reasoning than a vocabulary mapping.
4. **For a new local concept, mint a project URI, not a Getty-looking AAT identifier.** Do not assign a made-up `300...` number or a locally invented `mdhn:aat900...` identifier to something that could be mistaken for an official Getty AAT ID. Existing local IDs need not be renamed immediately; document and map them as legacy project identifiers.
5. **Use `skos:broader` (or the existing `mdhn:hasAATBroader`) to connect a local narrower concept to a Getty parent.** Do not claim a Getty parent where the conceptual relationship has not been reviewed.
6. **Keep local labels and commentary in the project layer.** A Persian label or specialist gloss can be valuable without implying that Getty published or endorsed it.
7. **Record evidence and status.** For each extension, retain a definition, language-tagged labels, the source or scholarly reference, curator/review date, and whether the term is proposed, reviewed, deprecated, or mapped to Getty.

If existing code expects `mdhn:hasAATBroader`, keep it for compatibility. Since it is already declared as a subproperty of `skos:broader`, the project can gradually make SKOS relationships more visible to general-purpose tools without abruptly changing all consumers.

## Example: a project-owned local extension

The following is illustrative. The label is intentionally generic: create a real local concept only after checking that AAT does not already provide the concept you need. Replace the example namespace with the project's permanent namespace before publishing.

```turtle
@prefix aat:   <http://vocab.getty.edu/aat/> .
@prefix local: <https://id.example.org/vocab/aat-local/> .
@prefix mdhn:  <http://example.com/mdhn/> .
@prefix skos:  <http://www.w3.org/2004/02/skos/core#> .
@prefix dcterms: <http://purl.org/dc/terms/> .

local:regionalPersianRugTerm
    a skos:Concept, mdhn:AATSubject ;
    skos:prefLabel "Project-curated regional rug term"@en ;
    skos:definition "A locally used, narrower concept; provide a reviewed definition here."@en ;
    skos:inScheme local:aatExtensions ;
    skos:broader aat:300451764 ;
    dcterms:source <https://example.org/catalogue-or-publication> .

local:aatExtensions
    a skos:ConceptScheme ;
    skos:prefLabel "IIIFDexir local AAT extensions"@en .
```

In this example, AAT `300451764` is **Persian rugs**. The local concept is not represented as a Getty concept and does not receive a Getty identifier. For an extension that is a narrower member of an existing local branch, use that local broader concept instead. Add `skos:closeMatch` or another mapping predicate only when a specific Getty concept has been identified and the relationship reviewed.

For a local proxy of an existing Getty concept, state the mapping, for example:

```turtle
@prefix aat:  <http://vocab.getty.edu/aat/> .
@prefix mdhn: <http://example.com/mdhn/> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .

mdhn:aat300194434
    skos:exactMatch aat:300194434 .
```

Use this only if the local proxy and the Getty concept really are equivalent. If the local record means a narrower or broader concept, use the appropriate mapping instead of `skos:exactMatch`.

## Synchronization strategies

The Getty Vocabularies API documentation was last updated 3 December 2026 and is marked as a work in progress. It documents record retrieval, SPARQL, an Activity Stream, and full Linked Art JSON-LD and CSV downloads that are still described as in progress. It also says the new API does not yet provide a way to list every resource directly.

| Strategy | Good fit | Considerations |
|---|---|---|
| **Manual record lookup** | A few concepts; curator-led review. | Retrieve the Getty record, compare it with the local entry, and record the retrieval date. Reliable for a small subset, but easy to forget. |
| **Refresh known records by URI** | A modest selected subset. | Keep the Getty ID list and periodically retrieve those records. Match by identifier, not by label. Store the last successful retrieval and do not replace a good local cache with an error response. |
| **Activity Stream plus record refresh** | Recommended incremental strategy for a maintained subset. | Process changed-record activities, refresh affected Getty records, and retain the stream position and processing log. Periodically reconcile the subset in case of interruptions or missed events. |
| **SPARQL extraction** | Building or checking a selected graph and answering hierarchy questions. | Query known URIs or a carefully bounded subset. Keep the query and extraction date. SPARQL is not a substitute for tracking every update unless the extraction is deliberately rerun. |
| **Getty full-data downloads** | Larger local snapshots once available. | The documentation lists Linked Art JSON-LD and CSV downloads, but labels the downloads as in progress. Reassess when the files, format details, and update process are published. |
| **Copy and maintain the full vocabulary yourself** | Rarely justified. | Creates a large ongoing synchronization and provenance burden; avoid for a project that needs only a selected subset. |

### Recommended sync process

For IIIFDexir's limited, curated scope, use a **hybrid incremental workflow**:

1. **Track Getty concepts by official ID.** Maintain a list of the AAT IDs used by the project and any local proxy URI associated with each ID.
2. **Use Getty's Activity Stream to find changes.** The documented feed is `https://data.getty.edu/vocab/activity-stream`. Persist the last fully processed page or activity and make processing restartable.
3. **Fetch changed records from the record API.** For each changed AAT ID, retrieve the current record from `https://data.getty.edu/vocab/aat/{ID}`. Preserve the raw response or a reproducible snapshot and record the date retrieved.
4. **Update only Getty-owned facts.** Refresh labels, official identifiers, and Getty hierarchy/record facts in the Getty-derived layer. Never overwrite local definitions, Persian labels, local relations, usage notes, or curator decisions.
5. **Handle deletions and changes explicitly.** Record the event and mark a local cache or mapping as unavailable/deprecated when appropriate. Do not silently erase local resource references that used the concept.
6. **Reconcile periodically.** Revisit the selected AAT IDs independently of the change feed to catch pipeline errors. When Getty's full downloads become available and documented, assess them as a way to rebuild the selected Getty layer.
7. **Regenerate the project graph.** Combine the selected Getty data and local extensions into a facet-ready graph for visualizations and local SPARQL queries.
8. **Validate and report.** Check that every Getty proxy has a valid Getty ID and a mapping; local IDs are not mistaken for Getty identifiers; broader links resolve; and local labels and notes survived the update. Keep a short change report.

The Activity Stream and record API should be treated as external services, not as infallible build dependencies. Keep the last known-good snapshot, log failed requests, and make the update process idempotent. Do not assume undocumented HTTP cache headers, response guarantees, a specific update frequency, or a full-download schedule.

## Preserve the facet visualization workflow

Using one graph to visualize a hierarchy or facet is a sound and practical workflow. The risk is not the existence of a single `aat_hierarchy.ttl`; it is losing the distinction between Getty data and project-authored data when refreshing that file.

An incremental structure that preserves current consumers could be:

```text
Ontology/
  aat_getty_subset.ttl          # selected Getty-derived records; refreshed, not hand-edited
  aat_local_extensions.ttl      # project-owned additions and mappings; curator-maintained
  aat_hierarchy.ttl             # merged/selected graph used by existing queries and visualizations
```

The generated or merged graph can remain the input for facet-specific visualizations. If a visualization needs just one branch, build a query or small extraction step that starts from a chosen Getty or local concept and follows the project’s broader links. Keep the full selected hierarchy available as the source graph; do not make every visualization maintain its own divergent copy.

If introducing a generation step is not worthwhile yet, keep the current file as the maintained combined graph and use clear source comments, stable IDs, and a sync checklist. Split it only when automatic refresh or editing conflicts make the separation useful. Do not change file names or local identifiers in a way that breaks the existing visualization scripts without a migration plan.

## Staged adoption plan

### Stage 1: Clarify identity without changing the graph shape

- Document which `mdhn:aat...` nodes are proxies for Getty records and which are locally minted concepts.
- Add explicit reviewed SKOS mappings for proxies.
- Keep `aat_hierarchy.ttl`, `mdhn:hasAATBroader`, and current visualization inputs unchanged.
- Avoid minting additional Getty-shaped numeric IDs for new local concepts.

### Stage 2: Separate authored data from refreshable data

- Store Getty-derived subset data separately from the local extension layer.
- Preserve existing local labels, definitions, and relationships in the local layer.
- Continue to produce the same merged graph for current queries and visualization tools.

### Stage 3: Automate synchronization

- Add a repeatable Activity Stream consumer and record fetcher.
- Store the last processed activity/page, fetch date, source URI, and successful snapshot state.
- Test that a failed request does not delete or corrupt the last known-good subset.
- Generate a compact report of additions, changes, deletions, and unresolved mappings.

### Stage 4: Reconsider the namespace before broader publication

- Confirm whether `http://example.com/mdhn/` is deliberately a placeholder.
- If it is, plan a stable, project-controlled HTTPS namespace and URI migration.
- Preserve historical identifiers and add redirects or explicit mappings where possible; avoid asserting `owl:sameAs` unless identities are genuinely the same.

## Decisions at a glance

- **Use Getty's canonical AAT URI for an existing Getty concept.**
- **Use a project URI for a real local extension**, with language-tagged labels, a definition, evidence, status, and a reviewed broader/mapping relation.
- **Keep the local subset small and purposeful** rather than mirroring all of AAT.
- **Retain `aat_hierarchy.ttl` as the visualization-ready graph**; separating inputs is a safeguard, not a requirement to abandon the current workflow.
- **Synchronize incrementally through the Activity Stream and record API**, with periodic reconciliation and a last-known-good local snapshot.
- **Wait for the documented full downloads to become available** before making them the foundation of an automated bulk refresh.

## References

- [Getty Vocabularies API documentation](https://data.getty.edu/vocabularies/docs/)
- [Getty Vocabularies revision history](https://data.getty.edu/vocabularies/docs/revision/)
- [Getty Vocabularies SPARQL interface](https://data.getty.edu/vocab/sparql-ui)
- [Getty Vocabularies Activity Stream](https://data.getty.edu/vocab/activity-stream)
- [Getty Vocabularies: Persian rugs (AAT 300451764)](https://vocab.getty.edu/aat/300451764.json)
- [W3C SKOS Reference](https://www.w3.org/TR/skos-reference/)
- [W3C PROV-O](https://www.w3.org/TR/prov-o/)
