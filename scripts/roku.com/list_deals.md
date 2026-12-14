# List Roku deals

Automatically list Roku deals on roku.com. List the deals of the Roku US store's deals page (Roku TVs, players, soundbars): each deal's SKU, title, product URL, picture, the section of the page it is in, the deal price and the price before the discount in US dollars, the saving as the page writes it (for example "Save $20"), its availability as the page's button says it (Add to cart, Backorder, Out of stock) and the offer terms. tabs lists the sections the page shows now, in order. The sections and the deals change with Roku's sales; deals is empty when the page has none.

- Site: roku.com
- Address: `reduck/roku.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/roku.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/roku.com/list_deals
```

## Input

It takes no input.

## Output

- `url` (string, required): The deals page.
- `tabs` (array, required): The sections of the deals page, in page order. Each deal names its section.
- `deals` (array, required): The deals in page order. Empty when the page shows none.

## FAQ

### What does "List Roku deals" do?

List the deals of the Roku US store's deals page (Roku TVs, players, soundbars): each deal's SKU, title, product URL, picture, the section of the page it is in, the deal price and the price before the discount in US dollars, the saving as the page writes it (for example "Save $20"), its availability as the page's button says it (Add to cart, Backorder, Out of stock) and the offer terms. tabs lists the sections the page shows now, in order. The sections and the deals change with Roku's sales; deals is empty when the page has none.

### How do I automatically list Roku deals on roku.com?

Ask an AI agent connected to Reduck to run reduck/roku.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/roku.com/list_deals

### Is there a roku.com API to list Roku deals?

You do not need one. "List Roku deals" drives the real roku.com pages in a browser, so it works whether or not roku.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns url, tabs, deals.

### Do I need to be logged in to roku.com?

No. It only uses pages of roku.com that are reachable without signing in.

### Does it change anything on roku.com, or only read data?

It only reads. It looks things up on roku.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/roku.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/roku.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/roku.com/list_deals
