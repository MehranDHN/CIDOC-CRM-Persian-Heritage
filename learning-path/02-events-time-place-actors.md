# 02 – Events, Time, Place, and Actors

**Audience**: Scholars and students who have read [01 – Object-Oriented and Event-Based Foundations](01-object-oriented-and-event-based.md) and want a clear picture of the four pillars the CIDOC CRM uses to describe cultural history.

CRM class and property names in this path link to the [CIDOC CRM periodic table](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E1). Open any `E` or `P` code there for the official scope note, quantification, and first-order logic.

An **event** represents a change of state in cultural, social, or physical phenomena happening within a specific space and time. That sentence already names three of the four pillars: the change ([`E5 Event`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E5)), the space ([`E53 Place`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E53)), and the time ([`E52 Time-Span`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E52)). The fourth pillar is **who** brought the change about or took part in it ([`E39 Actor`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E39)).

The CIDOC CRM is built so that a historical claim can be asked four questions:

| Question | Pillar | Typical CRM class |
|---|---|---|
| What happened? | **Event** | [`E5 Event`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E5), often [`E7 Activity`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7) |
| When? | **Time** | [`E52 Time-Span`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E52) |
| Where? | **Place** | [`E53 Place`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E53) |
| Who? | **Actor** | [`E39 Actor`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E39), often [`E21 Person`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E21) |

The persistent object from chapter 01 (a manuscript, a mosque, a photograph, a person) stays in the graph. Events, time-spans, places, and actors are the nodes that *situate* it.

The [Sven Hedin case study](../examples/sven-hedin/README.md) is the running example for people and events: three Central Asian expeditions, year bounds rather than exact days, Tabas as a place, Hedin as actor. The [TÜYEK seal case study](../examples/tuyek-seals/README.md) adds a different question: how a physical page can bear a seal impression while a catalogue record and IIIF images describe or show it. The [Aitchison Album](../examples/aitchison-album/README.md) and [Iran 1947 correspondence](../examples/iran-1947-correspondence/README.md) case studies show how the same Time/Place/Actor claims can remain precise while most page-level statements remain unknown or await human review.

```mermaid
flowchart TB
    Exp["E7 Third Central Asian expedition"]
    Hedin["E21 Sven Hedin"]
    Ts["E52 Time-Span<br/>1905–1909 outer bounds"]
    Tabas["E53 Tabas"]
    Photo["E84 Photograph 1026.0272"]
    Prod["E12 Photographic production"]
    Exp -->|"P14 carried out by"| Hedin
    Exp -->|"P4 has time-span"| Ts
    Prod -->|"P14 carried out by"| Hedin
    Prod -->|"P7 took place at"| Tabas
    Prod -->|"P108 has produced"| Photo
```

---

## 1. Events

An **event** represents a change of state in cultural, social, or physical phenomena happening within a specific space and time. In the CRM that change is a first-class node: [`E5 Event`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E5) sits under [`E4 Period`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E4), which sits under [`E2 Temporal Entity`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E2). Intentional human action is [`E7 Activity`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7).

A Hedin expedition is a cultural and social change of state (travel, survey, photography) in Inner Asia during a bounded interval. The production of plate `1026.0272` is a physical change of state (a photograph comes into being) at Tabas in late February–early March 1906. Both are events; they share actor and region, and they remain distinct nodes.

| Class | Role | Example in this repository |
|---|---|---|
| [`E7 Activity`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7) | Intentional action | Hedin’s three Central Asian expeditions; the 1916 Middle East journey |
| [`E12 Production`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E12) | Making a physical thing | Taking photograph `1026.0272`; making a Shahnameh codex |
| [`E11 Modification`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E11) | Changing an existing thing | Enlargement of a mosque; later illumination of a manuscript |
| [`E65 Creation`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E65) | Creating conceptual content | Creation of the work *Through Asia* |
| [`E67 Birth`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E67) / [`E69 Death`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E69) | Life events | Hedin’s birth 1865, death 1952 |
| [`E9 Move`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E9) | Change of location of a physical object | A future KML leg from Tehran to Tabas (documented in the case study; not yet in the Turtle) |
| [`E13 Attribute Assignment`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E13) | Someone assigning a value in a source | A register entry describing a photograph |

