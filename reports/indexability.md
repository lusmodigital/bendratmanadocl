# Indexability Audit

- Site: `local`
- Date: 2026-12-10
- Near-duplicate cutoff: 0.75
- Scope: tracked `.html` files (repo is source of truth)

## Summary

| Metric | Count |
|---|---:|
| Pages | 18 |
| WORTHY | 4 |
| FIX-FIRST | 0 |
| NOT-INDEXABLE | 14 |
| Hard failures | 14 |

## Per-page

| URL | Score | Verdict | Failing checks |
|---|---:|---|---|
| `/` | 86 | WORTHY | sitemap, meta_description, structured_data |
| `/about/` | 82 | WORTHY | sitemap, word_count, meta_description, structured_data |
| `/category/uncategorized/` | 70 | NOT-INDEXABLE | canonical, sitemap, click_depth, meta_description, structured_data |
| `/category/uncategorized/page/2/` | 66 | NOT-INDEXABLE | canonical, sitemap, click_depth, word_count, meta_description, structured_data |
| `/cdn-cgi/l/email-protection/` | 60 | NOT-INDEXABLE | robots_meta, canonical, sitemap, word_count, meta_description, structured_data |
| `/contact-2/` | 82 | WORTHY | sitemap, word_count, meta_description, structured_data |
| `/kawat-bendrat-bunaken` | 61 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, meta_description, structured_data |
| `/kawat-bendrat-bunaken-kepulauan` | 57 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, meta_description, structured_data |
| `/kawat-bendrat-malalayang` | 61 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, meta_description, structured_data |
| `/kawat-bendrat-mapanget` | 61 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, meta_description, structured_data |
| `/kawat-bendrat-paal-dua` | 61 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, meta_description, structured_data |
| `/kawat-bendrat-sario` | 61 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, meta_description, structured_data |
| `/kawat-bendrat-singkil` | 61 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, meta_description, structured_data |
| `/kawat-bendrat-tikala` | 61 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, meta_description, structured_data |
| `/kawat-bendrat-tuminting` | 61 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, meta_description, structured_data |
| `/kawat-bendrat-wanea` | 61 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, meta_description, structured_data |
| `/kawat-bendrat-wenang` | 61 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, meta_description, structured_data |
| `/services/` | 86 | WORTHY | sitemap, meta_description, structured_data |
