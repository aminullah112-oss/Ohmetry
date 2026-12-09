# SEO activity log

Manual off-site work (backlinks, directories, outreach). Automated jobs log to `docs/seo/` JSON files and the workflow logs (see `docs/SEO-OPERATIONS.md`).

Status values: **published** (live page reported), **verified** (link confirmed by `npm run backlinks`), **queued** (awaiting the site's review), **blocked** (could not be completed), **rejected**.

## 2026-12-09 — directory submissions

| Site | Type | URL / reference | Status | Link verified | Indexed (Google) | Notes |
|---|---|---|---|---|---|---|
| MeWebLink | General web directory | https://meweblink.com/site/11482-ohmetry-com/ | published | not yet | not yet checked | Homepage URL + description of the free calculators (cable sizing, voltage drop, short circuit) |
| Zearches | General directory, Software/SaaS category | https://zearches.com/site/software-saas/ohmetry-com-3123ea2d67 | published | not yet | not yet checked | Same description |
| Launching Next | Startup / product launch directory | Submission ref. 197517 | queued | — | — | Free tier; manual editorial review, stated wait about 4 months. No public URL yet |
| Brownbook | Business directory | https://www.brownbook.net/ | blocked | — | — | Needs an account (name, email, password) and a CAPTCHA |
| 10015.io | Product finder | https://10015.io/product-finder/submit | blocked | — | — | Needs a signed-in account; the existing sign-in was not recognised |

Paid placements or upgrades: none.

Totals: 2 published, 1 queued, 2 blocked.

### Follow-up

| Due | Action |
|---|---|
| 2026-12-16 | Verify both published links with `npm run backlinks` (from a machine that can reach the hosts); record `rel` (follow / nofollow / ugc). |
| 2026-12-23 | Check Google indexing of both listing pages (URL search in Google, or Google's own tools). Directory pages often stay unindexed; record the result either way. |
| Monthly from 2027-01 | Check Launching Next ref. 197517 for a decision; add the public URL when it appears. |
| Open | Brownbook and 10015.io need a person to create or sign in to an account. Low priority: general directories. |

### Assessment

General directories add little topical authority and are often nofollow or unindexed. Priority stays on links from electrical engineering resource pages, engineering communities, university or training course reading lists, and tool round-ups where a calculator answers the page's question.