### How the CRM treats events

- **One event, many links.** An expedition can have an actor, a time-span, a type (`expedition` / `journey` via [`P2 has type`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P2)), and contained activities.
- **Containment.** A larger period or activity may comprise smaller ones with [`P9 consists of`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P9) (domain [`E4 Period`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E4)). The Hedin Turtle currently uses [`P5 consists of`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P5) to nest the 1906 Persia segment in the third expedition; [`P9`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P9) is the property the specification gives for composing periods and activities.
- **Keep kinds of happening distinct.** The expedition ([`E7`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7)), a photographic production ([`E12`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E12)), and a possible future move ([`E9`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E9)) are different events even when they share actor and year.
- **Documents describe events; they are not the events.** A KML file or a Carlotta record is an [`E31 Document`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E31) that [`P70 documents`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P70) the activity.

A catalogue sentence such as “photograph taken in Tabas, 1906, by Hedin” is already four CRM nodes: production event, time-span, place, actor — plus the photograph as the thing produced ([`P108 has produced`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P108)).

### Tracing change of state: endurants and perdurants

The event definition talks about a **change of state** in phenomena. CRM literature names two kinds of phenomenon, using terms from the philosophy of time:

| Kind | Everyday sense | CRM home | How it occupies time |
|---|---|---|---|
| **Endurant** (continuant) | A thing that *is* | [`E77 Persistent Item`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E77) | Present as a whole at each moment of its life: Hedin, a glass plate, a mosque, a work |
| **Perdurant** (occurrent) | A thing that *happens* | [`E2 Temporal Entity`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E2) | Unfolds; only a phase exists at an instant: a birth, an expedition, a photographic production, a restoration |

[`E53 Place`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E53) and [`E52 Time-Span`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E52) are the space and time *in which* those phenomena sit. They are the “specific space and time” of the event definition.

The CRM traces change of state **on the endurant by recording perdurants that affect it**. The person or object keeps one identity. Each change is another event (or condition) linked to that identity.

```mermaid
flowchart TB
    Hedin["Endurant<br/>E21 / E77 Sven Hedin"]
    Birth["Perdurant E67 Birth"]
    Exp["Perdurant E7 Expedition"]
    Death["Perdurant E69 Death"]
    Plate["Endurant<br/>E84 / E77 Photograph 1026.0272"]
    Prod["Perdurant E12 Production"]
    Mosque["Endurant<br/>E24 / E77 Mosque"]
    Built["Perdurant E12 Production"]
    Restored["Perdurant E11 Modification"]
    Birth -->|"P98 brought into life"| Hedin
    Exp -->|"P14 carried out by"| Hedin
    Death -->|"P100 was death of"| Hedin
    Prod -->|"P108 has produced"| Plate
    Prod -->|"P14 carried out by"| Hedin
    Built -->|"P108 has produced"| Mosque
    Restored -->|"P31 has modified"| Mosque
```

Typical traces:

| Change of state | Perdurant | Endurant it marks |
|---|---|---|
| Coming into being | [`E67 Birth`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E67), [`E12 Production`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E12), [`E65 Creation`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E65), [`E63 Beginning of Existence`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E63) | Person, photograph, work, building |
| Change while existing | [`E11 Modification`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E11), [`E9 Move`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E9), [`E7 Activity`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7) | Same mosque, same plate, same Hedin |
| Condition over an interval | [`E3 Condition State`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E3) via [`P44 has condition`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P44) | A ruin phase of a caravanserai; “in use” vs “abandoned” |
| Leaving existence | [`E69 Death`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E69), [`E6 Destruction`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E6) | Person, demolished structure |

