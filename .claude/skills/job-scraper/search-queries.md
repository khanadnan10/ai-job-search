# Search Queries for Job Scraper

<!-- SETUP: Customize these queries based on your skills, target roles, and location -->

## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. None ship with AI Job Search: copy the ones for your market from [community-portals](https://github.com/ai-job-search-dev/community-portals) (e.g. `linkedin-search`, `freehire-search` under `portals/global/`), or build one with `/add-portal`. You do **not** need a matching `site:` line below for those CLIs to run.

The `site:` query templates in this file are the **WebSearch fallback** — for portals without a CLI, company career pages, or when a CLI fails.

**Language scope:** write every query category in every language listed in your CLAUDE.md Languages table (typically 1-2, sometimes more). A posting requiring a language you have *not* declared, as a job condition, is excluded before scoring; a posting requiring a *higher level* than you declared in a language you *do* work in is flagged for your own judgment, not excluded — see `04-job-evaluation.md`'s Language Gate, the single source of truth for this rule. Translate each category's keywords rather than machine-translating word-for-word (e.g. "Frontend Developer" -> "Desarrollador Frontend", not a literal word-for-word translation) if you work in more than one language.

## Search Sites

Primary (your market's job boards - scaffold one with `/add-portal`):
- **linkedin.com/jobs** - LinkedIn job listings (filter: India / Bengaluru / Remote, plus Germany, Switzerland, UAE, Canada, USA with sponsorship); also covered by the community `linkedin-search` CLI once installed
- **wellfound.com** - Startup & product engineering roles (Remote / Bengaluru / International)
- **naukri.com** - India's largest general job board (Bengaluru / Remote)
- **instahyre.com** - Product-based & engineering-driven startup roles in India

Secondary (company career pages via Google):
- Direct Google searches with `site:` filters for known target companies

## Query Categories

Queries are grouped by priority. Write **each category in every language from your Languages table** (see Language scope above). Combine each query with your location terms (e.g. your city, region, or metro area) where the site supports it.

Each priority has two kinds of block. **Plain terms** blocks are what the portal CLIs consume: one term per line, one CLI call per term, no `OR`, no `site:` prefix, and no location (the CLI's location flag, or the city in `--query` where that portal's SKILL.md says so, carries it). Quote a multi-word phrase only if the portal's `Query syntax:` line says quoting is honoured. **WebSearch-only** blocks are Google syntax (`site:`, quotes, `OR`) for the fallback path and are never passed to a CLI.

**Organize by function, not job title.** The same underlying work carries different titles across companies and markets (a "Data Scientist" role at one employer may be posted as "Insights Analyst" or "Data Consultant" at another). Name each priority category after the function it covers, and list several plausible job titles as query variants within that category rather than betting an entire priority tier on one exact title string.

### Priority 1: Mobile & Cross-Platform Systems (Flutter / Dart)

These match your strongest and most desired career direction.

#### Plain terms (portal CLIs)

```
Flutter Developer
Flutter Engineer
Mobile Application Engineer
Mobile Software Engineer
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Flutter Developer" India
site:linkedin.com/jobs "Flutter Engineer" Bengaluru OR Remote
site:wellfound.com "Flutter" remote OR Bengaluru
site:naukri.com "Flutter Developer" Bengaluru
```

### Priority 2: BLE / IoT & Hardware-Connected Mobile

These match your domain expertise.

#### Plain terms (portal CLIs)

```
Flutter BLE
Mobile IoT Engineer
Flutter Clean Architecture
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs Flutter BLE OR IoT Bengaluru OR India
site:linkedin.com/jobs "Mobile Engineer" BLE OR IoT remote
site:wellfound.com "Mobile Engineer" IoT OR hardware
```

### Priority 3: General Software Development Engineer (SDE-I)

Adjacent roles you could pivot into.

#### Plain terms (portal CLIs)

```
Software Development Engineer I
SDE-I
Cross-Platform Engineer
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "SDE-I" Flutter OR Mobile Bengaluru OR Remote
site:linkedin.com/jobs "Software Engineer" Dart OR Flutter India
```

### Priority 4: International Sponsored Mobile / Flutter Roles

Wider net for sponsored roles in priority target countries.

#### Plain terms (portal CLIs)

```
Flutter Engineer visa sponsorship
Mobile Engineer relocation
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Flutter" Germany OR Switzerland "visa sponsorship"
site:linkedin.com/jobs "Flutter" UAE OR Canada OR USA
site:wellfound.com "Flutter Engineer" remote
```

## Location Filter

When evaluating results, verify the job location matches your priority tiers:
- Remote – India (Priority 1 - Ideal)
- Bengaluru, India (Priority 2 - Ideal)
- Germany, Switzerland, UAE, Canada, USA with employer visa sponsorship (Priority 3–7 - Acceptable)
- Other Indian cities requiring non-remote relocation (borderline - evaluate compensation/role)
- International roles explicitly stating no visa sponsorship (too far / excluded by Eligibility Gate)

## Language Filter

Your working languages and levels are in CLAUDE.md's Languages table. When filtering scraped results, apply `04-job-evaluation.md`'s Language Gate: a posting requiring a language you haven't declared at all is excluded; a posting requiring a higher level than you declared in a language you do work in is not excluded, flag it clearly instead (see `job-scraper/SKILL.md`'s Step 3 "Quick Fit Assessment" for how the flag surfaces in `/scrape` output). Postings simply *written* in a language you don't work in, that don't require it on the job, are fine.

## Date Filter

Only include jobs posted within the last 14 days, matching `/scrape` Step 1b.3: use a supported recency filter or filter the returned publication dates client-side. A future application deadline does not bypass this discovery window; `/rank` handles deadline expiry and urgency separately after discovery. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape [focus_area]" -> relevant category queries + custom focus-specific queries
