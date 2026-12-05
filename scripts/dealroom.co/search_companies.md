# Dealroom: Search Companies

Automatically search Companies on dealroom.co. Get startups and companies from Dealroom by technology, industry, location and launch year, with funding and valuation.

- Site: dealroom.co
- Address: `reduck/dealroom.co/search_companies`
- Updated: 2026-11-30 (v13)
- Author: Reduck AI (reduck)

## About

Use it for market research or to find companies in a sector. Each result gives the tagline, growth stage, funding, valuation, industries and headquarters. A free Dealroom account sees only a few results per search, and Dealroom limits searches per day.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dealroom.co/search_companies`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dealroom.co/search_companies
```

## Input

- `limit` (integer, optional): Max companies to return. Dealroom returns only a handful of raw results per search regardless of this value on free/registered accounts (observed cap: 6).
- `industry` (string, optional): Industry keyword to filter by, matched against Dealroom's own industry tags, e.g. "fintech", "health" (not "healthtech" — Dealroom's tag for that space is "health").
- `technology` (string, optional): Technology keyword to filter by, e.g. "artificial intelligence", "blockchain" (matched against Dealroom's technology tags).
- `locationSlug` (string, optional): Dealroom HQ location slug: lowercase, underscores for spaces, e.g. "france", "germany", "united_states", "united_kingdom", "san_francisco". A slug Dealroom does not know returns total 0 and no items; not every city name is a Dealroom slug ("london" and "berlin" return none).
- `launchYearMax` (integer, optional): Only include companies founded in or before this year.
- `launchYearMin` (integer, optional): Only include companies founded in or after this year.

## Output

- `items` (array, required)
- `total` (integer | null, optional): Total matching companies reported by Dealroom for this filter combination.
- `complete` (boolean, optional): False when limit stopped the list before the end of what Dealroom returned for this search.

## FAQ

### What does "Dealroom: Search Companies" do?

Search Dealroom's company database by technology, industry, HQ location and launch year. Returns each match's tagline, growth stage, funding, valuation, industries and HQ. Free/registered Dealroom accounts see a small number of results per search (observed cap: 6), sorted by Dealroom's own ranking, and are subject to Dealroom's daily search-view limit.

### How do I automatically search Companies on dealroom.co?

Ask an AI agent connected to Reduck to run reduck/dealroom.co/search_companies, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dealroom.co/search_companies

### Is there a dealroom.co API to search Companies?

You do not need one. "Dealroom: Search Companies" drives the real dealroom.co pages in a browser, so it works whether or not dealroom.co offers an API for this.

### What information do I need to provide?

Optional: limit, industry, technology, locationSlug, launchYearMax, launchYearMin.

### What does it return?

It returns items, total, complete.

### Do I need to be logged in to dealroom.co?

No. It only uses pages of dealroom.co that are reachable without signing in.

### Does it change anything on dealroom.co, or only read data?

It only reads. It looks things up on dealroom.co and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dealroom.co/search_companies, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dealroom.co/search_companies

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dealroom.co/search_companies