Hedin is one endurant. Birth, the three Central Asian expeditions, the 1916 journey, and death are perdurants on that same person. Plate `1026.0272` is another endurant; its production is the perdurant that brought it into being. A chain of [`E9 Move`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E9) perdurants keeps every change of location as history on that one Hedin node.

To reconstruct an endurant’s life, query the perdurants attached to it ([`P14`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14), [`P108`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P108), [`P31`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P31), [`P98`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P98), [`P25`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P25), [`P44`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P44)). That walk is how the graph “traces” change of state.

---

## 2. Time

Time in the CRM is an [`E52 Time-Span`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E52) node, linked from a temporal entity by [`P4 has time-span`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P4). Dates are not written directly on the expedition or the person.

[`P4`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P4) is many to one, necessary, dependent `(1,1:1,n)`: **each event has exactly one time-span**. Several events may share one span when the sources justify it.

### Outer bounds and inner bounds

The CRM separates *possible* extent from *definite* occupancy:

| Property | Meaning | Hedin use |
|---|---|---|
| [`P82a begin of the begin`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P82a) | Earliest possible start | `1905-01-01` on the third expedition |
| [`P82b end of the end`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P82b) | Latest possible end | `1909-12-31` on the same span |
| [`P81a end of the begin`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P81a) | Latest possible start (inner bound) | Use when a source proves the event had begun by a date |
| [`P81b begin of the end`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P81b) | Earliest possible end (inner bound) | Use when a source proves the event was still going on a date |
| [`P82 at some time within`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P82) | A looser “sometime in this interval” | Alternative when only a fuzzy interval is known |

The case study’s expedition year bounds are **outer** intervals ([`P82a`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P82a) / [`P82b`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P82b)): they express the full possible year, not the day Hedin left Stockholm. Tabas plates that Carlotta dates 1906-02-27 to 1906-03-07 can use a tighter span on the *production* event, still distinct from the expedition’s five-year outer span.

### How the CRM treats time

- The time-span is **not** the event. “1899–1902” is an [`E52`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E52); the expedition is an [`E7`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7).
- Calendar values are literals (often `xsd:date`) on the span. They are [`E61 Time Primitive`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E61) in the specification.
- Uncertain cataloguing belongs in wider outer bounds, not in a second competing [`P4`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P4) on the same event.
- Birth and death each have their own span. Hedin’s life years are not copied onto every expedition.

```turtle
@prefix crm: <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix ex: <https://example.org/cidoc_crm_persian_heritage/entity/sven_hedin/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

ex:central_asia_expedition_2 a crm:E7_Activity ;
    crm:P4_has_time-span ex:central_asia_expedition_2_timespan .

ex:central_asia_expedition_2_timespan a crm:E52_Time-Span ;
    crm:P82a_begin_of_the_begin "1899-01-01"^^xsd:date ;
    crm:P82b_end_of_the_end "1902-12-31"^^xsd:date .
```

---

## 3. Place

A **place** is an [`E53 Place`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E53): a portion of space with a stable identity. A place name string in a catalogue is not yet a place node.

| Property | From → to | Use |
|---|---|---|
| [`P7 took place at`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P7) | Event → Place | Where an activity, production, or period unfolded (a city, a region, a corridor) |
| [`P26 moved to`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P26) / [`P27 moved from`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P27) | [`E9 Move`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E9) → Place | Start and end of a displacement only |
| [`P89 falls within`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P89) | Place → Place | Tabas falls within South Khorasan / Iran |
| [`P53 has former or current location`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P53) | Physical thing → Place | Where an object is or was, without saying how it got there |
| [`P138 represents`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P138) | [`E36 Visual Item`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E36) → Place | The photograph *shows* Tabas |

[`P7`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P7) on a move describes the **trajectory or larger area**. [`P27`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P27) / [`P26`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P26) name the endpoints. The case-study KML sample uses that split.

### How the CRM treats place

