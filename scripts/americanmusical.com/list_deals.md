# List American Musical Supply deals

Automatically list American Musical Supply deals on americanmusical.com. List the deals of americanmusical.com (American Musical Supply), a US shop of musical instruments and pro audio gear, one page of products at a time: name, URL, item number, price, the price before the discount, the offer line in the shop's words, badges, condition, rating, review count, payment plan, reward points and picture. By default it reads the shop's Price Drops page. tabs gives the shop's other deals pages now: those of its Deals menu (Outlet Zone, Rebates) and the sale on its home page; pass the id of one as tab. Products of the Outlet Zone are sold at a lower price for their condition and show no earlier price, so list_price is null there. Optional: a sort order and a price range. Pass next_page back as page for more; it is null on the last page. Deals is empty when the page has no product today.

- Site: americanmusical.com
- Address: `reduck/americanmusical.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/americanmusical.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/americanmusical.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example promotions/price-drops (the default), promotions/rebates or outlet-zone.
- `page` (integer, optional): Page of the list: next_page of the previous call.
- `sort` (string, optional): Sort order: ams_rank (popular, the shop's default), price (low to high), price_desc (high to low), ams_product_release_date (newest), name.
- `price_max` (number, optional): Maximum price, in US dollars.
- `price_min` (number, optional): Minimum price, in US dollars.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `next_page` (integer | null, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List American Musical Supply deals" do?

List the deals of americanmusical.com (American Musical Supply), a US shop of musical instruments and pro audio gear, one page of products at a time: name, URL, item number, price, the price before the discount, the offer line in the shop's words, badges, condition, rating, review count, payment plan, reward points and picture. By default it reads the shop's Price Drops page. tabs gives the shop's other deals pages now: those of its Deals menu (Outlet Zone, Rebates) and the sale on its home page; pass the id of one as tab. Products of the Outlet Zone are sold at a lower price for their condition and show no earlier price, so list_price is null there. Optional: a sort order and a price range. Pass next_page back as page for more; it is null on the last page. Deals is empty when the page has no product today.

### How do I automatically list American Musical Supply deals on americanmusical.com?

Ask an AI agent connected to Reduck to run reduck/americanmusical.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americanmusical.com/list_deals

### Is there a americanmusical.com API to list American Musical Supply deals?

You do not need one. "List American Musical Supply deals" drives the real americanmusical.com pages in a browser, so it works whether or not americanmusical.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, price_max, price_min.

### What does it return?

It returns tab, url, page, tabs, deals, currency, next_page, total_results.

### Do I need to be logged in to americanmusical.com?

No. It only uses pages of americanmusical.com that are reachable without signing in.

### Does it change anything on americanmusical.com, or only read data?

It only reads. It looks things up on americanmusical.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/americanmusical.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/americanmusical.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/americanmusical.com/list_deals
