# AGENTS.md — Local SEO LLM Wiki

This file is the schema for this wiki. It follows the pattern Karpathy describes
(https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): a persistent,
compounding knowledge base rather than RAG-over-static-docs. Read this file in full
before doing anything else in this vault.

## 1. Purpose

This vault is the working memory for local SEO client work: SEO research, local SEO
research, and local SEO optimization (including microsites) with one explicit goal —
**rank a given client's site (or a purpose-built microsite) for given keywords in a
given location.** Every page in `wiki/` should exist because it moves a client's
site or microsite closer to ranking, or because it's reusable knowledge that will
speed up the *next* client.

## 2. The three layers

```
raw/        Immutable source-of-truth. Never edit files here — only add.
wiki/       Distilled, interlinked knowledge. This is what you (the LLM) read
            and write. Every page here should trace back to something in raw/.
templates/  Reusable HTML/CSS/JSON skeletons — the output layer. Content briefs
            written in wiki/ get built into real pages using these.
```

**Rule: never edit or delete anything in `raw/`.** If a raw source turns out to be
wrong or outdated, note that in the relevant wiki page (with a link back to the
stale source) rather than touching the source. If the user wants a raw file
corrected, that's their call, not an automatic action.

**Rule: `wiki/` is the only layer you actively maintain.** Every ingest, query,
status, lint, onboarding, or brief operation reads and writes here.

**Rule: `templates/` is structural, not content.** Templates hold skeletons and
schemas (HTML/CSS/JSON). Actual client copy lives in `wiki/` as a content brief
first, then gets built into a page using a template.

## 3. Folder structure

```
raw/
  framework/                General SEO/local SEO reference material you're
                             feeding in: methodology docs, ranking-factor
                             research, on-site structure requirements,
                             link-building guides, checklists.
  clients/
    <client-slug>/           Everything client-specific and unedited:
                             competitor site captures/crawls, keyword & SERP
                             exports (rank trackers, Ahrefs/SEMrush), brand
                             docs, briefs the client gave us.

wiki/
  index.md                  Catalog of every page in the wiki. Kept current
                             on every ingest.
  log.md                    Append-only history of every ingest / query / status /
                              lint / onboard / brief operation.
  framework/                 Distilled, general-purpose SEO knowledge — not
                             tied to one client. This is what makes every new
                             client faster than the last one.
    on-site-seo.md
    backlinks.md
    local-seo-checklist.md
  clients/
    <client-slug>/
      profile.md             Business info, brand voice/constraints, target
                              locations, goals, target keywords at a glance.
      keywords.md             Keyword targets mapped to location + intent +
                              priority + current status.
      competitors/
        <competitor-slug>.md  One page per competitor analyzed for this client.
      recommendations.md     On-page SEO recommendations / gap analysis for
                              the client's existing site.
      microsites/
        <microsite-slug>.md  Status, target keyword/location, content brief,
                              lead-tracking status, and contractor assignment
                              for a microsite built for this client.

templates/
  pages/       Single-page HTML/CSS skeletons (e.g. a local-service landing page).
  sections/    Reusable section partials (hero, service-area map, reviews, FAQ, NAP block).
  sites/       Whole-microsite skeletons (multi-page structure, nav, sitemap shape).
  schemas/     JSON schemas that a content brief in wiki/ must conform to before
               it can be built into a page (see templates/schemas/microsite-brief.schema.json).
```

`raw/clients/<slug>/` and `wiki/clients/<slug>/` are created the first time that
client is onboarded (see §7). Don't pre-create empty client folders speculatively.

## 4. Slugs and naming

- Client slug: lowercase kebab-case business name, e.g. `acme-plumbing-co`. Use the
  same slug under `raw/clients/`, `wiki/clients/`, and anywhere else the client is
  referenced. Don't rename a slug once created — if the business is renamed, add the
  new name to that client's `profile.md` instead.
- Competitor slug: lowercase kebab-case domain or business name, e.g. `rival-plumbing-co`.
- Microsite slug: lowercase kebab-case `<service>-<location>`, e.g.
  `emergency-plumber-scarborough`.
