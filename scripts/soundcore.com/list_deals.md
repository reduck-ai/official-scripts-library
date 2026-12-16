# List soundcore US deals

Automatically list soundcore US deals on soundcore.com. List the products on a sale page of the soundcore US store (soundcore.com), such as its Best Deals page or its current holiday sale: each product's title, URL, Shopify handle and variant, price and price before the discount as the card shows them, the discount badge (for example "$30 Off"), the image, and the shelf it sits in (the shelf's heading, its tab when the shelf has tabs, and the store's id for the shelf). A product shown in several shelves is listed once per shelf. Also returns the sale pages the home page links now as tabs; pass one id back as tab to read that page, or omit tab to read the first one. When the home page links no sale page, deals is empty and reason says so. A product a card shows without a reduced price has list_price null. Run it on a managed browser with a US proxy (browser "cloud", country "US"): soundcore.com sends browsers from other countries to another store.

- Site: soundcore.com
- Address: `reduck/soundcore.com/list_deals`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/soundcore.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/soundcore.com/list_deals
```

## Input

- `tab` (string, optional): A sale page of the store, by its id from tabs (for example best-deals). Omit to read the first sale page the home page links.

## Output

- `url` (string, required)
- `tabs` (array, required): The sale pages the home page links now.
- `deals` (array, required)
- `tab` (string | null, optional): The id of the sale page read, null when the home page links none.
- `reason` (string | null, optional): Why deals is empty when the store links no sale page; null otherwise.

## FAQ

### What does "List soundcore US deals" do?

List the products on a sale page of the soundcore US store (soundcore.com), such as its Best Deals page or its current holiday sale: each product's title, URL, Shopify handle and variant, price and price before the discount as the card shows them, the discount badge (for example "$30 Off"), the image, and the shelf it sits in (the shelf's heading, its tab when the shelf has tabs, and the store's id for the shelf). A product shown in several shelves is listed once per shelf. Also returns the sale pages the home page links now as tabs; pass one id back as tab to read that page, or omit tab to read the first one. When the home page links no sale page, deals is empty and reason says so. A product a card shows without a reduced price has list_price null. Run it on a managed browser with a US proxy (browser "cloud", country "US"): soundcore.com sends browsers from other countries to another store.

### How do I automatically list soundcore US deals on soundcore.com?

Ask an AI agent connected to Reduck to run reduck/soundcore.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/soundcore.com/list_deals

### Is there a soundcore.com API to list soundcore US deals?

You do not need one. "List soundcore US deals" drives the real soundcore.com pages in a browser, so it works whether or not soundcore.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, reason.

### Do I need to be logged in to soundcore.com?

No. It only uses pages of soundcore.com that are reachable without signing in.

### Does it change anything on soundcore.com, or only read data?

It only reads. It looks things up on soundcore.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/soundcore.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/soundcore.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/soundcore.com/list_deals
