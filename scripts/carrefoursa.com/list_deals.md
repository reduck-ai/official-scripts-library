# List CarrefourSA deals

Automatically list CarrefourSA deals on carrefoursa.com. List the products CarrefourSA (carrefoursa.com, the Carrefour of Türkiye) sells on offer now, from the campaign lists of its home page. tabs gives these lists (discounted products, the catalogue, brand campaigns, conditional basket offers), each with its id: pass one back as tab to read it. Without tab, the list of discounted products is read. Returns one page of the list, 40 products at a time, in the site's order. Most offers ask for the shop's loyalty card: price is then the regular price and member_price the lower one, with the page's words in member_price_label. An offer for everyone gives price and list_price, the price before the discount. An offer with a condition is in coupon, in the page's words, such as "2 al 1 öde" (two for one) or "175.00 TL: 50 TL ve üzeri alışverişe" (that price with 50 TL of other purchases). A list can also hold products at their regular price: member_price, list_price and coupon are then all null. Prices are in Turkish lira, those of the online store the site gives a visitor with no delivery place. Lists change with the shop's campaigns: one that is no longer online fails with cause "not_found" and gives the ids of those that are. Texts are in Turkish.

- Site: carrefoursa.com
- Address: `reduck/carrefoursa.com/list_deals`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefoursa.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefoursa.com/list_deals
```

## Input

- `tab` (string, optional)
- `page` (integer, optional)

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `page` (integer, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer, optional)

## FAQ

### What does "List CarrefourSA deals" do?

List the products CarrefourSA (carrefoursa.com, the Carrefour of Türkiye) sells on offer now, from the campaign lists of its home page. tabs gives these lists (discounted products, the catalogue, brand campaigns, conditional basket offers), each with its id: pass one back as tab to read it. Without tab, the list of discounted products is read. Returns one page of the list, 40 products at a time, in the site's order. Most offers ask for the shop's loyalty card: price is then the regular price and member_price the lower one, with the page's words in member_price_label. An offer for everyone gives price and list_price, the price before the discount. An offer with a condition is in coupon, in the page's words, such as "2 al 1 öde" (two for one) or "175.00 TL: 50 TL ve üzeri alışverişe" (that price with 50 TL of other purchases). A list can also hold products at their regular price: member_price, list_price and coupon are then all null. Prices are in Turkish lira, those of the online store the site gives a visitor with no delivery place. Lists change with the shop's campaigns: one that is no longer online fails with cause "not_found" and gives the ids of those that are. Texts are in Turkish.

### How do I automatically list CarrefourSA deals on carrefoursa.com?

Ask an AI agent connected to Reduck to run reduck/carrefoursa.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefoursa.com/list_deals

### Is there a carrefoursa.com API to list CarrefourSA deals?

You do not need one. "List CarrefourSA deals" drives the real carrefoursa.com pages in a browser, so it works whether or not carrefoursa.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, has_next_page, total_results.

### Do I need to be logged in to carrefoursa.com?

No. It only uses pages of carrefoursa.com that are reachable without signing in.

### Does it change anything on carrefoursa.com, or only read data?

It only reads. It looks things up on carrefoursa.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefoursa.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefoursa.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefoursa.com/list_deals
