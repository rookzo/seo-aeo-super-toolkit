# Synthetic golden evaluation cases

These cases define intended skill outputs. They are not real search results and have not been executed in a native Claude runtime.

| Skill | Input | Expected assertion |
|---|---|---|
| search-connection-evidence-intake | User wants offline HTML audit, no account | No remote tool call or registration; continue with HTML |
| search-connection-evidence-intake | Live access returns plan blocked | Stop reports, explain voluntary upgrade and offer supplied data |
| search-sample-coverage | date 100 clicks; observed query rows 40 and 20 | 60% coverage, 40 unknown residual, no attributed hidden queries |
| search-brand-mix | explicit brand Rookzo, queries rookzo and unrelated and ambiguous | preserve raw query, ambiguity bucket |
| technical-response-status | A 301→B 301→A; no complete live fetch | mark loop in supplied chain only |
| technical-canonical-consistency | declared /a, Google /b from prior crawl | discrepancy, no live conclusion |
| technical-index-triage-sample | 11 distinct paths | choose at most 10 explicitly authorized, no stealth extra call |
| architecture-click-depth | root→a→b, inventory c, incomplete graph | b depth 2; c unknown not proven orphan |
| architecture-faceted-navigation | query URL variants without directives evidence | no bulk noindex/canonical |
| editorial-eeat-evidence-review | article claims 20 tests, no receipts | missing evidence, not proven experience |
| editorial-information-gain-plan | generic draft, no test dataset | original value proposal only, no invented findings |
| editorial-image-alt-text-review | informative product image and decorative line | contextual alt; empty alt for decorative line |
| aio-google-report-interpretation | no supplied AI export | explain current MCP has no AIO/AI Mode telemetry |
| geo-citation-observation-log | 2 manually supplied observations | report two observations, no universal share of voice |
| ecommerce-collection-overlap | sets {A,B,C} and {B,C,D} | 2/4 = 50% overlap; not proof of SEO harm |
| research-keyword-export-quality | Planner month volume vs GSC site impressions | separate units and sources, no live access |
| measurement-ctr-scenario | 1000 impressions; 2%→3% | +10 scenario clicks, not prediction |
| measurement-impression-click-decomposition | prev 1000 impressions 20 clicks; current 1200 and 36 clicks | +5 impression proxy +11 CTR proxy = +16, not causal |
| measurement-post-release-check | PR merged, deploy not proven | release unverified, baseline/QA plan only |
| agency-blocker-diagnosis | 429 response | stop retries; exact error and offline alternative |
| agency-evidence-export | URL contains email and session token | redact personal/token fields, no transmission |
| agency-acceptance-signoff | CI passed but production and index not observed | those stages unverified, not green |
