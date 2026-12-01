# TÜYEK seal CRM projection

*Generated 2026-12-01 10:13 UTC.*

## TÜYEK seal catalogue

Source IIIF Collection: [https://muhur.yek.gov.tr/iiif/koleksiyon/muhurler.json](https://muhur.yek.gov.tr/iiif/koleksiyon/muhurler.json).

This report is generated from 40 selected catalogue records in the TÜYEK Turtle graph. It includes the record categories and citations, modeled manuscript and folio, candidate seal impression, inscription, and available IIIF links. The graph remains the source of truth; this report does not add or infer catalogue data.

The seal impression is modeled as a candidate physical feature on a manuscript folio, based on the source record and separate page/seal images. This interpretation remains provisional and should be confirmed by cataloguers.

## SPARQL projection queries

These queries select the structured data for the report from the same Turtle graph.
The report generator then formats their results as this catalogue view.

| Step | Query | What it selects |
|---:|---|---|
| 1 | `01-records.rq` | Record metadata. Select each record, category, dates, source JSON, publisher, and citation. |
| 2 | `02-documented-entities.rq` | Documented CRM entities. Select actors, manuscripts, folios, candidate impressions, inscriptions, places, and dimensions. |
| 3 | `03-inscriptions.rq` | Inscription text. Select source transcription, transliteration, and translation. |
| 4 | `04-iiif-canvases.rq` | IIIF canvases. Select the source Manifest and the page/seal Canvases with the objects they depict. |
| 5 | IIIF Presentation Manifest | Resolve each Canvas to its image service for previews. |
| 6 | Markdown rendering | Combine the query results, citations, and image links into record entries. |

### Query texts

#### Step 1. Record metadata

Select each record, category, dates, source JSON, publisher, and citation.

File: [`queries/tuyek-seals-report/01-records.rq`](../../queries/tuyek-seals-report/01-records.rq)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT
  ?record ?identifier ?recordLabel ?categoryLabel ?date ?source
  ?citation ?publisher ?publisherLabel
WHERE {
  ?record a crm:E31_Document ;
          dcterms:identifier ?identifier ;
          rdfs:label ?recordLabel ;
          crm:P2_has_type ?category ;
          dcterms:source ?source .
  ?category rdfs:label ?categoryLabel .
  OPTIONAL { ?record dcterms:date ?date . }
  OPTIONAL { ?record dcterms:bibliographicCitation ?citation . }
  OPTIONAL {
    ?record dcterms:publisher ?publisher .
    OPTIONAL { ?publisher rdfs:label ?publisherLabel . }
  }
  FILTER(LANG(?recordLabel) = "en" || LANG(?recordLabel) = "")
  FILTER(LANG(?categoryLabel) = "en" || LANG(?categoryLabel) = "")
  FILTER(STRSTARTS(STR(?record), "https://example.org/cidoc_crm_persian_heritage/entity/tuyek_seals/record_yekmu"))
}
ORDER BY ?identifier
```

#### Step 2. Documented CRM entities

Select actors, manuscripts, folios, candidate impressions, inscriptions, places, and dimensions.

File: [`queries/tuyek-seals-report/02-documented-entities.rq`](../../queries/tuyek-seals-report/02-documented-entities.rq)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX dcterms: <http://purl.org/dc/terms/>

SELECT DISTINCT ?record ?identifier ?entity ?entityType
WHERE {
  ?record a crm:E31_Document ;
          dcterms:identifier ?identifier ;
          crm:P70_documents ?entity .
  ?entity a ?entityType .
  VALUES ?entityType {
    crm:E22_Human-Made_Object
    crm:E26_Physical_Feature
    crm:E34_Inscription
    crm:E39_Actor
    crm:E53_Place
    crm:E54_Dimension
  }
  FILTER(STRSTARTS(STR(?record), "https://example.org/cidoc_crm_persian_heritage/entity/tuyek_seals/record_yekmu"))
}
ORDER BY ?identifier ?entityType ?entity
```

#### Step 3. Inscription text

Select source transcription, transliteration, and translation.

File: [`queries/tuyek-seals-report/03-inscriptions.rq`](../../queries/tuyek-seals-report/03-inscriptions.rq)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX dcterms: <http://purl.org/dc/terms/>

SELECT DISTINCT
  ?record ?identifier ?inscription ?text ?transliteration ?translation
WHERE {
  ?record a crm:E31_Document ;
          dcterms:identifier ?identifier ;
          crm:P70_documents ?inscription .
  ?inscription a crm:E34_Inscription .
  OPTIONAL { ?inscription crm:P190_has_symbolic_content ?text . }
  OPTIONAL { ?inscription dcterms:alternative ?transliteration . }
  OPTIONAL { ?inscription dcterms:description ?translation . }
  FILTER(STRSTARTS(STR(?record), "https://example.org/cidoc_crm_persian_heritage/entity/tuyek_seals/record_yekmu"))
}
ORDER BY ?identifier
```

#### Step 4. IIIF canvases

Select the source Manifest and the page/seal Canvases with the objects they depict.

File: [`queries/tuyek-seals-report/04-iiif-canvases.rq`](../../queries/tuyek-seals-report/04-iiif-canvases.rq)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX crmdig: <http://www.cidoc-crm.org/cidoc-crm/CRMdig/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT
  ?record ?identifier ?manifestURL ?canvasURL ?targetType
WHERE {
  ?record a crm:E31_Document ;
          dcterms:identifier ?identifier ;
          rdfs:seeAlso ?manifest .
  ?manifest a crmdig:D1_Digital_Object ;
            dcterms:source ?manifestURL ;
            dcterms:hasPart ?canvas .
  ?canvas dcterms:source ?canvasURL ;
          crm:P67_refers_to ?target .
  ?target a ?targetType .
  VALUES ?targetType {
    crm:E22_Human-Made_Object
    crm:E26_Physical_Feature
  }
  FILTER(STRSTARTS(STR(?record), "https://example.org/cidoc_crm_persian_heritage/entity/tuyek_seals/record_yekmu"))
  FILTER(STRSTARTS(STR(?manifestURL), "https://muhur.yek.gov.tr/iiif/muhur/"))
}
ORDER BY ?identifier ?targetType
```

## Image previews

Previews are read from each IIIF Presentation Manifest's Image API service. Click an image to open its full-size source.
The source Manifest states the InC-NC/1.0 rights statement for images. Follow TÜYEK's terms of use; metadata licensing does not grant image reuse.

## Record overview

| Record | Category | Owner / institution | Date | Manuscript and folio |
|---|---|---|---|---|
| [yekmu0001](https://muhur.yek.gov.tr/muhur/yekmu0001.json) | Endowment seal record | Nurbânu Sultan’ın Vakıf Kâtibi Seyyid Mehmed Efendi | 1100 AH; 1689 CE | Manuscript source: Hacı Selim Ağa Ktp., Nurbanu Sultan, 00057; Folio 1a of 00057, Hacı Selim Ağa Ktp. |
| [yekmu0002](https://muhur.yek.gov.tr/muhur/yekmu0002.json) | Endowment seal record | Seyyid Şeyh Osman el-Celvetî | 1138 AH; 1726 CE | Manuscript source: Hacı Selim Ağa Ktp., Nurbanu Sultan, 00080; Folio 20a of 00080, Hacı Selim Ağa Ktp. |
| [yekmu0041](https://muhur.yek.gov.tr/muhur/yekmu0041.json) | Library seal record | Hüdâyî Kütüphanesi | 1334 AH; 1916 CE | Manuscript source: Hacı Selim Ağa Ktp., Hüdai Efendi, 00873; Folio 5 of 00873, Hacı Selim Ağa Ktp. |
| [yekmu0060](https://muhur.yek.gov.tr/muhur/yekmu0060.json) | Individual seal record | İlhâmî, Sultan III. Selim | 1203 AH; 1789 CE | Manuscript source: Süleymaniye Ktp., Mihrişah Sultan, 00391; Folio 1a of 00391, Süleymaniye Ktp. |
| [yekmu0061](https://muhur.yek.gov.tr/muhur/yekmu0061.json) | Ownership seal record | Adlî, Sultan II. Mahmûd | 1247 AH; 1832 CE | Manuscript source: Süleymaniye Ktp., Tırnovalı, 01190; Folio 7 of 01190, Süleymaniye Ktp. |
| [yekmu0084](https://muhur.yek.gov.tr/muhur/yekmu0084.json) | Ownership seal record | Şeyhülislam Re’iszâde Âşir Efendi, Mustafa Âşir b. Mustafa er-Rûmî | 1161 AH; 1748 CE | Manuscript source: Süleymaniye Ktp., Aşir Efendi, 00011; Folio 1a of 00011, Süleymaniye Ktp. |
| [yekmu0120](https://muhur.yek.gov.tr/muhur/yekmu0120.json) | Endowment seal record | Âtıf Efendi, Âtıf Mustafa b. Mustafa el-İstanbulî | 1154 AH; 1741 CE | Manuscript source: Süleymaniye Ktp., Atıf Efendi, 00012; Folio 1a of 00012, Süleymaniye Ktp. |
| [yekmu0127](https://muhur.yek.gov.tr/muhur/yekmu0127.json) | Endowment seal record | Abdurrahman b. Ahmed Emin es-Sirozî | 1237 AH; 1822 CE | Manuscript source: Süleymaniye Ktp., Serez, 03624; Folio 1a of 03624, Süleymaniye Ktp. |
| [yekmu0149](https://muhur.yek.gov.tr/muhur/yekmu0149.json) | Individual seal record | Şeyhülislam Re’iszâde Âşir Efendi, Mustafa Âşir b. Mustafa er-Rûmî | 1163 AH; 1750 CE | Manuscript source: Süleymaniye Ktp., Aşir Efendi, 00059; Folio 1a of 00059, Süleymaniye Ktp. |
| [yekmu0164](https://muhur.yek.gov.tr/muhur/yekmu0164.json) | Individual seal record | Sahaflar Şeyhizâde Es‘ad Efendi, Mehmed Es‘ad b. Ahmed el-Arabkirî | 1203 AH; 1789 CE | Manuscript source: Süleymaniye Ktp., Esad Efendi, 02337; Folio 1a of 02337, Süleymaniye Ktp. |
| [yekmu0166](https://muhur.yek.gov.tr/muhur/yekmu0166.json) | Ownership seal record | Hüseyin b. Mustafa | 1086 AH; 1676 CE | Manuscript source: Köprülü Ktp., Fazıl Ahmed Paşa, 00507; Folio 1a of 00507, Köprülü Ktp. |
| [yekmu0194](https://muhur.yek.gov.tr/muhur/yekmu0194.json) | Ownership seal record | Harîrîzâde, Mehmed Kemâleddin b. Abdurrahman el-Harîrî el-İstanbulî | 1288 AH; 1872 CE | Manuscript source: Süleymaniye Ktp., Hasan Hüsnü Paşa, 00706; Folio 1a of 00706, Süleymaniye Ktp. |
| [yekmu0331](https://muhur.yek.gov.tr/muhur/yekmu0331.json) | Correction seal record |  | 1230 AH; 1815 CE | Manuscript source: Süleymaniye Ktp., Esad Efendi, 03712; Folio 1a of 03712, Süleymaniye Ktp. |
| [yekmu0344](https://muhur.yek.gov.tr/muhur/yekmu0344.json) | Endowment seal record | Şeyhülislam Feyzullah Efendi, Muhammed b. Muhammed b. Ahmed el-Erzurûmî | 1112 AH; 1700 CE | Manuscript source: Millet Ktp., Feyzullah Efendi, 00113; Folio 1a of 00113, Millet Ktp. |
| [yekmu0363](https://muhur.yek.gov.tr/muhur/yekmu0363.json) | Institution seal record | Ma‘ârif-i Umûmiyye Nezâreti Kütüphaneler Sermüfettişliği | 1226 AH; 1811 CE | Manuscript source: Süleymaniye Ktp., Yazma Bağışlar, 02182; Folio 375b of 02182, Süleymaniye Ktp. |
| [yekmu0395](https://muhur.yek.gov.tr/muhur/yekmu0395.json) | Printing-house seal record | Matbaa-i Behiyye-i Mısriyye | 1304 AH; 1886 CE | Manuscript source: Süleymaniye Ktp., Abdulgani Ağa, 00251; Folio 494 of 00251, Süleymaniye Ktp. |
| [yekmu0412](https://muhur.yek.gov.tr/muhur/yekmu0412.json) | Printing-house seal record | Mekteb-i Harbiyye-i Şâhâne Matbaası | 1278 AH; 1861 CE | Manuscript source: Süleymaniye Ktp., Kadızade Burhaneddin Efendi, 00113; Folio 1 of 00113, Süleymaniye Ktp. |
| [yekmu0513](https://muhur.yek.gov.tr/muhur/yekmu0513.json) | Individual seal record | Ziyâî, Yusuf b. Habîb | 1114 AH; 1702 CE | Manuscript source: Süleymaniye Ktp., Ayasofya, 04434; Folio Ia of 04434, Süleymaniye Ktp. |
| [yekmu0610](https://muhur.yek.gov.tr/muhur/yekmu0610.json) | Individual seal record | İffetî, Hâfız Mustafa b. Mehmed b. Abdulkerim Sâmî el-İstanbulî | 1118 AH; 1706 CE | Manuscript source: Süleymaniye Ktp., Esad Efendi, 00217; Folio Ia of 00217, Süleymaniye Ktp. |
| [yekmu0708](https://muhur.yek.gov.tr/muhur/yekmu0708.json) | Endowment seal record | Şeyhülislam Ahmed Ârif Hikmetullah b. İsmetullah el-Hüseynî | 1266 AH; 1850 CE | Manuscript source: Beyazıt Ktp., Veliyyüddin Efendi, 3366; Folio 1a of 3366, Beyazıt Ktp. |
| [yekmu0745](https://muhur.yek.gov.tr/muhur/yekmu0745.json) | Endowment seal record | Esrâr Dede, Mehmed b. Ahmed Bîzebân el-Galatavî | 1211 AH; 1797 CE | Manuscript source: Süleymaniye Ktp., Halet Efendi Eki, 00037; Folio 2a of 00037, Süleymaniye Ktp. |
| [yekmu0812](https://muhur.yek.gov.tr/muhur/yekmu0812.json) | Institution seal record |  | 1271 AH; 1854 CE | Manuscript source: İÜ Nadir Eserler Ktp., Arapça Yazmalar, 30; Folio 1a of 30, İÜ Nadir Eserler Ktp. |
| [yekmu0828](https://muhur.yek.gov.tr/muhur/yekmu0828.json) | Individual seal record | Bâyezid Dersiâmlarından Gelibolulu Mehmed Murad | 1311 AH; 1893 CE | Manuscript source: İÜ Nadir Eserler Ktp., Arapça Yazmalar, 77; Folio s. 33 of 77, İÜ Nadir Eserler Ktp. |
| [yekmu1184](https://muhur.yek.gov.tr/muhur/yekmu1184.json) | Individual seal record | Kasımpaşa Medresesi Müderrisi Abdurrahîm | 1119 AH; 1707 CE | Manuscript source: İÜ Nadir Eserler Ktp., Arapça Yazmalar, 603; Folio IIIa of 603, İÜ Nadir Eserler Ktp. |
| [yekmu1249](https://muhur.yek.gov.tr/muhur/yekmu1249.json) | Individual seal record | Ebûbekir Ağazâde Mehmed Emin | 1207 AH; 1792 CE | Manuscript source: İÜ Nadir Eserler Ktp., Arapça Yazmalar, 810; Folio 1a of 810, İÜ Nadir Eserler Ktp. |
| [yekmu1281](https://muhur.yek.gov.tr/muhur/yekmu1281.json) | Individual seal record | Ahmed b. el-Merhûm Seyyid Emin el-Hüseynî el-Aclanî | 1310 AH; 1892 CE | Manuscript source: İÜ Nadir Eserler Ktp., Arapça Yazmalar, 2858; Folio s. 175 of 2858, İÜ Nadir Eserler Ktp. |
| [yekmu1363](https://muhur.yek.gov.tr/muhur/yekmu1363.json) | Individual seal record | Abdünnâfi‘ Mâhir Efendi | 1309 AH; 1891 CE | Manuscript source: Milli Ktp., Ankara Adnan Ötüken İl Halk Kütüphanesi, 06 Hk 1303; Folio 1a of 06 Hk 1303, Milli Ktp. |
| [yekmu1405](https://muhur.yek.gov.tr/muhur/yekmu1405.json) | Library seal record | Orhan Gâzî Câmii Kütübhânesi | 1301 AH; 1883 CE | Manuscript source: Bursa İnebey Ktp., Orhan, 6; Folio 1a of 6, Bursa İnebey Ktp. |
| [yekmu1503](https://muhur.yek.gov.tr/muhur/yekmu1503.json) | Endowment seal record | Siroz Müftüsü Mehmed Hilmi | 1279 AH; 1862 CE | Manuscript source: Süleymaniye Ktp., Yazma Bağışlar, 06916; Folio 1a of 06916, Süleymaniye Ktp. |
| [yekmu1637](https://muhur.yek.gov.tr/muhur/yekmu1637.json) | Individual seal record | İsmâ‘il Fennî Ertuğrul |  | Manuscript source: Beyazıt Ktp., Umumi, 30048; Folio 1a of 30048, Beyazıt Ktp. |
| [yekmu1661](https://muhur.yek.gov.tr/muhur/yekmu1661.json) | Inspection seal record |  | 1343 AH; 1925 CE | Manuscript source: Beyazıt Ktp., Veliyyüddin Efendi, 4219; Folio s. 1 of 4219, Beyazıt Ktp. |
| [yekmu1677](https://muhur.yek.gov.tr/muhur/yekmu1677.json) | Individual seal record | Şeyhülislam Veliyyüddin Efendi, Veliyyüddin b. Mustafa b. Hüseyin el-İstanbulî | 1145 AH; 1732 CE | Manuscript source: Beyazıt Ktp., Veliyyüddin Efendi, 3288; Folio 1a of 3288, Beyazıt Ktp. |
| [yekmu1904](https://muhur.yek.gov.tr/muhur/yekmu1904.json) | Individual seal record | Şeyh Mehmed | 1004 AH; 1595 CE | Manuscript source: Süleymaniye Ktp., Trabzon, 00238; Folio 1a of 00238, Süleymaniye Ktp. |
| [yekmu2020](https://muhur.yek.gov.tr/muhur/yekmu2020.json) | Individual seal record | Taşköprîzâde Kemâleddin Efendi | 1005 AH; 1596 CE | Manuscript source: Beyazıt Ktp., Veliyyüddin Efendi, 508; Folio 1a of 508, Beyazıt Ktp. |
| [yekmu2094](https://muhur.yek.gov.tr/muhur/yekmu2094.json) | Individual seal record | Şeyhülislam Veliyyüddin Efendi, Veliyyüddin b. Mustafa b. Hüseyin el-İstanbulî | 1137 AH; 1724 CE | Manuscript source: Beyazıt Ktp., Veliyyüddin Efendi, 2100; Folio 1a of 2100, Beyazıt Ktp. |
| [yekmu2232](https://muhur.yek.gov.tr/muhur/yekmu2232.json) | Inspection seal record |  | 1300 AH; 1882 CE | Manuscript source: Beyazıt Ktp., Umumi, 2576; Folio 1a of 2576, Beyazıt Ktp. |
| [yekmu2648](https://muhur.yek.gov.tr/muhur/yekmu2648.json) | Individual seal record | Hasan b. Mustafa | 1005 AH; 1596 CE | Manuscript source: Süleymaniye Ktp., Fatih, 02255; Folio 1a of 02255, Süleymaniye Ktp. |
| [yekmu3267](https://muhur.yek.gov.tr/muhur/yekmu3267.json) | Individual seal record | Serbestzâde, Ahmed Hamdi Serbest | 1306 AH; 1888 CE | Manuscript source: Süleymaniye Ktp., Yazma Bağışlar, 08699; Folio 1a of 08699, Süleymaniye Ktp. |
| [yekmu3289](https://muhur.yek.gov.tr/muhur/yekmu3289.json) | Institution seal record | Hacı Selim Ağa Kütüphanesi |  | Manuscript source: Süleymaniye Ktp., Yazma Bağışlar, 00079; Folio 1a of 00079, Süleymaniye Ktp. |
| [yekmu3303](https://muhur.yek.gov.tr/muhur/yekmu3303.json) | Individual seal record | Dalzâde, Vahdet Osman b. Ahmed el-Varnevî | 1204 AH; 1789 CE | Manuscript source: Süleymaniye Ktp., Yazma Bağışlar, 00329; Folio 1a of 00329, Süleymaniye Ktp. |

## Record details

### `yekmu0001` — TÜYEK seal catalogue record yekmu0001

- **Owner / institution:** Nurbânu Sultan’ın Vakıf Kâtibi Seyyid Mehmed Efendi
- **Manuscript:** Manuscript source: Hacı Selim Ağa Ktp., Nurbanu Sultan, 00057
- **Folio:** Folio 1a of 00057, Hacı Selim Ağa Ktp.
- **Date:** 1100 AH; 1689 CE
- **Recorded place:** İstanbul; Üsküdar
- **Seal description:** leaf; panch; spiral; Seal; Circular; Intaglio
- **Dimensions:** 26.0 × 28.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Arabic
- **Inscription:** وقف المرحوم سيد محمد افندى كاتب أوقاف والده سلطان العتيق في أسكدار غفر له سنة ١١٠٠
- **Transliteration:** Vakafe’l-Merhûm Seyyid Mehmed Efendi Kâtibü Evkâfı Vâlide Sultan el-Atîk fî Üsküdar Ğufira lehû Sene 1100
- **Translation:** Atîk Vâlide Sultan’ın Evkâf Kâtibi merhûm Seyyid Mehmed Efendi Üsküdar’da 1100 senesinde vakfetti. O’na mağfiret edilsin.
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0001/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0001/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0001/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0001](https://muhur.yek.gov.tr/iiif/image/yekmu0001-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0001-seal/full/max/0/default.jpg) [![Page image for yekmu0001](https://muhur.yek.gov.tr/iiif/image/yekmu0001-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0001-page/full/max/0/default.jpg)
- **Publisher citation:** Vakıf mührü, Nurbânu Sultan’ın Vakıf Kâtibi Seyyid Mehmed Efendi, “Vakafe’l-Merhûm Seyyid Mehmed Efendi Kâtibü Evkâfı Vâlide Sultan el-Atîk fî Üsküdar Ğufira lehû”, 1100, Üsküdar. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0001. https://muhur.yek.gov.tr/muhur/yekmu0001 (Accessed: 30 November 2026)

### `yekmu0002` — TÜYEK seal catalogue record yekmu0002

- **Owner / institution:** Seyyid Şeyh Osman el-Celvetî
- **Manuscript:** Manuscript source: Hacı Selim Ağa Ktp., Nurbanu Sultan, 00080
- **Folio:** Folio 20a of 00080, Hacı Selim Ağa Ktp.
- **Date:** 1138 AH; 1726 CE
- **Recorded place:** Şeyh Osman Celvetî Zâviyesi
- **Seal description:** knot; leaf; panch; Seal; Oval; Intaglio; rounded oval
- **Dimensions:** 20.0 × 22.0 Millimetre
- **Script / style:** Arabic script; Muhaqqaq; Prose
- **Language:** Arabic
- **Inscription:** من الكتب الموقوفة لشيخ السيد عثمان الجلوتي قد وضعها في الزاوية التي بناها سنة ١١٣٨
- **Transliteration:** Mine’l-Kütübi’l-Mevkûfe li-Şeyh es-Seyyid Osman el-Celvetî kad Vaza‘ahâ fi’z-Zâviyetilletî Benâhâ Sene 1138
- **Translation:** Şeyh Seyyid Osman el-Celvetî’nin inşâ ettirdiği zâviyeye tevdî ettiği vakıf kitaplarındandır.
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0002/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0002/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0002/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0002](https://muhur.yek.gov.tr/iiif/image/yekmu0002-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0002-seal/full/max/0/default.jpg) [![Page image for yekmu0002](https://muhur.yek.gov.tr/iiif/image/yekmu0002-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0002-page/full/max/0/default.jpg)
- **Publisher citation:** Vakıf mührü, Seyyid Şeyh Osman el-Celvetî, “Mine’l-Kütübi’l-Mevkûfe li-Şeyh es-Seyyid Osman el-Celvetî kad Vaza‘ahâ fi’z-Zâviyetilletî Benâhâ”, 1138, Şeyh Osman Celvetî Zâviyesi. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0002. https://muhur.yek.gov.tr/muhur/yekmu0002 (Accessed: 30 November 2026)

### `yekmu0041` — TÜYEK seal catalogue record yekmu0041

- **Owner / institution:** Hüdâyî Kütüphanesi
- **Manuscript:** Manuscript source: Hacı Selim Ağa Ktp., Hüdai Efendi, 00873
- **Folio:** Folio 5 of 00873, Hacı Selim Ağa Ktp.
- **Date:** 1334 AH; 1916 CE
- **Seal description:** Seal; Oval; Relief
- **Dimensions:** 25.0 × 35.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Turkish
- **Inscription:** كتبخانه حضرت پير هدايي قدس سره العالي ١٣٣٤
- **Transliteration:** Kütübhâne-i Hazret-i Pir Hüdâyî Kuddise Sırruhu’l-Âlî 1334
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0041/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0041/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0041/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0041](https://muhur.yek.gov.tr/iiif/image/yekmu0041-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0041-seal/full/max/0/default.jpg) [![Page image for yekmu0041](https://muhur.yek.gov.tr/iiif/image/yekmu0041-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0041-page/full/max/0/default.jpg)
- **Publisher citation:** Kütüphane mührü, Hüdâyî Kütüphanesi, “Kütübhâne-i Hazret-i Pir Hüdâyî Kuddise Sırruhu’l-Âlî”, 1334. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0041. https://muhur.yek.gov.tr/muhur/yekmu0041 (Accessed: 30 November 2026)

### `yekmu0060` — TÜYEK seal catalogue record yekmu0060

- **Owner / institution:** İlhâmî, Sultan III. Selim
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Mihrişah Sultan, 00391
- **Folio:** Folio 1a of 00391, Süleymaniye Ktp.
- **Date:** 1203 AH; 1789 CE
- **Seal description:** leaf; panch; star; Seal; Rectengular; Intaglio
- **Dimensions:** 17.0 × 23.0 Millimetre
- **Script / style:** Arabic script; Tawqi (tughra); Naskhi script; Prose
- **Language:** Arabic
- **Inscription:** سليم خان بن مصطفى خان المظفر دائما توكلي على خالقي ١٢٠٣
- **Transliteration:** Selim Han b. Mustafa Han el-Muzaffer Dâ’imâ Tevekkülî alâ Hâlıkî 1203
- **Translation:** Her zaman muzaffer Selim Han b. Mustafa Han. Benim tevekkülüm Yaradanımadır.
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0060/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0060/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0060/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0060](https://muhur.yek.gov.tr/iiif/image/yekmu0060-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0060-seal/full/max/0/default.jpg) [![Page image for yekmu0060](https://muhur.yek.gov.tr/iiif/image/yekmu0060-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0060-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, İlhâmî, Sultan III. Selim, “Selim Han b. Mustafa Han el-Muzaffer Dâ’imâ Tevekkülî alâ Hâlıkî”, 1203. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0060. https://muhur.yek.gov.tr/muhur/yekmu0060 (Accessed: 30 November 2026)

### `yekmu0061` — TÜYEK seal catalogue record yekmu0061

- **Owner / institution:** Adlî, Sultan II. Mahmûd
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Tırnovalı, 01190
- **Folio:** Folio 7 of 01190, Süleymaniye Ktp.
- **Date:** 1247 AH; 1832 CE
- **Recorded place:** İstanbul; Beyoğlu; Hasköy
- **Seal description:** star; sunburst; Seal; Drop; Intaglio
- **Dimensions:** 54.0 × 49.0 Millimetre
- **Script / style:** Arabic script; Tawqi (tughra); Thuluth script; Prose
- **Language:** Arabic; Persian
- **Inscription:** محمود بن عبد الحميد خان المظفر دائما عدلي من كتب مهندس خانه همايون در خاصكوى ١٢٤٧
- **Transliteration:** Mahmûd b. Abdulhamid Han el-Muzaffer Dâ’imâ “Adlî” Min Kütübi Mühendishâne-i Hümâyun der Hasköy 1247
- **Translation:** Her zaman muzaffer Mahmûd b. Abdulhamid Han “Adlî”. Hasköy’de Mühendishâne-i Hümâyun kitaplarındandır.
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0061/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0061/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0061/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0061](https://muhur.yek.gov.tr/iiif/image/yekmu0061-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0061-seal/full/max/0/default.jpg) [![Page image for yekmu0061](https://muhur.yek.gov.tr/iiif/image/yekmu0061-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0061-page/full/max/0/default.jpg)
- **Publisher citation:** Temellük mührü, Adlî, Sultan II. Mahmûd, “Mahmûd b. Abdulhamid Han el-Muzaffer Dâ’imâ “Adlî” Min Kütübi Mühendishâne-i Hümâyun der Hasköy”, 1247, Hasköy. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0061. https://muhur.yek.gov.tr/muhur/yekmu0061 (Accessed: 30 November 2026)

### `yekmu0084` — TÜYEK seal catalogue record yekmu0084

- **Owner / institution:** Şeyhülislam Re’iszâde Âşir Efendi, Mustafa Âşir b. Mustafa er-Rûmî
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Aşir Efendi, 00011
- **Folio:** Folio 1a of 00011, Süleymaniye Ktp.
- **Date:** 1161 AH; 1748 CE
- **Seal description:** panch leaf; Seal; Oval; Intaglio; rounded oval
- **Dimensions:** 24.0 × 26.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Arabic
- **Inscription:** من كتب الفقير إلى الله القادر مصطفى العاشر بن مصطفى الرئيس الفاضل الباهر ١١٦١
- **Transliteration:** Min Kütübi’l-Fakîr ilallâhi’l-Kâdir Mustafa el-Âşir b. Mustafa er-Re’îs el-Fâzıl el-Bâhir 1161
- **Translation:** Reis, fâzıl, yüce Mustafa’nın oğlu, kadir olan Allah’a muhtaç Mustafa Âşir’in kitaplarındandır.
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0084/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0084/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0084/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0084](https://muhur.yek.gov.tr/iiif/image/yekmu0084-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0084-seal/full/max/0/default.jpg) [![Page image for yekmu0084](https://muhur.yek.gov.tr/iiif/image/yekmu0084-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0084-page/full/max/0/default.jpg)
- **Publisher citation:** Temellük mührü, Şeyhülislam Re’iszâde Âşir Efendi, Mustafa Âşir b. Mustafa er-Rûmî, “Min Kütübi’l-Fakîr ilallâhi’l-Kâdir Mustafa el-Âşir b. Mustafa er-Re’îs el-Fâzıl el-Bâhir”, 1161. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0084. https://muhur.yek.gov.tr/muhur/yekmu0084 (Accessed: 30 November 2026)

### `yekmu0120` — TÜYEK seal catalogue record yekmu0120

- **Owner / institution:** Âtıf Efendi, Âtıf Mustafa b. Mustafa el-İstanbulî
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Atıf Efendi, 00012
- **Folio:** Folio 1a of 00012, Süleymaniye Ktp.
- **Date:** 1154 AH; 1741 CE
- **Recorded place:** İstanbul; Fatih; Âtıf Efendi Kütüphanesi
- **Seal description:** leaf; panch; tulip; Seal; Circular; Intaglio
- **Dimensions:** 28.0 × 28.0 Millimetre
- **Script / style:** Arabic script; Thuluth script; Prose
- **Language:** Arabic
- **Inscription:** وقف هذا الكتاب الحاج مصطفی عاطف بشرط أن لا يخرج من خزانته ١١٥٤
- **Transliteration:** Vakafe hâza’l-Kitâb el-Hâcc Mustafa Âtıf bi-Şarti en lâ Yuhrace min Hızânetihî 1154
- **Translation:** Bu kitabı Hacı Mustafa Âtıf kütüphanesinden çıkarılmama şartı ile vakfetti.
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0120/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0120/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0120/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0120](https://muhur.yek.gov.tr/iiif/image/yekmu0120-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0120-seal/full/max/0/default.jpg) [![Page image for yekmu0120](https://muhur.yek.gov.tr/iiif/image/yekmu0120-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0120-page/full/max/0/default.jpg)
- **Publisher citation:** Vakıf mührü, Âtıf Efendi, Âtıf Mustafa b. Mustafa el-İstanbulî, “Vakafe hâza’l-Kitâb el-Hâcc Mustafa Âtıf bi-Şarti en lâ Yuhrace min Hızânetihî”, 1154, Âtıf Efendi Kütüphanesi. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0120. https://muhur.yek.gov.tr/muhur/yekmu0120 (Accessed: 30 November 2026)

### `yekmu0127` — TÜYEK seal catalogue record yekmu0127

- **Owner / institution:** Abdurrahman b. Ahmed Emin es-Sirozî
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Serez, 03624
- **Folio:** Folio 1a of 03624, Süleymaniye Ktp.
- **Date:** 1237 AH; 1822 CE
- **Recorded place:** Siroz (Serez); Siroz Kütüphanesi
- **Seal description:** leaf; octagonal star; panch; Seal; Almond; Intaglio
- **Dimensions:** 37.0 × 52.0 Millimetre
- **Script / style:** Arabic script; Thuluth script; Prose
- **Language:** Arabic
- **Inscription:** وقف هذا الكتاب السيد عبد الرحمن بن أحمد أمين السيروزي وشرط تصرفها لأعلم أولاده بطنا بعد بطن وأستعيذ بالله تعالی إن إنقرض العلم عنهم يوضع في كتبخانه سيروز ويطالع فيها وأجره عليه بفضله تعالی ١٢٣٧
- **Transliteration:** Vakafe hâza’l-Kitâb es-Seyyid Abdurrahman b. Ahmed Emin es-Sirozî ve Şerata Tasarrufehâ li-A‘lemi Evlâdihî Batnen ba‘de Batnin ve Esta‘îzü billâhi Te‘âlâ in İnkaraza’l-İlmu anhum Yûza‘a fî Kütübhâne-i Siroz ve Yutâla‘a fîhâ ve Ecruhû aleyhi bi-Fazlihî Te‘âlâ 1237
- **Translation:** Bu kitabı Seyyid Abdurrahman b. Ahmed Emin es-Sirozî vakfetti ve onun tasarrufunu nesilden nesile çocuklarından bilgili olanlara ait olmasını, -Allah’a sığınırım- eğer onlardan ilim yok olursa Siroz Kütüphânesi’ne konulmasını ve orada mütâlaa edilmesini ve ecrinin de Allâh Teâlâ’nın fazlıyla ona ait olmasını şart koştu.
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0127/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0127/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0127/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0127](https://muhur.yek.gov.tr/iiif/image/yekmu0127-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0127-seal/full/max/0/default.jpg) [![Page image for yekmu0127](https://muhur.yek.gov.tr/iiif/image/yekmu0127-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0127-page/full/max/0/default.jpg)
- **Publisher citation:** Vakıf mührü, Abdurrahman b. Ahmed Emin es-Sirozî, “Vakafe hâza’l-Kitâb es-Seyyid Abdurrahman b. Ahmed Emin es-Sirozî ve Şerata Tasarrufehâ li-A‘lemi Evlâdihî Batnen ba‘de Batnin ve Esta‘îzü billâhi Te‘âlâ in İnkaraza’l-İlmu anhum Yûza‘a fî Kütübhâne-i Siroz ve Yutâla‘a fîhâ ve Ecruhû aleyhi bi-Fazlihî Te‘âlâ”, 1237, Siroz Kütüphanesi. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0127. https://muhur.yek.gov.tr/muhur/yekmu0127 (Accessed: 30 November 2026)

### `yekmu0149` — TÜYEK seal catalogue record yekmu0149

- **Owner / institution:** Şeyhülislam Re’iszâde Âşir Efendi, Mustafa Âşir b. Mustafa er-Rûmî
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Aşir Efendi, 00059
- **Folio:** Folio 1a of 00059, Süleymaniye Ktp.
- **Date:** 1163 AH; 1750 CE
- **Seal description:** panch; Seal; Oval; Intaglio; rounded oval
- **Dimensions:** 13.0 × 15.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Arabic
- **Inscription:** يا رب بالمصطفى بلغ مقاصدنا ١١٦٣
- **Transliteration:** Yâ Rabb bi’l-Mustafa Belliğ Mekâsıdenâ 1163
- **Translation:** Yârabbi Mustafa hürmetine bizi amaçlarımıza ulaştır.
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0149/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0149/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0149/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0149](https://muhur.yek.gov.tr/iiif/image/yekmu0149-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0149-seal/full/max/0/default.jpg) [![Page image for yekmu0149](https://muhur.yek.gov.tr/iiif/image/yekmu0149-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0149-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, Şeyhülislam Re’iszâde Âşir Efendi, Mustafa Âşir b. Mustafa er-Rûmî, “Yâ Rabb bi’l-Mustafa Belliğ Mekâsıdenâ”, 1163. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0149. https://muhur.yek.gov.tr/muhur/yekmu0149 (Accessed: 30 November 2026)

### `yekmu0164` — TÜYEK seal catalogue record yekmu0164

- **Owner / institution:** Sahaflar Şeyhizâde Es‘ad Efendi, Mehmed Es‘ad b. Ahmed el-Arabkirî
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Esad Efendi, 02337
- **Folio:** Folio 1a of 02337, Süleymaniye Ktp.
- **Date:** 1203 AH; 1789 CE
- **Seal description:** carnation; leaf; panch; Seal; Oval; Intaglio; rounded oval
- **Dimensions:** 14.0 × 16.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Persian
- **Inscription:** كوكب أسعد محمد در شرف بادا بسعد ١٢٠٣
- **Transliteration:** Kevkeb-i Es‘ad Mehmed der Şeref bâdâ be-Sa‘d 1203
- **Translation:** Es‘ad Mehmed’in yıldızı saadetle şeref burcunda olsun.
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0164/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0164/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0164/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0164](https://muhur.yek.gov.tr/iiif/image/yekmu0164-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0164-seal/full/max/0/default.jpg) [![Page image for yekmu0164](https://muhur.yek.gov.tr/iiif/image/yekmu0164-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0164-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, Sahaflar Şeyhizâde Es‘ad Efendi, Mehmed Es‘ad b. Ahmed el-Arabkirî, “Kevkeb-i Es‘ad Mehmed der Şeref bâdâ be-Sa‘d”, 1203. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0164. https://muhur.yek.gov.tr/muhur/yekmu0164 (Accessed: 30 November 2026)

### `yekmu0166` — TÜYEK seal catalogue record yekmu0166

- **Owner / institution:** Hüseyin b. Mustafa
- **Manuscript:** Manuscript source: Köprülü Ktp., Fazıl Ahmed Paşa, 00507
- **Folio:** Folio 1a of 00507, Köprülü Ktp.
- **Date:** 1086 AH; 1676 CE
- **Seal description:** panch; rosebud; Seal; Oval; Relief; rounded oval
- **Dimensions:** 27.0 × 30.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Arabic
- **Inscription:** من الله بهذا الكتاب الخطير على عبده االفقير حسين بن مصطفى وكفى بي حسبا أن أعرف بربي لقبا ١٠٨٦
- **Transliteration:** Mennallâhu bi-hâza’l-Kitâbe’l-Hatîr alâ Abdihi’l-Fakîr Hüseyin b. Mustafa ve Kefâ bî Hasebâ en-U‘rafe bi-Rabbî/Ribbî Lakabâ 1086
- **Translation:** Bu mühim kitabı fakir kulu Hüseyin b. Mustafa‘ya Allah ihsan etti ve bana “Rabbî/Ribbî”  lakabıyla tanınmak şeref bakımından yeter.
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0166/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0166/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0166/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0166](https://muhur.yek.gov.tr/iiif/image/yekmu0166-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0166-seal/full/max/0/default.jpg) [![Page image for yekmu0166](https://muhur.yek.gov.tr/iiif/image/yekmu0166-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0166-page/full/max/0/default.jpg)
- **Publisher citation:** Temellük mührü, Hüseyin b. Mustafa, “Mennallâhu bi-hâza’l-Kitâbe’l-Hatîr alâ Abdihi’l-Fakîr Hüseyin b. Mustafa ve Kefâ bî Hasebâ en-U‘rafe bi-Rabbî/Ribbî Lakabâ”, 1086. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0166. https://muhur.yek.gov.tr/muhur/yekmu0166 (Accessed: 30 November 2026)

### `yekmu0194` — TÜYEK seal catalogue record yekmu0194

- **Owner / institution:** Harîrîzâde, Mehmed Kemâleddin b. Abdurrahman el-Harîrî el-İstanbulî
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Hasan Hüsnü Paşa, 00706
- **Folio:** Folio 1a of 00706, Süleymaniye Ktp.
- **Date:** 1288 AH; 1872 CE
- **Seal description:** Seal; Circular; Intaglio
- **Dimensions:** 21.0 × 22.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Arabic
- **Inscription:** تملكه الفقيرالسيد الشيخ محمد كمال الدين الحريري الخلوتي عفی عنه ١٢٨٨
- **Transliteration:** Temellekehû’l-Fakîr es-Seyyid eş-Şeyh Mehmed Kemâleddin el-Harîrî el-Halvetî Afâ anhu 1288
- **Translation:** Fakir, şeyh seyyid Mehmed Kemâleddin el-Harîrî el-Halvetî (bu kitabı) sahiplendi. (Allah) onu affetsin.
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0194/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0194/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0194/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0194](https://muhur.yek.gov.tr/iiif/image/yekmu0194-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0194-seal/full/max/0/default.jpg) [![Page image for yekmu0194](https://muhur.yek.gov.tr/iiif/image/yekmu0194-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0194-page/full/max/0/default.jpg)
- **Publisher citation:** Temellük mührü, Harîrîzâde, Mehmed Kemâleddin b. Abdurrahman el-Harîrî el-İstanbulî, “Temellekehû’l-Fakîr es-Seyyid eş-Şeyh Mehmed Kemâleddin el-Harîrî el-Halvetî Afâ anhu”, 1288. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0194. https://muhur.yek.gov.tr/muhur/yekmu0194 (Accessed: 30 November 2026)

### `yekmu0331` — TÜYEK seal catalogue record yekmu0331

- **Manuscript:** Manuscript source: Süleymaniye Ktp., Esad Efendi, 03712
- **Folio:** Folio 1a of 03712, Süleymaniye Ktp.
- **Date:** 1230 AH; 1815 CE
- **Seal description:** leaf; tulip; Seal; Oval; Intaglio; rounded oval
- **Dimensions:** 13.0 × 15.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Arabic
- **Inscription:** صح ١٢٣٠
- **Transliteration:** Sahh 1230
- **Translation:** Doğru
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0331/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0331/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0331/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0331](https://muhur.yek.gov.tr/iiif/image/yekmu0331-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0331-seal/full/max/0/default.jpg) [![Page image for yekmu0331](https://muhur.yek.gov.tr/iiif/image/yekmu0331-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0331-page/full/max/0/default.jpg)
- **Publisher citation:** Tashih mührü, “Sahh”, 1230. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0331. https://muhur.yek.gov.tr/muhur/yekmu0331 (Accessed: 30 November 2026)

### `yekmu0344` — TÜYEK seal catalogue record yekmu0344

- **Owner / institution:** Şeyhülislam Feyzullah Efendi, Muhammed b. Muhammed b. Ahmed el-Erzurûmî
- **Manuscript:** Manuscript source: Millet Ktp., Feyzullah Efendi, 00113
- **Folio:** Folio 1a of 00113, Millet Ktp.
- **Date:** 1112 AH; 1700 CE
- **Recorded place:** İstanbul; Fatih; Feyziyye Medresesi
- **Seal description:** panch; Seal; Oval; Intaglio; rounded oval
- **Dimensions:** 32.0 × 38.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Arabic
- **Inscription:** وقف شيخ الإسلام السيد فيض الله افندی غفر الله له ولوالديه  بشرط أن لا يخرج من المدرسة التي أنشأها بقسطنطنية ١١١٢
- **Transliteration:** Vakafe Şeyhülislâm es-Seyyid Feyzullah Efendi Ğaferallâhu lehû ve li-Vâlideyhi bi-şarti en lâ Yuhrace mine’l-Medresetilletî Enşe’ehâ bi-Kostantıniyye 1112
- **Translation:** Şeyhülislam Feyzullah Efendi -Allah ona ve anne babasına mağfiret etsin- İstanbul’da yaptırmış olduğu medreseden çıkarılmaması şartı ile vakfetti.
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0344/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0344/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0344/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0344](https://muhur.yek.gov.tr/iiif/image/yekmu0344-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0344-seal/full/max/0/default.jpg) [![Page image for yekmu0344](https://muhur.yek.gov.tr/iiif/image/yekmu0344-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0344-page/full/max/0/default.jpg)
- **Publisher citation:** Vakıf mührü, Şeyhülislam Feyzullah Efendi, Muhammed b. Muhammed b. Ahmed el-Erzurûmî, “Vakafe Şeyhülislâm es-Seyyid Feyzullah Efendi Ğaferallâhu lehû ve li-Vâlideyhi bi-şarti en lâ Yuhrace mine’l-Medresetilletî Enşe’ehâ bi-Kostantıniyye”, 1112, Feyziyye Medresesi. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0344. https://muhur.yek.gov.tr/muhur/yekmu0344 (Accessed: 30 November 2026)

### `yekmu0363` — TÜYEK seal catalogue record yekmu0363

- **Owner / institution:** Ma‘ârif-i Umûmiyye Nezâreti Kütüphaneler Sermüfettişliği
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Yazma Bağışlar, 02182
- **Folio:** Folio 375b of 02182, Süleymaniye Ktp.
- **Date:** 1226 AH; 1811 CE
- **Seal description:** Seal; Circular; Intaglio
- **Dimensions:** 26.0 × 26.0 Millimetre
- **Script / style:** Arabic script; Thuluth script; Prose
- **Language:** Turkish
- **Inscription:** معارف عموميه نظارتی كتبخانه لر سر مفتشليكی ١٢٢٦
- **Transliteration:** Ma‘ârif-i Umûmiyye Nezâreti Kütübhâneler Sermüfettişliği 1226
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0363/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0363/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0363/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0363](https://muhur.yek.gov.tr/iiif/image/yekmu0363-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0363-seal/full/max/0/default.jpg) [![Page image for yekmu0363](https://muhur.yek.gov.tr/iiif/image/yekmu0363-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0363-page/full/max/0/default.jpg)
- **Publisher citation:** Kurum mührü, Ma‘ârif-i Umûmiyye Nezâreti Kütüphaneler Sermüfettişliği, “Ma‘ârif-i Umûmiyye Nezâreti Kütübhâneler Sermüfettişliği”, 1226. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0363. https://muhur.yek.gov.tr/muhur/yekmu0363 (Accessed: 30 November 2026)

### `yekmu0395` — TÜYEK seal catalogue record yekmu0395

- **Owner / institution:** Matbaa-i Behiyye-i Mısriyye
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Abdulgani Ağa, 00251
- **Folio:** Folio 494 of 00251, Süleymaniye Ktp.
- **Date:** 1304 AH; 1886 CE
- **Seal description:** carnation; leaf; panch; tulip; Seal; Oval; Intaglio
- **Dimensions:** 23.0 × 36.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Arabic
- **Inscription:** المطبعة البهية المصرية ١٣٠٤
- **Transliteration:** el-Matba‘atü’l-Behiyyetü’l-Mısriyye 1304
- **Translation:** Matbaa-i Behiyye-i Mısriyye
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0395/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0395/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0395/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0395](https://muhur.yek.gov.tr/iiif/image/yekmu0395-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0395-seal/full/max/0/default.jpg) [![Page image for yekmu0395](https://muhur.yek.gov.tr/iiif/image/yekmu0395-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0395-page/full/max/0/default.jpg)
- **Publisher citation:** Matbaa mührü, Matbaa-i Behiyye-i Mısriyye, “el-Matba‘atü’l-Behiyyetü’l-Mısriyye”, 1304. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0395. https://muhur.yek.gov.tr/muhur/yekmu0395 (Accessed: 30 November 2026)

### `yekmu0412` — TÜYEK seal catalogue record yekmu0412

- **Owner / institution:** Mekteb-i Harbiyye-i Şâhâne Matbaası
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Kadızade Burhaneddin Efendi, 00113
- **Folio:** Folio 1 of 00113, Süleymaniye Ktp.
- **Date:** 1278 AH; 1861 CE
- **Seal description:** Seal; Oval; Intaglio; rounded oval
- **Dimensions:** 21.0 × 23.0 Millimetre
- **Script / style:** Arabic script; Thuluth script; Prose
- **Language:** Turkish
- **Inscription:** مطبعه مكتب حربيه شاهانه ١٢٧٨
- **Transliteration:** Matbaa-i Mekteb-i Harbiyye-i Şâhâne 1278
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0412/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0412/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0412/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0412](https://muhur.yek.gov.tr/iiif/image/yekmu0412-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0412-seal/full/max/0/default.jpg) [![Page image for yekmu0412](https://muhur.yek.gov.tr/iiif/image/yekmu0412-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0412-page/full/max/0/default.jpg)
- **Publisher citation:** Matbaa mührü, Mekteb-i Harbiyye-i Şâhâne Matbaası, “Matbaa-i Mekteb-i Harbiyye-i Şâhâne”, 1278. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0412. https://muhur.yek.gov.tr/muhur/yekmu0412 (Accessed: 30 November 2026)

### `yekmu0513` — TÜYEK seal catalogue record yekmu0513

- **Owner / institution:** Ziyâî, Yusuf b. Habîb
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Ayasofya, 04434
- **Folio:** Folio Ia of 04434, Süleymaniye Ktp.
- **Date:** 1114 AH; 1702 CE
- **Seal description:** leaf; panch; rosebud; Seal; Octagon; Intaglio; rectengular based Octagon
- **Dimensions:** 12.0 × 15.0 Millimetre
- **Script / style:** Arabic script; Taliq; Thuluth script; Prose
- **Language:** Arabic
- **Inscription:** يا كافي المهمات عبده يوسف ١١١٤
- **Transliteration:** Yâ Kâfiye’l-Mühimmât Abduhû Yusuf 1114
- **Translation:** Ey ihtiyaçları gideren! O’nun kulu Yusuf
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0513/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0513/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0513/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0513](https://muhur.yek.gov.tr/iiif/image/yekmu0513-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0513-seal/full/max/0/default.jpg) [![Page image for yekmu0513](https://muhur.yek.gov.tr/iiif/image/yekmu0513-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0513-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, Ziyâî, Yusuf b. Habîb, “Yâ Kâfiye’l-Mühimmât Abduhû Yusuf”, 1114. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0513. https://muhur.yek.gov.tr/muhur/yekmu0513 (Accessed: 30 November 2026)

### `yekmu0610` — TÜYEK seal catalogue record yekmu0610

- **Owner / institution:** İffetî, Hâfız Mustafa b. Mehmed b. Abdulkerim Sâmî el-İstanbulî
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Esad Efendi, 00217
- **Folio:** Folio Ia of 00217, Süleymaniye Ktp.
- **Date:** 1118 AH; 1706 CE
- **Seal description:** carnation; leaf; panch; Seal; Octagon; Intaglio; rectengular based Octagon
- **Dimensions:** 8.5 × 11.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Inscription:** حافظ عفتي ١١١٨
- **Transliteration:** Hâfız İffetî 1118
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0610/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0610/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0610/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0610](https://muhur.yek.gov.tr/iiif/image/yekmu0610-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0610-seal/full/max/0/default.jpg) [![Page image for yekmu0610](https://muhur.yek.gov.tr/iiif/image/yekmu0610-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0610-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, İffetî, Hâfız Mustafa b. Mehmed b. Abdulkerim Sâmî el-İstanbulî, “Hâfız İffetî”, 1118. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0610. https://muhur.yek.gov.tr/muhur/yekmu0610 (Accessed: 30 November 2026)

### `yekmu0708` — TÜYEK seal catalogue record yekmu0708

- **Owner / institution:** Şeyhülislam Ahmed Ârif Hikmetullah b. İsmetullah el-Hüseynî
- **Manuscript:** Manuscript source: Beyazıt Ktp., Veliyyüddin Efendi, 3366
- **Folio:** Folio 1a of 3366, Beyazıt Ktp.
- **Date:** 1266 AH; 1850 CE
- **Recorded place:** Medine
- **Seal description:** panch; Seal; Circular; Intaglio
- **Dimensions:** 47.0 × 47.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Arabic
- **Inscription:** مما وقفه العبد الفقير إلی ربه الغني أحمد عارف حكمة الله بن عصمة الله الحسيني في مدينة الرسول الكريم عليه وعلی آله الصلاة والتسليم بشرط أن لا يخرج عن خزانته والمؤمن محمول علی أمانته ١٢٦٦
- **Transliteration:** Mimmâ Vakafehu’l-Abdu’l-Fakîr ilâ Rabbihi’l-Ganî Ahmed Ârif Hikmetullah b. İsmetullah el-Hüseynî fî Medîneti’r-Rasûli’l-Kerîm aleyhi ve alâ Âlihi’s-Salâtü ve’t-Teslîm bi-Şarti en lâ Yuhrace an Hızânetihî ve’l-Mü’emmenu Mahmûlun alâ Emânetihî 1266
- **Translation:** Ganî olan Rabbine muhtaç kul Ahmed Ârif Hikmetullah b. İsmetullah el-Hüseynî’nin kerim olan Rasûl’ün -salât ve selam O’na ve âline olsun- şehrindeki kütüphanesinden çıkarılmaması ve emaneti üzerine alanın emin olması şartı ile vakfettiklerindendir.
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0708/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0708/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0708/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0708](https://muhur.yek.gov.tr/iiif/image/yekmu0708-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0708-seal/full/max/0/default.jpg) [![Page image for yekmu0708](https://muhur.yek.gov.tr/iiif/image/yekmu0708-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0708-page/full/max/0/default.jpg)
- **Publisher citation:** Vakıf mührü, Şeyhülislam Ahmed Ârif Hikmetullah b. İsmetullah el-Hüseynî, “Mimmâ Vakafehu’l-Abdu’l-Fakîr ilâ Rabbihi’l-Ganî Ahmed Ârif Hikmetullah b. İsmetullah el-Hüseynî fî Medîneti’r-Rasûli’l-Kerîm aleyhi ve alâ Âlihi’s-Salâtü ve’t-Teslîm bi-Şarti en lâ Yuhrace an Hızânetihî ve’l-Mü’emmenu Mahmûlun alâ Emânetihî”, 1266, Medine. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0708. https://muhur.yek.gov.tr/muhur/yekmu0708 (Accessed: 30 November 2026)

### `yekmu0745` — TÜYEK seal catalogue record yekmu0745

- **Owner / institution:** Esrâr Dede, Mehmed b. Ahmed Bîzebân el-Galatavî
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Halet Efendi Eki, 00037
- **Folio:** Folio 2a of 00037, Süleymaniye Ktp.
- **Date:** 1211 AH; 1797 CE
- **Recorded place:** İstanbul; Beyoğlu; Galata Mevlevihanesi
- **Seal description:** leaf; tulip; Seal; Oval; Intaglio; rounded oval
- **Dimensions:** 15.0 × 19.0 Millimetre
- **Script / style:** Arabic script; Pseudo-Taliq; Prose
- **Language:** Persian
- **Inscription:** وقف درويش أسرار مولوي بخانقاه غلطه ١٢١١
- **Transliteration:** Vakf-ı Derviş Esrâr Mevlevî be-Hankâh-ı Galata 1211
- **Translation:** Derviş Esrâr Mevlevî’nin Galata Tekkesi’ne vakfıdır.
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0745/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0745/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0745/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0745](https://muhur.yek.gov.tr/iiif/image/yekmu0745-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0745-seal/full/max/0/default.jpg) [![Page image for yekmu0745](https://muhur.yek.gov.tr/iiif/image/yekmu0745-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0745-page/full/max/0/default.jpg)
- **Publisher citation:** Vakıf mührü, Esrâr Dede, Mehmed b. Ahmed Bîzebân el-Galatavî, “Vakf-ı Derviş Esrâr Mevlevî be-Hankâh-ı Galata”, 1211, Galata Mevlevihanesi. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0745. https://muhur.yek.gov.tr/muhur/yekmu0745 (Accessed: 30 November 2026)

### `yekmu0812` — TÜYEK seal catalogue record yekmu0812

- **Manuscript:** Manuscript source: İÜ Nadir Eserler Ktp., Arapça Yazmalar, 30
- **Folio:** Folio 1a of 30, İÜ Nadir Eserler Ktp.
- **Date:** 1271 AH; 1854 CE
- **Recorded place:** İstanbul
- **Seal description:** Seal; Oval; Intaglio; rounded oval
- **Dimensions:** 17.0 × 19.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Turkish
- **Inscription:** مجلس انتخاب حكام الشرع ١٢٧١
- **Transliteration:** Meclis-i İntihâb-ı Hükkâmü’ş-Şer‘ 1271
- **Translation:** Şer‘iyye Hâkimlerinin Seçim Meclisi, 1271
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0812/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0812/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0812/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0812](https://muhur.yek.gov.tr/iiif/image/yekmu0812-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0812-seal/full/max/0/default.jpg) [![Page image for yekmu0812](https://muhur.yek.gov.tr/iiif/image/yekmu0812-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0812-page/full/max/0/default.jpg)
- **Publisher citation:** Kurum mührü, “Meclis-i İntihâb-ı Hükkâmü’ş-Şer‘”, 1271, İstanbul. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0812. https://muhur.yek.gov.tr/muhur/yekmu0812 (Accessed: 30 November 2026)

### `yekmu0828` — TÜYEK seal catalogue record yekmu0828

- **Owner / institution:** Bâyezid Dersiâmlarından Gelibolulu Mehmed Murad
- **Manuscript:** Manuscript source: İÜ Nadir Eserler Ktp., Arapça Yazmalar, 77
- **Folio:** Folio s. 33 of 77, İÜ Nadir Eserler Ktp.
- **Date:** 1311 AH; 1893 CE
- **Recorded place:** İstanbul
- **Seal description:** Seal; Oval; Intaglio; rounded oval
- **Dimensions:** 12.0 × 13.0 Millimetre
- **Script / style:** Arabic script; Thuluth script; Prose
- **Inscription:** محمد مراد ١٣١١
- **Transliteration:** Mehmed Murâd 1311
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu0828/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0828/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu0828/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu0828](https://muhur.yek.gov.tr/iiif/image/yekmu0828-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0828-seal/full/max/0/default.jpg) [![Page image for yekmu0828](https://muhur.yek.gov.tr/iiif/image/yekmu0828-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu0828-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, Bâyezid Dersiâmlarından Gelibolulu Mehmed Murad, “Mehmed Murâd”, 1311, İstanbul. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu0828. https://muhur.yek.gov.tr/muhur/yekmu0828 (Accessed: 30 November 2026)

### `yekmu1184` — TÜYEK seal catalogue record yekmu1184

- **Owner / institution:** Kasımpaşa Medresesi Müderrisi Abdurrahîm
- **Manuscript:** Manuscript source: İÜ Nadir Eserler Ktp., Arapça Yazmalar, 603
- **Folio:** Folio IIIa of 603, İÜ Nadir Eserler Ktp.
- **Date:** 1119 AH; 1707 CE
- **Recorded place:** İstanbul; Kasımpaşa Medresesi
- **Seal description:** leaf; panch; Seal; Oval; Intaglio
- **Dimensions:** 15.0 × 17.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Arabic; Persian
- **Inscription:** شد طلبكار صراط مستقيم خادم شرع نبي عبد الرحيم ١١٩
- **Transliteration:** Şod Talebkâr-ı Sırât-ı Müstakîm Hâdim-i Şer‘-i Nebi Abdurrahim 119
- **Translation:** Sırat-ı müstakimin talibi şer-i nebinin hizmetçisi Abdurrahim 1119
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu1184/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1184/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1184/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu1184](https://muhur.yek.gov.tr/iiif/image/yekmu1184-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1184-seal/full/max/0/default.jpg) [![Page image for yekmu1184](https://muhur.yek.gov.tr/iiif/image/yekmu1184-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1184-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, Kasımpaşa Medresesi Müderrisi Abdurrahîm, “Şod Talebkâr-ı Sırât-ı Müstakîm Hâdim-i Şer‘-i Nebi Abdurrahim”, 1119, Kasımpaşa Medresesi. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu1184. https://muhur.yek.gov.tr/muhur/yekmu1184 (Accessed: 30 November 2026)

### `yekmu1249` — TÜYEK seal catalogue record yekmu1249

- **Owner / institution:** Ebûbekir Ağazâde Mehmed Emin
- **Manuscript:** Manuscript source: İÜ Nadir Eserler Ktp., Arapça Yazmalar, 810
- **Folio:** Folio 1a of 810, İÜ Nadir Eserler Ktp.
- **Date:** 1207 AH; 1792 CE
- **Recorded place:** İstanbul
- **Seal description:** carnation; leaf; panch; Seal; Oval; Intaglio
- **Dimensions:** 14.0 × 17.0 Millimetre
- **Script / style:** Arabic script; Kufic script; Prose
- **Language:** Arabic
- **Inscription:** عبده محمد أمين ١٢٠٧
- **Transliteration:** Abduhû Mehmed Emin 1207
- **Translation:** O’nun kulu Mehmed Emin 1207
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu1249/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1249/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1249/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu1249](https://muhur.yek.gov.tr/iiif/image/yekmu1249-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1249-seal/full/max/0/default.jpg) [![Page image for yekmu1249](https://muhur.yek.gov.tr/iiif/image/yekmu1249-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1249-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, Ebûbekir Ağazâde Mehmed Emin, “Abduhû Mehmed Emin”, 1207, İstanbul. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu1249. https://muhur.yek.gov.tr/muhur/yekmu1249 (Accessed: 30 November 2026)

### `yekmu1281` — TÜYEK seal catalogue record yekmu1281

- **Owner / institution:** Ahmed b. el-Merhûm Seyyid Emin el-Hüseynî el-Aclanî
- **Manuscript:** Manuscript source: İÜ Nadir Eserler Ktp., Arapça Yazmalar, 2858
- **Folio:** Folio s. 175 of 2858, İÜ Nadir Eserler Ktp.
- **Date:** 1310 AH; 1892 CE
- **Recorded place:** Suriye
- **Seal description:** leaf; panch; Seal; Oval; Intaglio
- **Dimensions:** 12.0 × 15.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Inscription:** السيد أحمد العجلاني ١٣١٠
- **Transliteration:** es-Seyyid Ahmed el-Aclânî 1310
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu1281/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1281/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1281/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu1281](https://muhur.yek.gov.tr/iiif/image/yekmu1281-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1281-seal/full/max/0/default.jpg) [![Page image for yekmu1281](https://muhur.yek.gov.tr/iiif/image/yekmu1281-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1281-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, Ahmed b. el-Merhûm Seyyid Emin el-Hüseynî el-Aclanî, “es-Seyyid Ahmed el-Aclânî”, 1310, Suriye. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu1281. https://muhur.yek.gov.tr/muhur/yekmu1281 (Accessed: 30 November 2026)

### `yekmu1363` — TÜYEK seal catalogue record yekmu1363

- **Owner / institution:** Abdünnâfi‘ Mâhir Efendi
- **Manuscript:** Manuscript source: Milli Ktp., Ankara Adnan Ötüken İl Halk Kütüphanesi, 06 Hk 1303
- **Folio:** Folio 1a of 06 Hk 1303, Milli Ktp.
- **Date:** 1309 AH; 1891 CE
- **Recorded place:** Kilis
- **Seal description:** leaf; Seal; Oval; Intaglio
- **Dimensions:** 17.5 × 21.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Persian
- **Inscription:** دار الكتب ماهريه در كلس ١٣٠٩
- **Transliteration:** Dâru’l-Kütüb-i Mâhiriyye der Kilis 1309
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu1363/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1363/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1363/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu1363](https://muhur.yek.gov.tr/iiif/image/yekmu1363-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1363-seal/full/max/0/default.jpg) [![Page image for yekmu1363](https://muhur.yek.gov.tr/iiif/image/yekmu1363-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1363-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, Abdünnâfi‘ Mâhir Efendi, “Dâru’l-Kütüb-i Mâhiriyye der Kilis”, 1309, Kilis. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu1363. https://muhur.yek.gov.tr/muhur/yekmu1363 (Accessed: 30 November 2026)

### `yekmu1405` — TÜYEK seal catalogue record yekmu1405

- **Owner / institution:** Orhan Gâzî Câmii Kütübhânesi
- **Manuscript:** Manuscript source: Bursa İnebey Ktp., Orhan, 6
- **Folio:** Folio 1a of 6, Bursa İnebey Ktp.
- **Date:** 1301 AH; 1883 CE
- **Recorded place:** Bursa
- **Seal description:** octagonal star; Seal; Oval; Intaglio; rounded oval
- **Dimensions:** 23.0 × 24.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Persian
- **Inscription:** كتب خانه جامع شريف سلطان اورخان غازى در بروسه ١٣٠١
- **Transliteration:** Kütübhâne-i Câmi-i Şerîf-i Sultân Orhan Gâzî der Bursa 1301
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu1405/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1405/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1405/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu1405](https://muhur.yek.gov.tr/iiif/image/yekmu1405-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1405-seal/full/max/0/default.jpg) [![Page image for yekmu1405](https://muhur.yek.gov.tr/iiif/image/yekmu1405-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1405-page/full/max/0/default.jpg)
- **Publisher citation:** Kütüphane mührü, Orhan Gâzî Câmii Kütübhânesi, “Kütübhâne-i Câmi-i Şerîf-i Sultân Orhan Gâzî der Bursa”, 1301, Bursa. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu1405. https://muhur.yek.gov.tr/muhur/yekmu1405 (Accessed: 30 November 2026)

### `yekmu1503` — TÜYEK seal catalogue record yekmu1503

- **Owner / institution:** Siroz Müftüsü Mehmed Hilmi
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Yazma Bağışlar, 06916
- **Folio:** Folio 1a of 06916, Süleymaniye Ktp.
- **Date:** 1279 AH; 1862 CE
- **Recorded place:** Siroz (Serez)
- **Seal description:** leaf; panch; tulip; Seal; Oval; Intaglio; rounded oval
- **Dimensions:** 39.0 × 42.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Arabic
- **Inscription:** وقف هذا الكتاب السيد محمد حلمی بن فتح الله سیروزی وشرط أن يتصرف أعلم أولاده وأولاد أولاده بطنا بعد بطن ونعوذ بالله تعالی إذا انقرض منهم العلماء فليوضع في كتبخانة التي بناها الواقف في السيروز ویطالع فيها ولا یخرج منها وأجره عليه وعلی والده وأساتيذه وعلی جميع المؤمنين ١٢٧٩
- **Transliteration:** Vakafe Hâza’l-Kitâb es-Seyyid Mehmed Hilmi b. Fethullah Sirozî ve Şarata en Yetesarrafe E‘lemu Evlâdihi ve Evlâdi Evlâdihi Batnen Ba‘de Batnın ve Ne‘ûzu billahi te‘âlâ İzâ İnkaraza minhum el-Ulemâ’ Fe’l-Yûda‘ fî Kütübhâneti’l-letî Benâhâ el-Vâkıf fi’s-Siroz ve Yutâla‘u fîhâ ve lâ Yuhracu minhâ ve Ecruhu aleyhi ve alâ Vâlidihi ve Esâtîzihi ve alâ Cemî‘i’l-Mü’minîn 1279
- **Translation:** Bu kitabı Serezli Fethullah oğlu es-Seyyid Mehmed Hilmi nesilden nesile geçmek  şartıyla evlatlarından en bilgilisinin tasarrufuna vakfetti. Allah korusun neslinden  âlimlerin tükenmesi halinde Serez’de vâkıfı bulunduğu kütüphaneye konulmasını ve  orada ulemanın mütalaasını ve oradan çıkarılmamasını şart koydu. Sevabı ona, anababasına,  hocalarına ve bütün müminlere olsun.
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu1503/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1503/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1503/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu1503](https://muhur.yek.gov.tr/iiif/image/yekmu1503-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1503-seal/full/max/0/default.jpg) [![Page image for yekmu1503](https://muhur.yek.gov.tr/iiif/image/yekmu1503-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1503-page/full/max/0/default.jpg)
- **Publisher citation:** Vakıf mührü, Siroz Müftüsü Mehmed Hilmi, “Vakafe Hâza’l-Kitâb es-Seyyid Mehmed Hilmi b. Fethullah Sirozî ve Şarata en Yetesarrafe E‘lemu Evlâdihi ve Evlâdi Evlâdihi Batnen Ba‘de Batnın ve Ne‘ûzu billahi te‘âlâ İzâ İnkaraza minhum el-Ulemâ’ Fe’l-Yûda‘ fî Kütübhâneti’l-letî Benâhâ el-Vâkıf fi’s-Siroz ve Yutâla‘u fîhâ ve lâ Yuhracu minhâ ve Ecruhu aleyhi ve alâ Vâlidihi ve Esâtîzihi ve alâ Cemî‘i’l-Mü’minîn”, 1279, Siroz (Serez). TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu1503. https://muhur.yek.gov.tr/muhur/yekmu1503 (Accessed: 30 November 2026)

### `yekmu1637` — TÜYEK seal catalogue record yekmu1637

- **Owner / institution:** İsmâ‘il Fennî Ertuğrul
- **Manuscript:** Manuscript source: Beyazıt Ktp., Umumi, 30048
- **Folio:** Folio 1a of 30048, Beyazıt Ktp.
- **Seal description:** leaf; Seal; Circular; Relief
- **Dimensions:** 42.0 × 40.0 Millimetre
- **Script / style:** Latin script; Prose
- **Language:** Turkish
- **Inscription:** إسماعيل فني ملته ودیعه سيدر ١٨٥٢ ١٩٤٦
- **Transliteration:** İsmâ‘il Fennî Millete Vedî‘asıdır 1852 1946
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu1637/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1637/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1637/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu1637](https://muhur.yek.gov.tr/iiif/image/yekmu1637-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1637-seal/full/max/0/default.jpg) [![Page image for yekmu1637](https://muhur.yek.gov.tr/iiif/image/yekmu1637-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1637-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, İsmâ‘il Fennî Ertuğrul, “İsmâ‘il Fennî Millete Vedî‘asıdır 1852”. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu1637. https://muhur.yek.gov.tr/muhur/yekmu1637 (Accessed: 30 November 2026)

### `yekmu1661` — TÜYEK seal catalogue record yekmu1661

- **Manuscript:** Manuscript source: Beyazıt Ktp., Veliyyüddin Efendi, 4219
- **Folio:** Folio s. 1 of 4219, Beyazıt Ktp.
- **Date:** 1343 AH; 1925 CE
- **Seal description:** crescent-star; Seal; Circular; Relief
- **Dimensions:** 28.0 × 28.0 Millimetre
- **Script / style:** Arabic script; Thuluth script; Prose
- **Language:** Turkish
- **Inscription:** معارف وكالتی كتبخانە لر مفتشلكی ١٣٤٣ ١٣٤١
- **Transliteration:** Ma‘ârif Vekâleti Kütübhâneler Müfettişliği 1343 1341
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu1661/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1661/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1661/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu1661](https://muhur.yek.gov.tr/iiif/image/yekmu1661-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1661-seal/full/max/0/default.jpg) [![Page image for yekmu1661](https://muhur.yek.gov.tr/iiif/image/yekmu1661-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1661-page/full/max/0/default.jpg)
- **Publisher citation:** Teftiş mührü, “Ma‘ârif Vekâleti Kütübhâneler Müfettişliği 1343”, 1343. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu1661. https://muhur.yek.gov.tr/muhur/yekmu1661 (Accessed: 30 November 2026)

### `yekmu1677` — TÜYEK seal catalogue record yekmu1677

- **Owner / institution:** Şeyhülislam Veliyyüddin Efendi, Veliyyüddin b. Mustafa b. Hüseyin el-İstanbulî
- **Manuscript:** Manuscript source: Beyazıt Ktp., Veliyyüddin Efendi, 3288
- **Folio:** Folio 1a of 3288, Beyazıt Ktp.
- **Date:** 1145 AH; 1732 CE
- **Seal description:** Seal; Oval; Intaglio
- **Dimensions:** 16.0 × 18.5 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Persian
- **Inscription:** توفيق ده یا رب ولي الدين را بهر كاری ١٤٥
- **Transliteration:** Tevfîk Deh Yâ Rabb Veliyyüddin râ be Her Kârî 145
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu1677/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1677/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1677/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu1677](https://muhur.yek.gov.tr/iiif/image/yekmu1677-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1677-seal/full/max/0/default.jpg) [![Page image for yekmu1677](https://muhur.yek.gov.tr/iiif/image/yekmu1677-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1677-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, Şeyhülislam Veliyyüddin Efendi, Veliyyüddin b. Mustafa b. Hüseyin el-İstanbulî, “Tevfîk Deh Yâ Rabb Veliyyüddin râ be Her Kârî”, 1145. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu1677. https://muhur.yek.gov.tr/muhur/yekmu1677 (Accessed: 30 November 2026)

### `yekmu1904` — TÜYEK seal catalogue record yekmu1904

- **Owner / institution:** Şeyh Mehmed
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Trabzon, 00238
- **Folio:** Folio 1a of 00238, Süleymaniye Ktp.
- **Date:** 1004 AH; 1595 CE
- **Seal description:** Seal; Oval; Intaglio
- **Dimensions:** 12.0 × 15.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Arabic
- **Inscription:** عبده شيخ محمد ١٠٠٤
- **Transliteration:** Abduhû Şeyh Mehmed 1004
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu1904/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1904/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu1904/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu1904](https://muhur.yek.gov.tr/iiif/image/yekmu1904-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1904-seal/full/max/0/default.jpg) [![Page image for yekmu1904](https://muhur.yek.gov.tr/iiif/image/yekmu1904-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu1904-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, Şeyh Mehmed, “Abduhû Şeyh Mehmed”, 1004. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu1904. https://muhur.yek.gov.tr/muhur/yekmu1904 (Accessed: 30 November 2026)

### `yekmu2020` — TÜYEK seal catalogue record yekmu2020

- **Owner / institution:** Taşköprîzâde Kemâleddin Efendi
- **Manuscript:** Manuscript source: Beyazıt Ktp., Veliyyüddin Efendi, 508
- **Folio:** Folio 1a of 508, Beyazıt Ktp.
- **Date:** 1005 AH; 1596 CE
- **Seal description:** Seal; Oval; Intaglio
- **Dimensions:** 20.0 × 20.0 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Arabic
- **Inscription:** بربي یقیني كمال الدين محمد بن أحمد یقيني بربي ١٠٠٥
- **Transliteration:** Bi-Rabbî Yakînî Kemâleddin Mehmed b. Ahmed Yakînî bi-Rabbî 1005
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu2020/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu2020/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu2020/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu2020](https://muhur.yek.gov.tr/iiif/image/yekmu2020-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu2020-seal/full/max/0/default.jpg) [![Page image for yekmu2020](https://muhur.yek.gov.tr/iiif/image/yekmu2020-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu2020-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, Taşköprîzâde Kemâleddin Efendi, “Bi-Rabbî Yakînî Kemâleddin Mehmed b. Ahmed Yakînî bi-Rabbî”, 1005. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu2020. https://muhur.yek.gov.tr/muhur/yekmu2020 (Accessed: 30 November 2026)

### `yekmu2094` — TÜYEK seal catalogue record yekmu2094

- **Owner / institution:** Şeyhülislam Veliyyüddin Efendi, Veliyyüddin b. Mustafa b. Hüseyin el-İstanbulî
- **Manuscript:** Manuscript source: Beyazıt Ktp., Veliyyüddin Efendi, 2100
- **Folio:** Folio 1a of 2100, Beyazıt Ktp.
- **Date:** 1137 AH; 1724 CE
- **Seal description:** Seal; Oval; Intaglio
- **Dimensions:** 14.5 × 17.5 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Persian
- **Inscription:** بهر كارى ولی الدين بخواهد از خدا توفيق ٣٧
- **Transliteration:** Be her Kârî Veliyyüddin be-Hâhed ez Hudâ Tevfîk 37
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu2094/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu2094/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu2094/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu2094](https://muhur.yek.gov.tr/iiif/image/yekmu2094-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu2094-seal/full/max/0/default.jpg) [![Page image for yekmu2094](https://muhur.yek.gov.tr/iiif/image/yekmu2094-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu2094-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, Şeyhülislam Veliyyüddin Efendi, Veliyyüddin b. Mustafa b. Hüseyin el-İstanbulî, “Be her Kârî Veliyyüddin be-Hâhed ez Hudâ Tevfîk”, 1137. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu2094. https://muhur.yek.gov.tr/muhur/yekmu2094 (Accessed: 30 November 2026)

### `yekmu2232` — TÜYEK seal catalogue record yekmu2232

- **Manuscript:** Manuscript source: Beyazıt Ktp., Umumi, 2576
- **Folio:** Folio 1a of 2576, Beyazıt Ktp.
- **Date:** 1300 AH; 1882 CE
- **Seal description:** Seal; Oval; Intaglio
- **Dimensions:** 20.5 × 31.5 Millimetre
- **Script / style:** Arabic script; Taliq; Thuluth script; Prose
- **Language:** Turkish
- **Inscription:** نظارت معارف انجمن تفتيش ومعاینه كورلمشدر ١٣٠٠
- **Transliteration:** Nezâret-i Ma‘ârif Encümen-i Teftîş ve Mu‘âyene Görülmüştür 1300
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu2232/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu2232/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu2232/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu2232](https://muhur.yek.gov.tr/iiif/image/yekmu2232-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu2232-seal/full/max/0/default.jpg) [![Page image for yekmu2232](https://muhur.yek.gov.tr/iiif/image/yekmu2232-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu2232-page/full/max/0/default.jpg)
- **Publisher citation:** Teftiş mührü, “Nezâret-i Ma‘ârif Encümen-i Teftîş ve Mu‘âyene Görülmüştür”, 1300. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu2232. https://muhur.yek.gov.tr/muhur/yekmu2232 (Accessed: 30 November 2026)

### `yekmu2648` — TÜYEK seal catalogue record yekmu2648

- **Owner / institution:** Hasan b. Mustafa
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Fatih, 02255
- **Folio:** Folio 1a of 02255, Süleymaniye Ktp.
- **Date:** 1005 AH; 1596 CE
- **Seal description:** Seal; Oval; Intaglio
- **Dimensions:** 15.5 × 15.5 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Language:** Turkish
- **Inscription:** طالب راه هدی حسن بن مصطفی سنه ١٠٠٥
- **Transliteration:** Tâlib-i Râh-ı Hüdâ Hasan b. Mustafa Sene 1005
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu2648/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu2648/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu2648/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu2648](https://muhur.yek.gov.tr/iiif/image/yekmu2648-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu2648-seal/full/max/0/default.jpg) [![Page image for yekmu2648](https://muhur.yek.gov.tr/iiif/image/yekmu2648-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu2648-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, Hasan b. Mustafa, “Tâlib-i Râh-ı Hüdâ Hasan b. Mustafa”, 1005. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu2648. https://muhur.yek.gov.tr/muhur/yekmu2648 (Accessed: 30 November 2026)

### `yekmu3267` — TÜYEK seal catalogue record yekmu3267

- **Owner / institution:** Serbestzâde, Ahmed Hamdi Serbest
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Yazma Bağışlar, 08699
- **Folio:** Folio 1a of 08699, Süleymaniye Ktp.
- **Date:** 1306 AH; 1888 CE
- **Seal description:** Seal; Oval; Intaglio
- **Dimensions:** 13.5 × 15.5 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Inscription:** أحمد حمدي ٣٠٦
- **Transliteration:** Ahmed Hamdî 306
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu3267/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu3267/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu3267/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu3267](https://muhur.yek.gov.tr/iiif/image/yekmu3267-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu3267-seal/full/max/0/default.jpg) [![Page image for yekmu3267](https://muhur.yek.gov.tr/iiif/image/yekmu3267-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu3267-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, Serbestzâde, Ahmed Hamdi Serbest, “Ahmed Hamdî”, 1306. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu3267. https://muhur.yek.gov.tr/muhur/yekmu3267 (Accessed: 30 November 2026)

### `yekmu3289` — TÜYEK seal catalogue record yekmu3289

- **Owner / institution:** Hacı Selim Ağa Kütüphanesi
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Yazma Bağışlar, 00079
- **Folio:** Folio 1a of 00079, Süleymaniye Ktp.
- **Recorded place:** İstanbul; Üsküdar; Hacı Selim Ağa Kütüphanesi
- **Seal description:** Seal; Circular; Relief
- **Dimensions:** 28.5 × 28.5 Millimetre
- **Script / style:** Arabic script; Thuluth script; Prose
- **Language:** Turkish
- **Inscription:** تركيه جمهوريتی سليم آغا كتبخانه سی مأمورلغی
- **Transliteration:** Türkiye Cumhuriyeti Selim Ağa Kütübhânesi Me’murluğu
- **Translation:** Hacı Selim Ağa Kütüphanesi
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu3289/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu3289/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu3289/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu3289](https://muhur.yek.gov.tr/iiif/image/yekmu3289-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu3289-seal/full/max/0/default.jpg) [![Page image for yekmu3289](https://muhur.yek.gov.tr/iiif/image/yekmu3289-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu3289-page/full/max/0/default.jpg)
- **Publisher citation:** Kurum mührü, Hacı Selim Ağa Kütüphanesi, “Türkiye Cumhuriyeti Selim Ağa Kütübhânesi Me’murluğu”, Hacı Selim Ağa Kütüphanesi. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu3289. https://muhur.yek.gov.tr/muhur/yekmu3289 (Accessed: 30 November 2026)

### `yekmu3303` — TÜYEK seal catalogue record yekmu3303

- **Owner / institution:** Dalzâde, Vahdet Osman b. Ahmed el-Varnevî
- **Manuscript:** Manuscript source: Süleymaniye Ktp., Yazma Bağışlar, 00329
- **Folio:** Folio 1a of 00329, Süleymaniye Ktp.
- **Date:** 1204 AH; 1789 CE
- **Seal description:** Seal; Oval; Intaglio
- **Dimensions:** 12.0 × 13.5 Millimetre
- **Script / style:** Arabic script; Taliq; Prose
- **Inscription:** وحدت عثمان ١٢٠٤
- **Transliteration:** Vahdet Osman 1204
- **Publisher:** [Turkish Manuscripts Authority](https://www.yek.gov.tr)
- **IIIF:** [IIIF Manifest](https://muhur.yek.gov.tr/iiif/muhur/yekmu3303/manifest.json); [Page Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu3303/manifest.json/canvas/page); [Seal Canvas](https://muhur.yek.gov.tr/iiif/muhur/yekmu3303/manifest.json/canvas/seal)
- **Images:** [![Seal image for yekmu3303](https://muhur.yek.gov.tr/iiif/image/yekmu3303-seal/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu3303-seal/full/max/0/default.jpg) [![Page image for yekmu3303](https://muhur.yek.gov.tr/iiif/image/yekmu3303-page/full/360,/0/default.jpg)](https://muhur.yek.gov.tr/iiif/image/yekmu3303-page/full/max/0/default.jpg)
- **Publisher citation:** Şahıs mührü, Dalzâde, Vahdet Osman b. Ahmed el-Varnevî, “Vahdet Osman”, 1204. TÜYEK Seal Database, Turkish Manuscripts Authority, yekmu3303. https://muhur.yek.gov.tr/muhur/yekmu3303 (Accessed: 30 November 2026)

Regenerate this report from the repository root:

```bash
python scripts/rdf_to_markdown_report.py --graph examples/tuyek-seals/tuyek-seals.ttl --view seals --online --output examples/tuyek-seals/report.md
```
