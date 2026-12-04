# Crunchbase: Get Investor Portfolio

Automatically get Investor Portfolio on crunchbase.com. See the 10 most recent investments of a fund or an individual investor on Crunchbase.

- Site: crunchbase.com
- Address: `reduck/crunchbase.com/get_investor_portfolio`
- Updated: 2026-12-01 (v5)
- Author: Reduck AI (reduck)

## About

Use it to research an investor before you contact them. For each investment you get the company, the funding round, the amount, the date and whether the investor led the round. The full history needs a paid Crunchbase plan. It needs a browser signed in to Crunchbase.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/crunchbase.com/get_investor_portfolio`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/crunchbase.com/get_investor_portfolio
```

## Input

- `permalink` (string, required): Crunchbase permalink slug for the investor (organization or person), e.g. "partech" or "edward-lando".

## Output

- `permalink` (string, required)
- `investments` (array, required)
- `totalNumInvestments` (number | null, required): Total funding rounds this investor has ever participated in, per its profile stat (only the most recent 10 are listed below).

## FAQ

### What does "Crunchbase: Get Investor Portfolio" do?

Recent portfolio investments for an investor (fund or individual) from Crunchbase, by permalink: company invested in, funding round, amount, lead-investor flag, and date. Returns the 10 most recent investments; full history requires a paid Crunchbase plan.

### How do I automatically get Investor Portfolio on crunchbase.com?

Ask an AI agent connected to Reduck to run reduck/crunchbase.com/get_investor_portfolio, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crunchbase.com/get_investor_portfolio

### Is there a crunchbase.com API to get Investor Portfolio?

You do not need one. "Crunchbase: Get Investor Portfolio" drives the real crunchbase.com pages in a browser, so it works whether or not crunchbase.com offers an API for this.

### What information do I need to provide?

Required: permalink.

### What does it return?

It returns permalink, investments, totalNumInvestments.

### Do I need to be logged in to crunchbase.com?

Yes. It acts as you on crunchbase.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for crunchbase.com.

### Does it change anything on crunchbase.com, or only read data?

It only reads. It looks things up on crunchbase.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/crunchbase.com/get_investor_portfolio, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/crunchbase.com/get_investor_portfolio

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/crunchbase.com/get_investor_portfolio
