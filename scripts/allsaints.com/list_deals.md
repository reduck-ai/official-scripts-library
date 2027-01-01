# List AllSaints deals

Automatically list AllSaints deals on allsaints.com. List the reduced products of the sale of AllSaints (allsaints.com, United Kingdom store, prices in pounds): each product's id, name, URL, colour, price, the first struck-through price (list_price) and all of them (previous_prices), badges such as "30% Off", promotions such as "EXTRA 20% OFF SALE", pictures and the number of colours. price already holds the promotion. Without tab it reads the women's sale; tabs gives the other sale pages of the shop's menu (men's sale, sale dresses, sale leather jackets…), each with an id to pass back as tab. Returns the total of the page and has_next_page; pass page for the next one. deals is empty when the page lists no reduced product. A product card shows no stock, delivery or rating, so these fields are null: Get AllSaints product gives the stock and the delivery.

- Site: allsaints.com
- Address: `reduck/allsaints.com/list_deals`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allsaints.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allsaints.com/list_deals
```

## Input

- `tab` (string, optional): A sale page of the shop, by its id from tabs, for example men/sale or women/sale/dresses. Default: women/sale.
- `page` (integer, optional): Result page, of limit products each. has_next_page says when to stop.
- `sort` (string, optional): Sort order: best-matches (Most Wanted), new-arrivals (Newest), price-high-to-low, price-low-to-high. Default: the shop's own order.
- `limit` (integer, optional): Products per page. The shop shows 24 at a time.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The sale pages of the shop's menu.
- `deals` (array, required)
- `total` (integer | null, required): The number of products the page counts. Null when it gives no count, as past its last page.
- `ships_to` (string | null, required): The country, language and currency the page names.
- `has_next_page` (boolean, required)

## FAQ

### What does "List AllSaints deals" do?

List the reduced products of the sale of AllSaints (allsaints.com, United Kingdom store, prices in pounds): each product's id, name, URL, colour, price, the first struck-through price (list_price) and all of them (previous_prices), badges such as "30% Off", promotions such as "EXTRA 20% OFF SALE", pictures and the number of colours. price already holds the promotion. Without tab it reads the women's sale; tabs gives the other sale pages of the shop's menu (men's sale, sale dresses, sale leather jackets…), each with an id to pass back as tab. Returns the total of the page and has_next_page; pass page for the next one. deals is empty when the page lists no reduced product. A product card shows no stock, delivery or rating, so these fields are null: Get AllSaints product gives the stock and the delivery.

### How do I automatically list AllSaints deals on allsaints.com?

Ask an AI agent connected to Reduck to run reduck/allsaints.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allsaints.com/list_deals

### Is there a allsaints.com API to list AllSaints deals?

You do not need one. "List AllSaints deals" drives the real allsaints.com pages in a browser, so it works whether or not allsaints.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit.

### What does it return?

It returns tab, url, page, tabs, deals, total, ships_to, has_next_page.

### Do I need to be logged in to allsaints.com?

No. It only uses pages of allsaints.com that are reachable without signing in.

### Does it change anything on allsaints.com, or only read data?

It only reads. It looks things up on allsaints.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allsaints.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allsaints.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allsaints.com/list_deals
