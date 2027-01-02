# List BSTN sale deals

Automatically list BSTN sale deals on bstn.com. Lists the reduced products of the BSTN sneaker and streetwear shop (German EU store, prices in EUR) from its sale pages, with the price, the struck-through price and the discount badge, and the sale sections it offers (men, women, kids) in tabs. Pass a tab id to read that section; without one it reads the men's sale page.

- Site: bstn.com
- Address: `reduck/bstn.com/list_deals`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bstn.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bstn.com/list_deals
```

## Input

- `tab` (string, optional): A tab id from this script's tabs: men, women or kids.
- `limit` (integer, optional)

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `currency` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List BSTN sale deals" do?

Lists the reduced products of the BSTN sneaker and streetwear shop (German EU store, prices in EUR) from its sale pages, with the price, the struck-through price and the discount badge, and the sale sections it offers (men, women, kids) in tabs. Pass a tab id to read that section; without one it reads the men's sale page.

### How do I automatically list BSTN sale deals on bstn.com?

Ask an AI agent connected to Reduck to run reduck/bstn.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bstn.com/list_deals

### Is there a bstn.com API to list BSTN sale deals?

You do not need one. "List BSTN sale deals" drives the real bstn.com pages in a browser, so it works whether or not bstn.com offers an API for this.

### What information do I need to provide?

Optional: tab, limit.

### What does it return?

It returns tab, tabs, deals, currency, total_results.

### Do I need to be logged in to bstn.com?

No. It only uses pages of bstn.com that are reachable without signing in.

### Does it change anything on bstn.com, or only read data?

It only reads. It looks things up on bstn.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bstn.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bstn.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bstn.com/list_deals
