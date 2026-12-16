# List smartport.de deals

Automatically list smartport.de deals on smartport.de. Lists the reduced products of one main category of smartport (the German store, which smartport.de opens at smartport.com/en-de): each product that shows a price before a discount, with its price, that price, its condition and its link. The shop has no deals page and no sale filter, so the deals places are its main categories, returned in tabs; pass a tab id to read that category, and page to read its next pages of 20 products. A category with no reduced product on that page returns deals empty.

- Site: smartport.de
- Address: `reduck/smartport.de/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/smartport.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/smartport.de/list_deals
```

## Input

- `tab` (string, optional): The id of a deals place from the tabs of an earlier call (a category such as "smartphones" or "audio"). Omit it to read the first category of the menu.
- `page` (integer, optional): The page of the category to read, 20 products a page; page_count in the output says how many there are.

## Output

- `tab` (string, required): The id of the category read.
- `tabs` (array, required): The deals places of the shop: its main categories.
- `deals` (array, required): The products of the page that show a price before a discount.
- `page` (integer, optional): The page read.
- `page_count` (integer, optional): The number of pages the category shows.
- `product_count` (integer | null, optional): The number of products the category says it has.
- `products_on_page` (integer, optional): The number of products on the page read, reduced or not.

## FAQ

### What does "List smartport.de deals" do?

Lists the reduced products of one main category of smartport (the German store, which smartport.de opens at smartport.com/en-de): each product that shows a price before a discount, with its price, that price, its condition and its link. The shop has no deals page and no sale filter, so the deals places are its main categories, returned in tabs; pass a tab id to read that category, and page to read its next pages of 20 products. A category with no reduced product on that page returns deals empty.

### How do I automatically list smartport.de deals on smartport.de?

Ask an AI agent connected to Reduck to run reduck/smartport.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smartport.de/list_deals

### Is there a smartport.de API to list smartport.de deals?

You do not need one. "List smartport.de deals" drives the real smartport.de pages in a browser, so it works whether or not smartport.de offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, page_count, product_count, products_on_page.

### Do I need to be logged in to smartport.de?

No. It only uses pages of smartport.de that are reachable without signing in.

### Does it change anything on smartport.de, or only read data?

It only reads. It looks things up on smartport.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/smartport.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smartport.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/smartport.de/list_deals
