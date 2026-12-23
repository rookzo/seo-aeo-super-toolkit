For live calls, use exact authorized property ID returned by `seo_sites`; if already selected and verified, reuse it, otherwise one access check. Dates YYYY-MM-DD inclusive, max 90 calendar days; final default is 28 days ending three days ago. Report grouping must be date/query/page/country/device; supported search surface web/image/video/news/discover; limit 1–250. Reuse identical results, never loop or increase limits to evade quota. On auth/plan/error/429: stop, explain the actual issue, offer offline work instead. Do not call the connector unless live evidence is requested and material.

### none
No connector call needed. Analyze supplied evidence; request a minimal missing excerpt if necessary.

### sites
If and only if the user requests live connected data, call `seo_sites({})` once unless fresh same-account results exist. Read actual shared-property, connection and plan status. Never assume that an accessible property is the one the user intends. If blocked, stop live calls and provide one relevant setup link; continue offline if user supplies evidence.

### optional-inspect
Use supplied evidence first. If the user explicitly asks last-known Google indexing evidence for one authorized property path, optionally call `search_console_inspect_url({site,path})` once after property access is established; use a leading slash path without query/fragment, maximum 700 chars. Do not imply a live fetch; domain-property inspection resolves its HTTPS root.

### inspect
Use supplied canonical/inspection evidence if present, otherwise on request call `search_console_inspect_url({site,path})` for one authorized property path. Each call is a quota unit. Use a leading slash path without query/fragment and max 700 chars. Google index status reflects last known state, not live fetch.

### batch
Use a supplied inspection export as the default alternative. If live evidence is expressly requested, call `search_console_index_status({site,paths})` once with 1–10 unique authorized paths, each beginning slash without query/fragment and up to 700 chars. Each URL consumes a quota unit; never default to ten merely because allowed.

### sitemaps
Use supplied sitemap status evidence or, on request, `search_console_sitemaps({site})` once; report actual errors/warnings and dates. The report is not a URL membership or indexed-page count.

### optional-query
Use supplied evidence first; if the decision needs user-requested live GSC query evidence, call `search_console_report({site,group_by:"query",surface:"web",start,end,limit:25})` once after checking property access, with a completed date window (up to 90 days). Optional `contains` is literal, not regex.

### optional-country
Use supplied evidence first; if connected GSC is requested, one `search_console_report({site,group_by:"country",surface:"web",start,end,limit:25})` call after selecting the property; keep scope and window intact.

### optional-opportunities
Use supplied rows first. If the user asks for live evidence, select one type supported by `seo_opportunities({site,type,start,end,min_impressions})` from striking_distance, low_ctr, decaying_pages, cannibalization, traffic_drop or landing_pages. One report only; read exact returned semantics (for decaying_pages, threshold is previous clicks rather than impressions).

### report:date
Use supplied daily report where available. If requested live, `search_console_report({site,group_by:"date",surface:"web",start,end,limit:90})` once after access check; up to 90 days; never fill unknown dates with zero.

### report:query
Use supplied query rows where available. If requested live, `search_console_report({site,group_by:"query",surface:"web",start,end,limit:50})` once after access check; top-row data bounded by limit and anonymization.

### report:country
Use supplied group data or one user-requested live `search_console_report({site,group_by:"country",surface:"web",start,end,limit:25})` after access check; preserve country group key.

### report:device
Use supplied group data or one requested live `search_console_report({site,group_by:"device",surface:"web",start,end,limit:10})` after access check.

### report:date;report:query
Use supplied matched reports if possible. If live is requested, exactly two calls after access check: `search_console_report({site,group_by:"date",surface:"web",start,end,limit:90})` and same window with `group_by:"query",limit:50`. No repeated expansion to bypass sampling or quota.

### report:web;report:video
Use supplied reports for the two requested surfaces. If requested live, call `search_console_report({site,group_by:"date",surface,start,end,limit:90})` for each selected supported surface, at most two (web,image,video,news,discover permitted). Surface names are not arbitrary. No AI Overviews surface.
