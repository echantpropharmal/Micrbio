# Propharmal Microbio-API — GitHub Pages (Updated)

## New Pages Added
1. **المجهري والعياني (Macro & Micro)** — Progressive narrowing & identification using microscopic traits (Gram stain, cell shape, arrangement, endospores, motility, capsule, O₂ requirements) and macroscopic traits (colony form, size, texture, pigment, hemolysis, odor, selective media). Supports **Strict filter** and **Flexible (%) scoring**, smart orientation hints, and one-click links to **Galerie Classique** and **API Lookup**.
2. **الغاليري الكلاسيكية (Galerie Classique)** — Interactive classical biochemical test-tube rack (Screening, TSI/Kligler, Mannitol-Motility, Citrate, Urea-Indole, MR/VP, Moeller decarboxylases, complementary tests, sugars, and **API 20A BacDive** mode) with realistic SVG tube color changes, live percentage matching, and automatic **next best discriminating test** recommendations.
3. **دليل المصادر والنومينكلاتور (Guide Taxo & Sources)** — Added from `Guide_classification_bacteries_champignons_sources(1)-zydrv1.pdf`: **78 individual species** (22 Gram+, 21 Gram−, 8 other bacterial groups, 9 yeasts, 18 filamentous moulds) searchable one by one with accepted nomenclature (author/year, current reclassified name, synonyms), full taxonomic lineage, NCBI TaxID, LPSN / MycoBank / BacDive / Index Fungorum links, type/reference strains, documented isolation sources & evidence levels (`A`/`B`/`C`), pharmaceutical relevance, Cards/Table view toggle, and direct cross-links to the Taxonomy directory.

## Integrated Excel Data (`BacDive_API_Galleries-udja09.xlsx`)
All 7 sheets from the attached workbook are embedded verbatim inside the **BacDive Reference Explorer** on the Galerie Classique page:
- **API 20A** (10 documented anaerobic strains with collection numbers and BacDive IDs; 7 new species also added to Taxonomy)
- **API 20E** (20 tests, substrates, enzymes, reference strains, diagnostic notes)
- **API 20NE** (21 tests, reactions, reference strains)
- **API 50CH** (50 carbohydrates with chemical classification filters)
- **API zym** (19 enzymes + control with group filters)
- **فهرس معارض API** (17 indexed galleries)
- **معارض أخرى** (11 specialized/rapid galleries)

## Publication
Upload `index.html`, `README.md`, and `.nojekyll` directly to the root of the `main` branch.
Then select **Settings → Pages → Deploy from a branch → main → / (root)**.

Note: Tailwind CSS is loaded from a public CDN, so an internet connection is required for utility styling. The original lock screen and passcode hash are preserved unchanged.
