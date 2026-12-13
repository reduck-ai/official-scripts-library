# List Apple Store deals

Automatically list Apple Store deals on apple.com. List the deals of the Apple Store of the US, France or Germany. The store's deals are its Apple Certified Refurbished products: it has no other page of reduced products. Reads one category at a time (Mac by default), 30 products at a time, in the store's order, lowest price first. tabs lists the categories the store has now (for example iPad, iPhone, Watch), and tab reads one of them by its id. Each deal has its part number and link (Get Apple Store product takes both), title, picture, price, the struck-through price before the discount with the saving as the store writes it, condition and attributes (model, color, size, storage, memory, year). Many refurbished products show no struck-through price: their list_price is null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused. Texts are in the store's language.

- Site: apple.com
- Address: `reduck/apple.com/list_deals`
- Updated: 2026-12-12 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/apple.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/apple.com/list_deals
```

## Input

- `tab` (string, optional): A category of refurbished products, by its id from tabs, for example ipad. Omit for Mac.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `country` (string, optional): The Apple Store: us (English, US dollars), fr (French, euros) or de (German, euros).

## Output

- `tab` (string, required): The id of the category read.
- `url` (string, required): The page read.
- `tabs` (array, required): The categories of refurbished products the store has now, in its order.
- `deals` (array, required): The products of this page, in the store's order. Empty when the category has none today.
- `country` (string, required): The store read: us, fr or de.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer, required): Number of products in the category, across all pages.
- `title` (string | null, optional): The title of the page, as the store writes it, for example Refurbished Mac.

## FAQ

### What does "List Apple Store deals" do?

List the deals of the Apple Store of the US, France or Germany. The store's deals are its Apple Certified Refurbished products: it has no other page of reduced products. Reads one category at a time (Mac by default), 30 products at a time, in the store's order, lowest price first. tabs lists the categories the store has now (for example iPad, iPhone, Watch), and tab reads one of them by its id. Each deal has its part number and link (Get Apple Store product takes both), title, picture, price, the struck-through price before the discount with the saving as the store writes it, condition and attributes (model, color, size, storage, memory, year). Many refurbished products show no struck-through price: their list_price is null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused. Texts are in the store's language.

### How do I automatically list Apple Store deals on apple.com?

Ask an AI agent connected to Reduck to run reduck/apple.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/apple.com/list_deals

### Is there a apple.com API to list Apple Store deals?

You do not need one. "List Apple Store deals" drives the real apple.com pages in a browser, so it works whether or not apple.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, country.

### What does it return?

It returns tab, url, tabs, deals, title, country, next_cursor, total_results.

### Do I need to be logged in to apple.com?

No. It only uses pages of apple.com that are reachable without signing in.

### Does it change anything on apple.com, or only read data?

It only reads. It looks things up on apple.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/apple.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/apple.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/apple.com/list_deals
