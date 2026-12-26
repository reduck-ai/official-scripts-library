# List ananas.rs deals

Automatically list ananas.rs deals on ananas.rs. List the reduced products of ananas.rs, Serbia's online marketplace, from its deals page (Proizvodi na akciji), 48 at a time: id, name, url, seller, price in dinars, price before the discount, discount badge, lowest price of the last 30 days, pictures, rating and review count, stock or delivery promise, and badges. Optional: a section of the page (one of its categories) by the id from tabs, a price range, brands, and the site's sorts. Pass next_cursor back as cursor for the next page; it is null on the last one. The site lists at most 100 pages: use a tab or a price range to reach the rest. An empty list means the section has no reduced product now. The site names no delivery place, so ships_to is null.

- Site: ananas.rs
- Address: `reduck/ananas.rs/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ananas.rs/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ananas.rs/list_deals
```

## Input

- `tab` (string, optional): A section of the deals page, by its id from tabs, for example "akcija:IT Shop". Omit for the whole page.
- `sort` (string, optional): The site's sorts: recommended (Preporučeno), price_asc (Rastućoj ceni), price_desc (Opadajućoj ceni), newest (Najnovije).
- `brands` (array, optional): Only these brands, written as the site writes them, for example "Nike".
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `maxPrice` (number, optional): Highest price, in dinars (RSD).
- `minPrice` (number, optional): Lowest price, in dinars (RSD).

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The deals page and its sections that have reduced products now.
- `deals` (array, required)
- `total` (integer, required): The count of reduced products the site gives for this view.
- `next_cursor` (integer | null, required)

## FAQ

### What does "List ananas.rs deals" do?

List the reduced products of ananas.rs, Serbia's online marketplace, from its deals page (Proizvodi na akciji), 48 at a time: id, name, url, seller, price in dinars, price before the discount, discount badge, lowest price of the last 30 days, pictures, rating and review count, stock or delivery promise, and badges. Optional: a section of the page (one of its categories) by the id from tabs, a price range, brands, and the site's sorts. Pass next_cursor back as cursor for the next page; it is null on the last one. The site lists at most 100 pages: use a tab or a price range to reach the rest. An empty list means the section has no reduced product now. The site names no delivery place, so ships_to is null.

### How do I automatically list ananas.rs deals on ananas.rs?

Ask an AI agent connected to Reduck to run reduck/ananas.rs/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ananas.rs/list_deals

### Is there a ananas.rs API to list ananas.rs deals?

You do not need one. "List ananas.rs deals" drives the real ananas.rs pages in a browser, so it works whether or not ananas.rs offers an API for this.

### What information do I need to provide?

Optional: tab, sort, brands, cursor, maxPrice, minPrice.

### What does it return?

It returns tab, url, tabs, deals, total, next_cursor.

### Do I need to be logged in to ananas.rs?

No. It only uses pages of ananas.rs that are reachable without signing in.

### Does it change anything on ananas.rs, or only read data?

It only reads. It looks things up on ananas.rs and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ananas.rs/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ananas.rs/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ananas.rs/list_deals
