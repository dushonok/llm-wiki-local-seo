# Wiki Index

Catalog of every page in this wiki, one line each. Update this whenever a page is
added or removed (see AGENTS.md §6, Ingest). Grouped by section.

## framework/seo-fundamentals/
**Theoretical foundations** — Conceptual knowledge about how SEO works. These are reference material that inform the tactical pages below, but are not action items themselves. Useful for onboarding, building mental models, and understanding *why* specific tactics matter.

- [technical-seo.md](framework/seo-fundamentals/technical-seo.md) — How search engines crawl, index, and rank; crawlability, indexability, ranking signals, Core Web Vitals; step-by-step "How to Verify Crawlability" audit (robots/noindex → one host + status codes → real HTML → sitemap → full crawl → GSC URL Inspection/Crawl stats); incl. Ahrefs "homepage flagged as orphan page" false-positive explainer + "Canonical from HTTP to HTTPS" real-vs-noise triage (Cloudflare "Always Use HTTPS" fix, HSTS rollout sub-options incl. No-Sniff/`X-Content-Type-Options` explainer, ranking-impact explainer) + www vs. non-www canonicalization (same redirect/backlink-consolidation logic as HTTP→HTTPS) + `Organization`/`sameAs` placement rule (home page only, not every page — sourced from Google's own structured-data docs, corrects earlier reasoning)
- [keyword-research.md](framework/seo-fundamentals/keyword-research.md) — What keyword research is; search volume, intent, difficulty, tools; keyword research process
- [content-optimization.md](framework/seo-fundamentals/content-optimization.md) — How to create content that ranks; relevance, authority, structure; SEO copywriting principles; microsite home page 2,000–3,000 words, thin 150-word pages hit by Nov 2026 core update (Call #64)
- [title-tags.md](framework/seo-fundamentals/title-tags.md) — What title tags are; why they matter for ranking and CTR; best practices and common mistakes

## framework/
General SEO/local SEO knowledge, not tied to a client.

### Technical SEO & AI Optimization
- [five-pillar-local-seo-framework.md](framework/five-pillar-local-seo-framework.md) — Master reference: The foundational 5-pillar framework (Foundation, Entity, Pages, Footprint, Ship & Measure) built from 6 weeks of ranking data on 61 sites + 20 audits; includes schema template, pinned search method, and checklist; every page-one result in the contest had Pillars 2 and 4 complete
- [microsite-contest-brain.md](framework/microsite-contest-brain.md) — Contest Brain map: local `C:\Projects\contest-brain-agent`, remote https://github.com/dushonok/contest-brain-agent.git; two-workspace workflow with vault
- [local-seo-playbook-maverick.md](framework/local-seo-playbook-maverick.md) — Bryan/Jesse combo doctrine: Maverick DEEPR phases, non-negotiables (no AggregateRating on LocalBusiness), claim-before-beg authority tiers, hub interlinking, master build checklist for Claude Code
- [on-site-seo.md](framework/on-site-seo.md) — Content structure recipe (title, lead-in, answer, H2s, entity signals) that ranks fast; incl. meta-description town-list/state-abbreviation guidance; sidebar on small moves vs. waiting for perfection; diagnostic pattern for legal/boilerplate page outranking the service page (noindex + anchor-text fix); diagnostic pattern for ranking-URL flapping between two of your own pages (keyword cannibalization — de-duplicate overlap, check `FAQPage` schema and internal-link relevance before assuming either applies, strengthen the correct page's signals); permanent content-ownership rule splitting location-specific FAQs (own them on the location page) from the sitewide FAQ page (universal questions only)
- [microsite-code-location.md](framework/microsite-code-location.md) — User's live builds at `C:\Projects\website-launchpad`; standing workflow for code-vs-wiki reviews
- [microsite-launch-checklist.md](framework/microsite-launch-checklist.md) — Pre-launch validation checklist (domain, sitemap, canonicals, broken links, schema, mobile, GSC setup); real case study of sitemap domain error; lead capture infrastructure section (Cloudflare D1 + Workers vs. Formspree); FAQ on email setup (Cloudflare Email Routing vs. Google Workspace), GSC footprint privacy, and Cloudflare Workers configuration
- [backlinks.md](framework/backlinks.md) — Social media profiles (YouTube, Reddit, Instagram, Facebook, TikTok) as high-authority backlink sources; platform hierarchy by ROI; implementation process for 12-week backlink stack
- [ai-overviews-local-search.md](framework/ai-overviews-local-search.md) — How AI Overviews reshape local intent; Ask Maps AI outbound calls to businesses (ranking may gate who gets called)
- [ranking-in-ai-overviews-semantics.md](framework/ranking-in-ai-overviews-semantics.md) — Semantic snippet recipe (under 50 words, encyclopedic, bold near top) for featured snippets/PAA/AI Overviews; information retrievability; DataForSEO PAA Sheet scraper (3 levels, ~5 keywords/run)
- [local-seo-checklist.md](framework/local-seo-checklist.md) — 7-part checklist for AI Overviews; GBP Ask Maps automated-call setting + CSR scripts; map-pack note (clicks vs GPS, Jumper; Elliott levers)
- [gbp-creation-strategy.md](framework/gbp-creation-strategy.md) — Google's official GBP rules (eligibility, storefront vs service-area vs hybrid, naming, multi-brand locations, categories, hours; captured 2026-12-05) + two community GBP creation methods (Maps UI, clone + address swap); **needs-review**: the community methods conflict with Google's rules
- [getting-cited-by-ai.md](framework/getting-cited-by-ai.md) — 5 moves to get cited by ChatGPT/Gemini (invisible URLs, social mentions, listicles, expired domains, profiles page); `sameAs` wording corrected to point at the home-page-only placement rule in `technical-seo.md`; Move #1 now links to the ChatGPT Query Fanout Analyzer bookmarklet as the free per-query alternative to DataForSEO; links to ai-visibility-audit-aeo for measurement framework
- [ai-visibility-audit-aeo.md](framework/ai-visibility-audit-aeo.md) — Systematic audit framework for measuring AI visibility, mining the AI's trusted citation sources, and building outreach target lists; 5-step pipeline (prompt generation → LLM collection → classification → target mining → reporting); copyable Claude prompt; ChatGPT vs. Gemini backend differences; pilot run guidance
- [fan-out-queries-and-ais.md](framework/fan-out-queries-and-ais.md) — Why ranking for fan-out queries boosts AIO citations (0.77 correlation); topical authority strategy; Method 1 now has full setup/use instructions for the ChatGPT Query Fanout Analyzer bookmarklet (reads ChatGPT's own backend API for fan-out queries + citations, exports CSV)
- [external-seo-microsite-tactics.md](framework/external-seo-microsite-tactics.md) — 5 external SEO levers for fast-ranking microsites (expired-domain sponsorships, NAP citations, AI-citation targeting, listicles, social proof); citations process, VA delegation, location-page strategy; safe-vs-risky rebuild framework; real case study (launchwithbryan.com); rule against building a separate page for the primary location (home page owns that head term; list it in nav/service-areas/nearby-areas pointing to `/`, omit the self-link on the home page's own copy of the list) and the same rule for the main service page (home page IS the `/locksmith` page; 301 an existing twin to `/`, spend pages on sub-services + other towns) — verified against a live cannibalization bug on a Portland microsite vs. a clean San Diego microsite; metro mosaic, per-state geo splits, logo-only branding, wholesale citations (Calls #63–64); Omega drip-vs-all-at-once conflict flagged needs-review
- [citations-strategy.md](framework/citations-strategy.md) — Citations spectrum (real NAP vs. created address vs. none); strategy by situation; Wikipedia opportunity engine; legal considerations; Web 2.0 vendors; Brave Browser submission for AI visibility; Parasite List framework (102 platforms tagged Seedable/Listing/Review-driven/Earned); LLM citation sources (Forbes/HARO/PR Newswire tiers); doc-hosting parasites; vendor pricing benchmark; diversification execution playbook
- [parasite-ranking-data.md](framework/parasite-ranking-data.md) — Real Oct 12, 2026 microsite contest results: 27 Tier 1 platforms that ranked (Facebook, Clutch, Houzz, BBB, Manta, YouTube, press releases, etc.) vs. 25+ Tier 2 platforms contestants built but never ranked (LinkedIn, Medium, Substack, Yelp, TikTok, etc.); common ranking factors (NAP consistency, sameAs schema, built early + left alone); comparison with Parasite List framework
- [directory-strategy.md](framework/directory-strategy.md) — AI Directories Playbook (9 Skool steps: lean sitemap, Omega tiered indexing, no-GSC footprint option, Stripe tiers $97/$750+/featured); Blueprint Gates 1–5; member wins; Vincent case study; PBN risk (low)
- [reddit-mentions-for-ai-inclusion.md](framework/reddit-mentions-for-ai-inclusion.md) — Seven-step workflow to get mentioned on ranking Reddit threads for AI visibility (discovery operators, qualify, comment style, logging)
- [microsite-qa-reference.md](framework/microsite-qa-reference.md) — 30+ common Q&As on building microsites (keyword research, domain selection, GBP strategy, citations, getting started, cost optimization, hosting); Oct 2026 batch (timeline, Search Console, services/scope, business reuse, selling, phone numbers, doorway pages, international search, anti-spam risk, manual review, experience); microsite contest Day 22 case study (interim, superseded) + Contest #1 final debrief (Call #63: winner 119 pages, ~4,500-word home page, FAQ markup everywhere, socials week one, blog posts mid-contest) + Contest #2 rules (Call #64)
- [ai-reliability-and-context.md](framework/ai-reliability-and-context.md) — Fixing context overload; multi-agent architecture (Paperclip); WikiLLM memory setup; guardrails + version control
- [open-graph-and-metadata.md](framework/open-graph-and-metadata.md) — OG tags aren't a ranking factor; low-priority polish for social CTR + AI/citation fallback

### Strategy & Operations
- [ai-tool-stacks.md](framework/ai-tool-stacks.md) — 14 practical AI/automation stacks (content generation, site building, lead capture, scaling, video + multi-platform distribution, Reddit lead alerts) from community members; includes Google Deep Review QA slot
- [google-deep-review.md](framework/google-deep-review.md) — Google agentic doc review (PAT lineage); QA for audits, briefs, proposals; 2 free reviews/week + alpha API
- [multi-tier-distribution-network.md](framework/multi-tier-distribution-network.md) — Bryan Collins case study: 4-tier SEO network architecture (Foundation/Amplification/Conversion/Core), 102 indexed pages Day 1, 9-platform publishing automation (Dev.to, Hashnode, GitHub, Reddit, Medium, LinkedIn, YouTube, Pinterest, Claude Artifacts), Claude + OpenAI content generation, 3 revenue streams (direct sales + 2 affiliates)
- [niche-selection-strategy.md](framework/niche-selection-strategy.md) — "Niches within niches" framework; 12-minute microsite builds; volume strategy; research-first mindset
- [agency-operations-scaling.md](framework/agency-operations-scaling.md) — Moving from solo doer to system operator; Loom training, boundaries, documentation for delegation
- [pricing-and-deal-structures.md](framework/pricing-and-deal-structures.md) — 11 pricing plays and deal structures (per-lead, retainers, stacking, contracts, hourly design)
- [lead-and-call-buyers.md](framework/lead-and-call-buyers.md) — Pay-per-call / lead buyer networks to sell microsite calls without a direct client (🏘️ = community/REA-mentioned: Polyares, Marketcall, Lead Smart, eLocal, We Provide Leads): Marketcall (registering) + Polyares (on the list, not used yet); eLocal (REA forum, Canada unverified); We Provide Leads (REA + direct solicitor outreach, Canada on page); top 5 researched; check public payout-by-ZIP before building
- [client-selection-filters.md](framework/client-selection-filters.md) — 4 filters to pick clients that stick (expertise respect, review count, volume capacity, niche leverage)
- [sales-and-lead-generation.md](framework/sales-and-lead-generation.md) — 6 approaches + microsite rental short-email structure (low first month, month-to-month), threat-education positioning (lead-gen/fake-site competitors, WHOIS/SERP checks, Blair garage-door video frame), human touch, Maps prospecting, free-trial close, cold email copy, Reddit lead monitoring
- [montreal-maps-cold-outreach.md](framework/montreal-maps-cold-outreach.md) — Nov 2026 Maps field playbook: prospect filters (offline site, KRP-style misalignment, multi-GBP Couvreur de l'Ouest, skip nationals), FR pitch skeleton, receptionist hang-up rule, prospect log with follow-up status
- [client-retention-strategies.md](framework/client-retention-strategies.md) — Relationship strength, visible work proof, service intertwining for long-term retention
- [grey-hat-tactics-and-risks.md](framework/grey-hat-tactics-and-risks.md) — CTR tools (TrafficDominator), GBP driving/route signals (SEO NEO cited), suspension risks; prefer Pillar 2 & 4; contest #2 black-hat debate; AI-text "humanizing" method vs. evidence that thin content, not AI authorship, lost traffic

## clients/

### promold
- [profile.md](clients/promold/profile.md) — ProMold (Nithin), MICRO/IICRC WRT mold remediation, GTA/Mississauga; prospect, GBP claimed 4.9★/28; waiting on callback
- [keywords.md](clients/promold/keywords.md) — Mississauga money terms ~pos 40s; Toronto 1300/mo vol gap vs gtamoldremoval.com
- competitors/
  - [gta-mold-removal-mississauga.md](clients/promold/competitors/gta-mold-removal-mississauga.md) — pack leader ~190 reviews, City Centre pin
- [recommendations.md](clients/promold/recommendations.md) — GBP rhythm + Q&A + site/entity fixes; do not pitch category/services rebuild
- [option-a-plan.md](clients/promold/option-a-plan.md) — GBP-first milestones A1–A11, $1,576 / ~$1,600 flat

### groupe-nova
- [profile.md](clients/groupe-nova/profile.md) — Groupe Nova, residential renovation general contractor (kitchen/bathroom/basement/design), Montreal + Laval/North Shore/South Shore/Montérégie/Lanaudière, WordPress+Elementor bilingual FR/EN site; Google Ads launch planned Feb–March 2027; two service-area lists (brief vs website footer) not yet reconciled
- [keywords.md](clients/groupe-nova/keywords.md) — initial service×area map (no rank-tracker data yet); biggest gap: homepage title has zero keyword/location signal; now also lists Montréal-Est and West Island (from the website footer)
- [recommendations.md](clients/groupe-nova/recommendations.md) — Rue Saint-Denis confirmed as the real GBP address via client screenshot of the live Maps listing (11 reviews, not the 6 an earlier stale aggregator showed); also covers a confirmed P0 bug (the English interior-design-services page renders blank due to a stuck-open phone country-selector), a URL-cleanup item, and a content-depth gap (no location pages, thin page copy)
- [4-week-plan.md](clients/groupe-nova/4-week-plan.md) — initial fixed-price audit project on the owner's own estimates (40.5h, 2026-10-19): Wk1 audit + broken page + duplicate homepage + titles/meta → Wk2 GBP alignment, alt text, schema, review-request process → Wk3 directories + English URL cleanup + re-crawl → Wk4 keyword research + report; low-priority items (author archives, HSTS, GBP photos/Q&A, image compression, posting plan) parked in ongoing maintenance
- [monthly-support.md](clients/groupe-nova/monthly-support.md) — draft retainer after the audit, on the owner's estimates sheet ($35/h): $600/month for 3 months (51.2h: homepage Montreal, service pages, forms, GBP catch-up, 6 regional Google Ads landing pages, 5 SEO location pages) then $300/month; Google Ads launch Feb–March 2027 impact, embedded-forms plan, and the open client question on service-area pages

### rank-and-rent
- [profile.md](clients/rank-and-rent/profile.md) — not an outside client: the user's own lead-gen microsites with no paying client yet; lead PII stays in the CRM
- microsites/
  - [septic-tank-inspection-wilmington-nc.md](clients/rank-and-rent/microsites/septic-tank-inspection-wilmington-nc.md) — septic tank inspection Wilmington NC (+17 towns), live; `no-contractor`, first lead `received` (perc test, Boiling Spring Lakes, 2026-11-29)

### sedlacik-studio

- [profile.md](clients/sedlacik-studio/profile.md) — Sedlacik Studio, photography studio (Montreal area), Squarespace 7.1 site, GBP pin Laval, 5.0 from 10 reviews; potential pro bono client, not onboarded, no agreement
- [recommendations.md](clients/sedlacik-studio/recommendations.md) — GBP-first gap analysis: name/phone mismatch, empty meta description, no H1s, generic WebSite schema only, "my gallery" title; baseline and written agreement before work

### tipicita-kinesio
- [profile.md](clients/tipicita-kinesio/profile.md) — Emmanuelle Mesnard, kinésiologue + coach de vie, relocated Eysines/Mérignac → Le Bouscat (19 Aug 2026); 47 Google + 73 Résalib reviews, all 5.0
- [keywords.md](clients/tipicita-kinesio/keywords.md) — 15 keywords tracked; top priority: `coach de vie le bouscat` (already #1) and `kinésiologue le bouscat` (dense local competition)
- competitors/
  - [mr-kinesiologue.md](clients/tipicita-kinesio/competitors/mr-kinesiologue.md) — Marion Reynaud, +70 reviews, review-volume leader in Le Bouscat kinésiologue niche
  - [aude-coue.md](clients/tipicita-kinesio/competitors/aude-coue.md) — Aude Coué, same street as Tipicita's new address, two-location model (Le Bouscat + Blaye)
  - [bonjourlebonheur-nina-peret.md](clients/tipicita-kinesio/competitors/bonjourlebonheur-nina-peret.md) — Nina Peret, lowest review volume of the four, low priority
- [recommendations.md](clients/tipicita-kinesio/recommendations.md) — top open recommendation: fix stale `LocalBusiness` schema on homepage still listing old Eysines address
- [90-day-plan.md](clients/tipicita-kinesio/90-day-plan.md) — phased execution tracker (Oct 8 2026 – Jan 6 2027): Wk1-2 NAP/schema fixes → Wk3-6 on-page signals → Wk7-10 content/coach-de-vie push → Wk11-13 measure

### montreal-makers-pro-bono
- [outreach-list.md](clients/montreal-makers-pro-bono/outreach-list.md) — not one client: Dec 2026 pro bono outreach list: 77 Montréal makers (food, artists, craft/gift) scored and grouped by offer (16 GBP + website, 8 eligibility check, 10 GBP creation if eligible, 25 website only, 17 ask first, 1 out of scope)

<!--
Template for a new client block once one exists:

### <client-slug>
- [profile.md](clients/<client-slug>/profile.md) — one-line business summary
- [keywords.md](clients/<client-slug>/keywords.md) — one-line: # of keywords tracked, top priority
- competitors/
  - [<competitor-slug>.md](clients/<client-slug>/competitors/<competitor-slug>.md) — one-line takeaway
- [recommendations.md](clients/<client-slug>/recommendations.md) — one-line: top open recommendation
- microsites/
  - [<microsite-slug>.md](clients/<client-slug>/microsites/<microsite-slug>.md) — one-line: target keyword/location, status
-->
