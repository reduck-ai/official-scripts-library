# Crunchbase: Get Company Funding Rounds

Automatically get Company Funding Rounds on crunchbase.com. Get the full funding history of a company on Crunchbase: the type, date, amount, investor count and lead investors of each round.

- Site: crunchbase.com
- Address: `reduck/crunchbase.com/get_company_funding_rounds`
- Updated: 2026-12-01 (v5)
- Author: Reduck AI (reduck)

## About

Use it to research how a company raised money and who led its rounds. Give it the company's Crunchbase permalink. It needs a browser signed in to Crunchbase.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/crunchbase.com/get_company_funding_rounds`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/crunchbase.com/get_company_funding_rounds
```

## Input

- `permalink` (string, required): Crunchbase permalink slug for the company, e.g. "qonto".

## Output

- `permalink` (string, required)
- `fundingRounds` (array, required)

## FAQ

### What does "Crunchbase: Get Company Funding Rounds" do?

Full funding round history for one company from Crunchbase, by permalink: each round's type, date, amount raised, investor count, and lead investors.

### How do I automatically get Company Funding Rounds on crunchbase.com?

Ask an AI agent connected to Reduck to run reduck/crunchbase.com/get_company_funding_rounds, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crunchbase.com/get_company_funding_rounds

### Is there a crunchbase.com API to get Company Funding Rounds?

You do not need one. "Crunchbase: Get Company Funding Rounds" drives the real crunchbase.com pages in a browser, so it works whether or not crunchbase.com offers an API for this.

### What information do I need to provide?

Required: permalink.

### What does it return?

It returns permalink, fundingRounds.

### Do I need to be logged in to crunchbase.com?

Yes. It acts as you on crunchbase.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for crunchbase.com.

### Does it change anything on crunchbase.com, or only read data?

It only reads. It looks things up on crunchbase.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/crunchbase.com/get_company_funding_rounds, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crunchbase.com/get_company_funding_rounds

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/crunchbase.com/get_company_funding_rounds
