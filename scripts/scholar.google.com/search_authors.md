# Google Scholar unofficial API: search authors

Automatically search authors on scholar.google.com. Search Google Scholar author profiles by name or keywords, with each author's affiliation, interests and citation count.

- Site: scholar.google.com
- Address: `reduck/scholar.google.com/search_authors`
- Updated: 2026-12-01 (v6)
- Author: Reduck AI (reduck)

## About

Use it to find researchers in a field. For each author you get the name, affiliation, verified email domain, interest tags and total citations. A cursor lets you get the next page. It needs a browser signed in to Google.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/scholar.google.com/search_authors`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/scholar.google.com/search_authors
```

## Input

- `query` (string, required): Author name or keywords, as typed into Google Scholar's author search.
- `cursor` (string, optional): Opaque pagination cursor from a previous call's nextCursor. Omit for the first page.

## Output

- `authors` (array, required)
- `nextCursor` (string | null, required): Pass as `cursor` to fetch the next page. null when this is the last page.

## FAQ

### What does "Google Scholar unofficial API: search authors" do?

Search Google Scholar's author (Profiles) directory by name/keywords. Returns each matching author's id, name, affiliation, verified-email domain, interest tags, and total cited-by count, plus a cursor for the next page.

### How do I automatically search authors on scholar.google.com?

Ask an AI agent connected to Reduck to run reduck/scholar.google.com/search_authors, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/scholar.google.com/search_authors

### Is there a scholar.google.com API to search authors?

You do not need one. "Google Scholar unofficial API: search authors" drives the real scholar.google.com pages in a browser, so it works whether or not scholar.google.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: cursor.

### What does it return?

It returns authors, nextCursor.

### Do I need to be logged in to scholar.google.com?

Yes. It acts as you on scholar.google.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for scholar.google.com.

### Does it change anything on scholar.google.com, or only read data?

It only reads. It looks things up on scholar.google.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/scholar.google.com/search_authors, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/scholar.google.com/search_authors

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/scholar.google.com/search_authors
