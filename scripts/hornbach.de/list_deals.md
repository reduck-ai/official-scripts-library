# List HORNBACH Germany deals

Automatically list HORNBACH Germany deals on hornbach.de. List the reduced products of hornbach.de's clearance page "Raus Damit im Onlineshop" (the deals place the home page links to), one page of up to 72 at a time, with the site's sort orders. Each deal has its article number (id) and URL for get-product, name, brand, price in euros with its sales unit, the price before the reduction when the card shows one (list_price, null when the card shows only the price), the price per base unit, picture, rating and review count, the card's online order and pickup lines, seller, badges and variant count. Returns the deals places found on the site in tabs (pass one id back as tab), total_results and page_count; a page past the last one returns an empty list.

- Site: hornbach.de
- Address: `reduck/hornbach.de/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hornbach.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hornbach.de/list_deals
```

## Input

- `tab` (string, optional): A deals place by its id from tabs. Omit for the clearance page Raus Damit im Onlineshop.
- `page` (integer, optional): Result page, 72 deals a page. page_count says how many there are.
- `sort` (string, optional): Sort order: SCORE (the site's default), PRICE_ASC, PRICE_DESC, RATING_DESC (best rated), BRAND_ASC, BRAND_DESC, TITLE_ASC, TITLE_DESC.

## Output

- `tab` (string, required)
- `url` (string, required): The page the deals were read from.
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `page_count` (integer | null, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List HORNBACH Germany deals" do?

List the reduced products of hornbach.de's clearance page "Raus Damit im Onlineshop" (the deals place the home page links to), one page of up to 72 at a time, with the site's sort orders. Each deal has its article number (id) and URL for get-product, name, brand, price in euros with its sales unit, the price before the reduction when the card shows one (list_price, null when the card shows only the price), the price per base unit, picture, rating and review count, the card's online order and pickup lines, seller, badges and variant count. Returns the deals places found on the site in tabs (pass one id back as tab), total_results and page_count; a page past the last one returns an empty list.

### How do I automatically list HORNBACH Germany deals on hornbach.de?

Ask an AI agent connected to Reduck to run reduck/hornbach.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hornbach.de/list_deals

### Is there a hornbach.de API to list HORNBACH Germany deals?

You do not need one. "List HORNBACH Germany deals" drives the real hornbach.de pages in a browser, so it works whether or not hornbach.de offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, currency, page_count, total_results.

### Do I need to be logged in to hornbach.de?

No. It only uses pages of hornbach.de that are reachable without signing in.

### Does it change anything on hornbach.de, or only read data?

It only reads. It looks things up on hornbach.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hornbach.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hornbach.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hornbach.de/list_deals
