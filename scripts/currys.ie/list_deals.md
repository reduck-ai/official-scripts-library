# List Currys Ireland deals

Automatically list Currys Ireland deals on currys.ie. List the products of the deals page of Currys Ireland (currys.ie), one page at a time: product number, name, link, brand, barcode number, price and price before the reduction in euros, the saving as the card writes it (for example "Save €30.00"), the coupon or voucher code that lowers the price, the card's offer line, rating, review count, image, key features, the card's delivery and store collection lines, stock status, category path and a flag for paid placements, plus the total count and has_next_page. Returns the sections of the deals page (Laptops & Computing, TVs, Mobile Phones...), each with the id to pass back as tab to list that section only; without tab, it lists all the deals. Takes the site's sort orders and page sizes. A page past the last one returns an empty list.

- Site: currys.ie
- Address: `reduck/currys.ie/list_deals`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/currys.ie/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/currys.ie/list_deals
```

## Input

- `tab` (string, optional): A section of the deals page, by its id from tabs. Omit for all the deals.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (best match, the default), price_asc, price_desc, newest.
- `page_size` (integer, optional): Products a page, as the site offers: 20, 30 or 50.

## Output

- `tab` (string | null, required): The id of the section listed. Null for all the deals.
- `url` (string, required): The page that gave the deals.
- `page` (integer, required)
- `tabs` (array, required): The sections of the deals page.
- `deals` (array, required): The products of this page in the site's order, paid placements included and marked. Empty when the section holds none.
- `currency` (string, required): The currency of prices: EUR.
- `page_count` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Null for a page past the last one: the site gives no count there.
- `title` (string | null, optional): The heading of the page.

## FAQ

### What does "List Currys Ireland deals" do?

List the products of the deals page of Currys Ireland (currys.ie), one page at a time: product number, name, link, brand, barcode number, price and price before the reduction in euros, the saving as the card writes it (for example "Save €30.00"), the coupon or voucher code that lowers the price, the card's offer line, rating, review count, image, key features, the card's delivery and store collection lines, stock status, category path and a flag for paid placements, plus the total count and has_next_page. Returns the sections of the deals page (Laptops & Computing, TVs, Mobile Phones...), each with the id to pass back as tab to list that section only; without tab, it lists all the deals. Takes the site's sort orders and page sizes. A page past the last one returns an empty list.

### How do I automatically list Currys Ireland deals on currys.ie?

Ask an AI agent connected to Reduck to run reduck/currys.ie/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/currys.ie/list_deals

### Is there a currys.ie API to list Currys Ireland deals?

You do not need one. "List Currys Ireland deals" drives the real currys.ie pages in a browser, so it works whether or not currys.ie offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, page_size.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, page_count, has_next_page, total_results.

### Do I need to be logged in to currys.ie?

No. It only uses pages of currys.ie that are reachable without signing in.

### Does it change anything on currys.ie, or only read data?

It only reads. It looks things up on currys.ie and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/currys.ie/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/currys.ie/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/currys.ie/list_deals