- Dates: ISO `YYYY-MM-DD` everywhere (frontmatter, log entries, filenames when a date
  is part of the name).

## 5. Page frontmatter

Every page in `wiki/` (except `index.md` and `log.md`) starts with frontmatter:

```yaml
---
type: client-profile | keyword-map | competitor | recommendation | microsite-brief | framework
client: <client-slug> | none
status: draft | active | needs-review | archived
updated: YYYY-MM-DD
sources: [raw/clients/<slug>/..., raw/framework/...]
---
```

`sources` is mandatory whenever the page is derived from something in `raw/` —
this is what keeps the wiki traceable back to source-of-truth instead of becoming
an LLM's unverifiable opinion. A page synthesizing multiple sources lists all of them.

### Microsite frontmatter

For pages with `type: microsite-brief`, add these fields to the standard
frontmatter:

```yaml
microsite_status: no-contractor | contractor-assigned | contractor-lost
first_lead_status: none | received | responded | closed | lost
second_lead_status: none | received | responded | closed | lost
contractor_name: ""
contractor_contact: ""
contractor_assigned_date: ""
contractor_lost_date: ""
contractor_notes: ""
```



Rules:

- A newly created microsite defaults to:

```yaml
microsite_status: no-contractor
first_lead_status: received
second_lead_status: none
```

- A newly created microsite is assumed to have already received its first
  lead. Therefore, `first_lead_status` defaults to `received`.
- `none` means that no lead has yet been received for that lead slot.
- Use `contractor-assigned` only after a contractor has been assigned.
- Use `contractor-lost` only after a previously assigned contractor is no
  longer active or the assignment has ended.
- `first_lead_status` and `second_lead_status` are independent of
  `microsite_status`.
- Do not infer a lead status from the microsite status; update only the field
  that actually changed.
- When contractor information changes, update the relevant contractor fields
  and record the change in the Contractor history table.
- When `microsite_status` changes to `contractor-assigned`,
  `contractor_name`, `contractor_contact`, and `contractor_assigned_date`
  must be completed.
- When `microsite_status` changes to `contractor-lost`,
  `contractor_lost_date` must be completed.
- When a contractor is lost, retain the existing contractor name and contact
  information for historical reference; do not clear those fields.

### Microsite lead tracking

Every `type: microsite-brief` page must include a `## Lead tracking` section
after its content brief.

```md
## Lead tracking

Current status:

- Microsite status: `no-contractor`
- First lead: `received`
- Second lead: `none`
- Assigned contractor: none

### Lead history

| Date | Event | Details | Source |
|---|---|---|---|
| YYYY-MM-DD | Microsite created | Default status set to `no-contractor`; first lead recorded as `received`; second lead set to `none`. |  |

### Contractor history

| Date | Event | Contractor | Details |
|---|---|---|---|
```

Rules:

- Append new events; do not overwrite or delete historical rows.
- Use one row per status change.
- Use ISO dates: `YYYY-MM-DD`.
- Link to the raw source, client instruction, or pipeline file that caused
  the change where applicable.
- If a contractor is assigned, update the frontmatter and add a
  contractor-history row.
- If a contractor is lost, set `microsite_status: contractor-lost`, complete
  `contractor_lost_date`, and add a contractor-history row.
- Do not change `first_lead_status` or `second_lead_status` after creation
  unless the user reports an actual lead event.
- Exception: a newly created microsite defaults to
  `first_lead_status: received`, because the first lead is considered
  received at microsite creation.
- The first and second leads are separate lead slots. Do not overwrite first-lead
  history when recording a second lead.

## 6. Operations

Start every entry in `wiki/log.md` with a greppable header:

`## [YYYY-MM-DD] <op> | <short title> [| agent: <agent-or-platform>]`

where `<op>` is one of `ingest`, `query`, `status`, `lint`, `onboard`, or
`brief`.

Example:

```md
## [2026-12-02] status | Emergency plumber Scarborough — first lead responded | agent: Claude
```

### Ingest
Triggered when the user adds something to `raw/` (or pastes/describes something
that should be saved there first) and wants it folded into the wiki.
1. Read the raw source in full.
2. Identify what wiki page(s) it affects — an existing page to update, or a new
   page to create. Prefer updating an existing page over creating a near-duplicate.
