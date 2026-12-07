# Search Glassdoor companies

Automatically search Glassdoor companies on glassdoor.com. Search Glassdoor companies by name and get each match's id, name, logo and website.

- Site: glassdoor.com
- Address: `reduck/glassdoor.com/search_companies`
- Updated: 2026-11-30 (v7)
- Author: Reduck AI (reduck)

## About

Use it to find the Glassdoor id of a company before you read its salaries or reviews. It returns about 10 matches in Glassdoor's own order, so an exact match may not be first. Some logos and websites can be missing. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/glassdoor.com/search_companies`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/glassdoor.com/search_companies
```

## Input

- `query` (string, required): Company name to search, e.g. "Google" or "Goldman Sachs".

## FAQ

### What does "Search Glassdoor companies" do?

Search Glassdoor employers by name. Returns about 10 matches as {employerId, name, shortName, logo, website}, in Glassdoor's own suggestion order; near-name matches are included and an exact match may not be first. logo, website and shortName may be null. Returns [] when nothing matches. No sign-in needed.

### How do I automatically search Glassdoor companies on glassdoor.com?

Ask an AI agent connected to Reduck to run reduck/glassdoor.com/search_companies, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/glassdoor.com/search_companies

### Is there a glassdoor.com API to search Glassdoor companies?

You do not need one. "Search Glassdoor companies" drives the real glassdoor.com pages in a browser, so it works whether or not glassdoor.com offers an API for this.

### What information do I need to provide?

Required: query.

### Do I need to be logged in to glassdoor.com?

No. It only uses pages of glassdoor.com that are reachable without signing in.

### Does it change anything on glassdoor.com, or only read data?

It only reads. It looks things up on glassdoor.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/glassdoor.com/search_companies, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/glassdoor.com/search_companies

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/glassdoor.com/search_companies
