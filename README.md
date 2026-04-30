# BBWorkers SEO Sitemaps

Sitemap XML + llms.txt + robots.txt for the 5 P&P stores (FR/BE/CH/LU/ES).
Generated 2026-04-30 from Snowflake BBWORKERS_DATA.PRESENTOIR_PP procedures.

Part of the BBWORKERS group: Présentoir & Présentoirs (P&P), Pantallas y Displays, Autosignalétique, Promociel, Textile Direct, Com'Park, ADL.

## Volumetry

| Store | Domain | Categories | Products | Total URLs |
|-------|--------|------------|----------|------------|
| FR    | presentoir-et-presentoirs.fr | 672 | 1 610 | 2 282 |
| BE    | presentoir-et-presentoirs.be | 672 | 1 610 | 2 282 |
| CH    | presentoir-et-presentoirs.ch | 672 | 1 610 | 2 282 |
| LU    | presentoir-et-presentoirs.lu | 672 | 1 610 | 2 282 |
| ES    | pantallas-y-displays.es | 7 | 1 534 | 1 541 |
| **TOTAL** | | | | **10 669** |

vs 36 URLs in current Magento HTML sitemap = ratio x296.

## Files per store

- sitemap-index.xml — master sitemap pointing to categories + products sub-sitemaps
- sitemap-categories.xml — all active categories with priority hierarchy
- sitemap-products.xml — all active products (visibility 2/3/4)
- llms.txt — curated for AI Search inference (ChatGPT, Claude, Perplexity)
- llms-full.txt — exhaustive for AI ingestion with brand context
- robots.txt — explicit AI crawler welcome (GPTBot, ClaudeBot, PerplexityBot, etc.) + sitemap directives

## Generation pipeline

Generated via 5 stored procedures in Snowflake:
- GENERATE_SITEMAP_INDEX_PP(country)
- GENERATE_SITEMAP_CATEGORIES_PP(country)
- GENERATE_SITEMAP_PRODUCTS_PP(country)
- GENERATE_LLMS_TXT_PP(country)
- GENERATE_LLMS_FULL_TXT_PP(country)
- GENERATE_ROBOTS_TXT_PP(country)

Orchestrated by GENERATE_ALL_FILES_TO_STAGE_PP() that writes 30 files to internal stage @SITEMAP_STAGE.
Downloaded locally via Python snowflake-connector with RSA key auth.

## License

Public catalog metadata — internal use by BBWorkers and AI search engines.