3. Discuss the key takeaways with the user before writing, if the source is
   substantial or the implications aren't obvious (e.g. "this competitor capture
   shows they have dedicated location pages for all 12 service areas — should I
   flag this as a gap in acme-plumbing-co's recommendations.md?").
4. Write/update the wiki page(s), with `sources` pointing at the new raw file(s).
5. Update `wiki/index.md` if a page was added.
6. Append an entry to `wiki/log.md`.

### Query
Triggered when the user asks a question.
1. Check `wiki/index.md` for relevant pages before searching blindly.
2. Synthesize an answer from wiki pages, citing which page(s) it came from.
3. If answering required connecting facts that aren't already cross-linked in the
   wiki (e.g. a pattern across three competitor pages), consider whether that
   synthesis is worth filing back as a new or updated wiki page — that's how the
   wiki compounds instead of re-deriving the same answer next time.

### Status
Triggered when the user reports a change in a microsite's lead, contractor,
or overall status.

1. Identify the affected microsite page:
   `wiki/clients/<client-slug>/microsites/<microsite-slug>.md`.
2. Re-read the page and its current frontmatter before editing.
3. Update only the fields that actually changed.
4. Append a dated row to **Lead history** for a lead-status change.
5. Append a dated row to **Contractor history** for a contractor assignment,
   replacement, or loss.
6. Update the page's `updated` field.
7. Append an entry to `wiki/log.md` using the `status` operation.
8. If the change conflicts with an existing status or creates an unclear
   sequence, ask the user before writing.

Valid status values:

- `microsite_status`: `no-contractor`, `contractor-assigned`, `contractor-lost`
- `first_lead_status`: `none`, `received`, `responded`, `closed`, `lost`
- `second_lead_status`: `none`, `received`, `responded`, `closed`, `lost`

Default for a newly created microsite:

- `microsite_status: no-contractor`
- `first_lead_status: received`
- `second_lead_status: none`