- **One real-world location may be several nodes** when sources disagree or measure different things. The Hedin graph keeps Tabas as a TGN-aligned city, a Carlotta photographic reference point, and a drawing reference point, rather than collapsing the coordinates.
- **Authority alignment** uses `skos:exactMatch` (TGN, LOC) on the place. Getty TGN is the usual vocabulary for [`P7`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P7).
- **Coordinates** (`geo:lat` / `geo:long`) sit on the place. They do not replace the place identity.
- A candidate site (Rabat-gur / Robat-e Shur) may remain unlinked until the identification is sourced.

---

## 4. Actors

An **actor** is someone (or a group) who can intend and carry out actions: [`E39 Actor`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E39). A historical individual is [`E21 Person`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E21). A workshop, court, or museum is often [`E74 Group`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E74).

[`E21 Person`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E21) is also a biological object, so the same Hedin node can be the **actor** of an expedition and the **physical object** moved on an [`E9`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E9) ([`P25 moved`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P25)).

| Property | Meaning | Example |
|---|---|---|
| [`P14 carried out by`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14) | The actor who performed the activity | Hedin carried out the 1899–1902 expedition and each photographic production |
| [`P11 had participant`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P11) | Broader participation, including passive presence | A caravan member present on a journey |
| [`P12 occurred in the presence of`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P12) | Something was there when the event happened | A camera, a manuscript, a building |
| [`P98 brought into life`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P98) | Birth → person | Hedin’s unique birth |
| [`P100 was death of`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P100) | Death → person | Hedin’s unique death |

[`P14`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14) is many to many `(0,n:0,n)`: one activity may have several actors; one person may carry out many activities. Optional [`P14.1 in the role of`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14.1) can type the role (photographer, explorer, patron) without minting a second person.

### How the CRM treats actors

- The person is **persistent**. Expeditions point at Hedin; they do not duplicate him.
- **Identity** is aligned with Wikidata or ULAN (`skos:exactMatch`), not by repeating the name string on every event.
- A group (royal workshop, museum) is a different actor from any one member.
- Birth and death are events that *happen to* the person; they are not properties of the person node.

---

## 5. The four pillars together

Read a Hedin catalogue line with all four:

> Photograph 1026.0272, Tabas, 27 February–7 March 1906, Sven Hedin.

| Pillar | Node | Property |
|---|---|---|
| Event | [`E12 Production`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E12) of that plate | [`P108 has produced`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P108) the [`E84`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E84) carrier |
| Time | [`E52 Time-Span`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E52) 1906-02-27 – 1906-03-07 | [`P4 has time-span`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P4) |
| Place | [`E53 Place`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E53) Tabas (TGN `8904423`) | [`P7 took place at`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P7) |
| Actor | [`E21 Person`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E21) Sven Hedin (`Q154759`) | [`P14 carried out by`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14) |

The third Central Asian expedition remains a separate [`E7`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E7) with its own five-year outer span. The photograph’s production is a field activity, not a substitute for the expedition.

When you catalogue a Persian object, name the **endurant** first, then the **perdurants** that change its state, then fill Time, Place, and Actor on those events, then AAT, Iconclass, or IIIF. Chapter 01’s cardinality rules still apply: one time-span per event, one birth per person, many activities per actor, many [`P7`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P7) places only when the event really unfolded in several places.

### Next steps

- Continue to **03 – Core Persian Examples**, where these pillars are applied to a manuscript, a building, a person, and an iconographic subject.
- Or open the [Sven Hedin case study](../examples/sven-hedin/README.md) and follow one expedition through actor, time-span, and (still cautious) place.
- Compare the [Iran 1947 correspondence case study](../examples/iran-1947-correspondence/README.md) for separate dispatch, receipt, and source-reported events with their own time-spans and participants.

### Further reading

- [CIDOC CRM periodic table](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E5) — start at [`E5 Event`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E5); compare [`E77 Persistent Item`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E77) and [`E2 Temporal Entity`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=E2)
- Official CRM site: https://cidoc-crm.org/ — scope notes for [`P4`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P4), [`P7`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P7), [`P14`](https://remogrillo.github.io/cidoc-crm_periodic_table/?code=P14)
