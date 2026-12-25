# List Famous Footwear deals

Automatically list Famous Footwear deals on famousfootwear.com. List the reduced products of famousfootwear.com's Sale section (US), 72 a page: each product's id and URL (for Get Famous Footwear product), name, brand, sale price and the price before the discount, pictures, rating and review count, badges, popularity line, number of colors, and whether a promo code is excluded. Some brands only show their price in the cart: price and list_price are then null and price_in_cart true. tabs lists the Sale section's pages as the site's menu links them (Women, Men, Girls, Boys, Accessories, and brands such as Nike or Crocs), each with its id: pass one as tab to read that page only; without tab, the whole Sale section. A card shows no stock or delivery line, so availability, delivery and shipping_price are null. has_next_page says when to stop paging.

- Site: famousfootwear.com
- Address: `reduck/famousfootwear.com/list_deals`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/famousfootwear.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/famousfootwear.com/list_deals
```

## Input

- `tab` (string, optional): A page of the Sale section, by its id from tabs (e.g. mens, womens, nike). Omit for the whole Sale section.
- `page` (integer, optional): Result page, 72 products a page.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `title` (string | null, optional)

## FAQ

### What does "List Famous Footwear deals" do?

List the reduced products of famousfootwear.com's Sale section (US), 72 a page: each product's id and URL (for Get Famous Footwear product), name, brand, sale price and the price before the discount, pictures, rating and review count, badges, popularity line, number of colors, and whether a promo code is excluded. Some brands only show their price in the cart: price and list_price are then null and price_in_cart true. tabs lists the Sale section's pages as the site's menu links them (Women, Men, Girls, Boys, Accessories, and brands such as Nike or Crocs), each with its id: pass one as tab to read that page only; without tab, the whole Sale section. A card shows no stock or delivery line, so availability, delivery and shipping_price are null. has_next_page says when to stop paging.

### How do I automatically list Famous Footwear deals on famousfootwear.com?

Ask an AI agent connected to Reduck to run reduck/famousfootwear.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/famousfootwear.com/list_deals

### Is there a famousfootwear.com API to list Famous Footwear deals?

You do not need one. "List Famous Footwear deals" drives the real famousfootwear.com pages in a browser, so it works whether or not famousfootwear.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, has_next_page, total_results.

### Do I need to be logged in to famousfootwear.com?

No. It only uses pages of famousfootwear.com that are reachable without signing in.

### Does it change anything on famousfootwear.com, or only read data?

It only reads. It looks things up on famousfootwear.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/famousfootwear.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/famousfootwear.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/famousfootwear.com/list_deals