### Lint
Run periodically, or when asked ("lint the wiki", "check <client> for gaps"):
1. Look for contradictions between pages (e.g. `keywords.md` targets a keyword
   `recommendations.md` doesn't address).
2. Flag stale pages — `status: active` pages not `updated` in a long time, or pages
   whose `sources` predate a newer raw capture on the same topic.
3. Flag orphan pages — not linked from `index.md` or any other page.
4. Flag missing cross-references — e.g. a competitor page mentioning a keyword that
   isn't in the client's `keywords.md`.
5. Check for internal links whose target file does not exist.
6. Check for internal links whose heading anchor does not exist.
7. Check for duplicate or overlapping topic pages.
8. Check for archived pages still presented as active in `wiki/index.md`.
9. Check for pages that cite `raw/` sources that no longer exist at the
   listed path.
10. Check microsite pages whose frontmatter lead or contractor status has no
    matching dated row in its Lead tracking history.
11. Report findings to the user rather than silently "fixing" them, unless the fix
    is unambiguous (e.g. adding a missing index.md entry).

## 7. Onboarding a new client

1. Create `raw/clients/<client-slug>/` and `wiki/clients/<client-slug>/`.
2. Ingest whatever the client/brand brief is into `wiki/clients/<client-slug>/profile.md`.
3. As keyword research, competitor captures, and SERP data come in, ingest each
   into `keywords.md`, `competitors/<slug>.md`, etc.
4. Once there's enough to act on, produce the deliverable the user asked for:
   `recommendations.md` (on-page SEO recs, competitor gap analysis) and/or
   `microsites/<slug>.md` (content brief conforming to
   `templates/schemas/microsite-brief.schema.json`) that a template in `templates/`
   can be built from.
5. When creating a new microsite page, log the creation using the `brief`
operation, not `status`. Use `status` only for subsequent lead, contractor,
or microsite-status changes.

## 8. Deliverables this wiki exists to produce

- On-page SEO recommendations for a client's existing site → `recommendations.md`.
- Competitor gap analysis and local SEO checklists (GBP, citations, NAP) → same file,
  or split into `competitors/` + a checklist section if it gets long.
- Microsite content briefs/outlines that feed `templates/` → `microsites/<slug>.md`,
  conforming to `templates/schemas/microsite-brief.schema.json`.
- Microsite lead and contractor tracking → status fields and dated history in
  `wiki/clients/<client-slug>/microsites/<microsite-slug>.md`.

When producing any of these, always link back to the wiki pages (and ultimately raw
sources) the recommendation is based on — no unsourced claims about a competitor or
a keyword's difficulty.

## 9. Open questions / not yet decided

- Whether framework pages (`wiki/framework/`) get a lint pass for staleness against
  evolving Google algorithm guidance — revisit once there's enough framework content
  to matter.


## 10. Multi-agent use

This wiki may be maintained by more than one AI agent or platform, including
Claude, Grok, Cursor Composer, Codex, and other compatible agents. This file
is the shared schema. Do not substitute another platform’s defaults, formatting
habits, or general SEO advice for these rules.

### Before any operation

- Assume another agent may have changed the wiki since the last session.
- Re-read this file, `wiki/index.md`, `wiki/log.md`, and any page you are
  about to edit immediately before editing it.
- Do not rely on a prior session’s memory of a page’s current contents.
- If this file, `wiki/index.md`, or a client page appears inconsistent with
  the current wiki, report the inconsistency before making unrelated changes.

### Concurrent use

- Do not make concurrent writes to this repository.
- Run only one `ingest`, `query`, `status`, `lint`, `onboard`, or `brief`
  operation at a time.
- Do not run two agents’ ingest jobs, bulk edits, or lint passes against
  the same wiki simultaneously.
- If this repository is version-controlled with Git and a merge conflict
  occurs, stop and ask the user to resolve it. Do not automatically choose
  between conflicting versions.

### Cross-agent consistency

- Follow the folder structure, slug rules, frontmatter schema, linking
  conventions, and logging conventions in this file exactly.
- Do not introduce platform-specific frontmatter fields, status values,
  heading styles, citation formats, or file-naming conventions.
- Do not import SEO advice, writing preferences, or “best practices” from
  another model, platform, or external source unless they are supported by
  a source in `raw/` or clearly labeled as an open question.
- Treat `raw/` as immutable. Never edit, rename, delete, or overwrite files
  in `raw/`.
- Treat `wiki/` as the maintained knowledge layer.
- Treat `templates/` as structural skeletons, not a place to store client
  copy or SEO recommendations.

### Conflict handling

- Use the existing conflict rules in this file.
- Do not silently overwrite, delete, or demote existing wiki content.
- Before replacing an `active` claim, recommendation, keyword target, or
  competitor assessment, check whether the new evidence actually supersedes
  the old evidence.
- If sources or pages conflict:
  1. State that a conflict exists.
  2. Preserve the relevant existing claim and the new claim.
  3. Link both sources.
  4. Set the affected page or section to `needs-review` when the conflict
     is material or unresolved.
  5. Ask the user to resolve material conflicts when possible.
- If approval is unavailable, do not delete or replace disputed content.
  Mark the page `needs-review` and report the conflict.

### After any operation

- Update `wiki/index.md` when a page is added, renamed, archived, or merged.
- Update the `updated` field on materially changed pages.
- Where feasible, verify that internal Markdown links and heading anchors
  resolve correctly.
- Ensure every new page is linked from `wiki/index.md` or another reachable
  wiki page.
- When a microsite lead or contractor status changes, verify that the
  relevant dated history row was added.
- At the end of the operation, report:
  - Files created, updated, renamed, archived, or merged
  - A concise summary of what changed and why
  - New or unresolved conflicts
  - Pages marked `needs-review`
  - Any broken links, missing index entries, or schema deviations found

### Change history

- Append every operation to `wiki/log.md` using the format defined in §6.
- Include the agent or platform name in the log entry, for example:
  `## [YYYY-MM-DD] ingest | Acme Plumbing competitor capture | agent: Claude`
- If this repository is version-controlled with Git, commit after each
  completed operation with a message identifying the operation and source.
- Do not use Git history as a substitute for `wiki/log.md`; the log records
  the wiki operation, while Git records file-level changes.