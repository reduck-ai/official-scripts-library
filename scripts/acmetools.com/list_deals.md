# List Acme Tools deals

Automatically list Acme Tools deals on acmetools.com. List the products under Discounts & Deals on Acme Tools (acmetools.com), the US tool shop, one page at a time, in the shop's order: name, SKU, price and price before the discount, promo code or cart discount, stock line, free shipping, rating, picture, badges (Price Drop, Clearance, Flash Sale) and promotions such as a free battery. A deal is a lower price, a code, or a free item, so list_price is null for a deal that strikes no price. Optional: a section of the deals by its id from tabs (for example clearance or tools), the sort order and the page size. Pass next_cursor back as cursor for the next page; it is null on the last one. A section with no deal returns an empty list, and a section that does not exist fails with an error that says so. price is null for a product whose price the shop shows only in the cart; price_text then gives the words of the page.

- Site: acmetools.com
- Address: `reduck/acmetools.com/list_deals`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/acmetools.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/acmetools.com/list_deals
```

## Input

- `tab` (string, optional): A section of the deals, by its id from tabs, for example clearance. Omit for all the deals.
- `sort` (string, optional): The site's sort order. Omit for its default.
- `limit` (integer, optional): Products per page, as the site offers them.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `url` (string, required)
- `tabs` (array, required): The sections of the deals that this page offers. The page of a section gives its own subsections.
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `tab` (string | null, optional)
- `total` (integer | null, optional)
- `ratings_loaded` (boolean, optional): False when the site's ratings did not load in time: a null rating then does not mean that no one rated the product.

## FAQ

### What does "List Acme Tools deals" do?

List the products under Discounts & Deals on Acme Tools (acmetools.com), the US tool shop, one page at a time, in the shop's order: name, SKU, price and price before the discount, promo code or cart discount, stock line, free shipping, rating, picture, badges (Price Drop, Clearance, Flash Sale) and promotions such as a free battery. A deal is a lower price, a code, or a free item, so list_price is null for a deal that strikes no price. Optional: a section of the deals by its id from tabs (for example clearance or tools), the sort order and the page size. Pass next_cursor back as cursor for the next page; it is null on the last one. A section with no deal returns an empty list, and a section that does not exist fails with an error that says so. price is null for a product whose price the shop shows only in the cart; price_text then gives the words of the page.

### How do I automatically list Acme Tools deals on acmetools.com?

Ask an AI agent connected to Reduck to run reduck/acmetools.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acmetools.com/list_deals

### Is there a acmetools.com API to list Acme Tools deals?

You do not need one. "List Acme Tools deals" drives the real acmetools.com pages in a browser, so it works whether or not acmetools.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor.

### What does it return?

It returns tab, url, tabs, deals, total, next_cursor, ratings_loaded.

### Do I need to be logged in to acmetools.com?

No. It only uses pages of acmetools.com that are reachable without signing in.

### Does it change anything on acmetools.com, or only read data?

It only reads. It looks things up on acmetools.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/acmetools.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acmetools.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/acmetools.com/list_deals
