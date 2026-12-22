# List Expert deals

Automatically list Expert deals on expert.it. List the deals of the expert.it store (Italy) from its flyer (Volantino, for example the Sottocosto and Sottoprezzi sale), one page of 24 at a time: each deal's code, url, name, price and struck-through price in EUR with the price's label (the average price of the last 60 days) and the discount badge ("-9%"), the saving line, rating, images, badges (Label Sottocosto, Label Sottoprezzi) and key specs. Returns the flyer's sections as tabs (Telefonia, Informatica...); pass a tab's id as tab to read that section only, or omit it for every product of the flyer. A card shows no stock, delivery or review count: those fields are null, and Get Expert product gives them. When no flyer runs, tabs and deals are empty.

- Site: expert.it
- Address: `reduck/expert.it/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/expert.it/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/expert.it/list_deals
```

## Input

- `tab` (string, optional): A section of the flyer, by its id from tabs (for example telefonia). Omit for every product of the flyer.
- `page` (integer, optional): Result page, 24 deals a page. has_next_page says when to stop.

## Output

- `tab` (string | null, required)
- `url` (string, required): The listing the deals were read from.
- `page` (integer, required)
- `tabs` (array, required): The sections of the flyer page (Volantino), each with the id that tab takes.
- `deals` (array, required)
- `currency` (string, required): EUR.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count the listing shows.

## FAQ

### What does "List Expert deals" do?

List the deals of the expert.it store (Italy) from its flyer (Volantino, for example the Sottocosto and Sottoprezzi sale), one page of 24 at a time: each deal's code, url, name, price and struck-through price in EUR with the price's label (the average price of the last 60 days) and the discount badge ("-9%"), the saving line, rating, images, badges (Label Sottocosto, Label Sottoprezzi) and key specs. Returns the flyer's sections as tabs (Telefonia, Informatica...); pass a tab's id as tab to read that section only, or omit it for every product of the flyer. A card shows no stock, delivery or review count: those fields are null, and Get Expert product gives them. When no flyer runs, tabs and deals are empty.

### How do I automatically list Expert deals on expert.it?

Ask an AI agent connected to Reduck to run reduck/expert.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.it/list_deals

### Is there a expert.it API to list Expert deals?

You do not need one. "List Expert deals" drives the real expert.it pages in a browser, so it works whether or not expert.it offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to expert.it?

No. It only uses pages of expert.it that are reachable without signing in.

### Does it change anything on expert.it, or only read data?

It only reads. It looks things up on expert.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/expert.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.it/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/expert.it/list_deals
