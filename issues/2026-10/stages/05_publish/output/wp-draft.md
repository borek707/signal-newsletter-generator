# Issue #8 — WordPress draft

- **WP post:** 34249 on scalac.io, status **draft**, created 2026-11-04 via the AI Engine MCP endpoint (needs a browser User-Agent header, else 403).
- **Title:** `THE SIGNAL: What matters in distributed systems | #8` (same pattern as #5–#7). Slug `the-signal-what-matters-in-distributed-systems-8`.
- **Content:** `SIGNAL_October_2026.md` converted to Gutenberg blocks (paragraph, heading with anchors, list, code, separator), same markup as post 34211. The H1 is dropped because the WP title carries it. Stored content verified byte-identical to the generated HTML.
- **Excerpt:** the frontmatter `excerpt`.
- **Categories:** Agentic AI (3262), Artificial Intelligence (3241), Scala (3098), as in #7.
- **Yoast:** title `%%title%%`, description = frontmatter `description` (156 chars), focus keyword `scala`.
- **Preview (logged in):** https://scalac.io/?p=34249&preview=true

## Still by hand in WP
- Banner (also featured image), Debate, Trenches and optional Binance images, with alt text. Prompts: `../../03_draft/output/images.md` (final versions given to Piotr in chat 2026-11-04).
- Publish date/time, then Publish. Purge cache if the site caches.

## Readability pass (2026-11-04, at Piotr's request)

Rewritten for plain language, modelled on The Code: one plain "what happened" sentence per item, quotes cut to where they beat a paraphrase, CVE IDs and versions moved into links, caveats shortened. Facts unchanged (every rephrased number and quote checked against `../../04_review/output/factcheck-report.md`). Before: 18.2 words/sentence, FK grade 11.9, ~3,500 words. After: 12.5 words/sentence, FK 8.8, ~1,700 words. Pre-rewrite text stays in `../../04_review/output/reviewed-draft.md`. WP 34249 updated and verified identical; still draft.
