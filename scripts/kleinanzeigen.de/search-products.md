# Search Kleinanzeigen ads

Automatically search Kleinanzeigen ads on kleinanzeigen.de. Search Kleinanzeigen (Germany's largest classifieds site) by keyword across Germany, with the site's own sort (relevance, newest, lowest or highest price) and filters (price range, private or business sellers, offers or wanted ads, direct buy, shipping possible). Returns one page of 25 ads with each ad's id and link, name, start of its description, price as a number and as shown (e.g. "900 € VB", VB meaning negotiable, or "Zu verschenken" for free), the earlier price when the seller lowered it, picture, location, posting date, tags such as "Versand möglich", whether it can be bought directly, and the shop for business sellers; plus the total count and whether a next page exists. Cards show no rating, stock or delivery price: those fields are null. A page past the end returns no ads. When Kleinanzeigen refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: kleinanzeigen.de
- Address: `reduck/kleinanzeigen.de/search-products`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kleinanzeigen.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kleinanzeigen.de/search-products
```

## Input

- `query` (string, required): What to search for, e.g. "fahrrad", "iphone 15".
- `page` (integer, optional): Results page, 1-based (25 ads a page). has_next_page says when to stop.
- `sort` (string, optional): relevance (the site's default), newest, price_asc (lowest price first), price_desc (highest price first).
- `ad_type` (string, optional): Only offers (Angebote) or only wanted ads (Gesuche).
- `shipping` (boolean, optional): Only ads whose seller ships.
- `price_max` (number, optional): In euros, whole.
- `price_min` (number, optional): In euros, whole.
- `direct_buy` (boolean, optional): Only ads that can be bought directly through the site.
- `seller_type` (string, optional): Only ads of private sellers, or of businesses.

## Output

- `url` (string, required): The results page the site showed.
- `page` (integer, required)
- `items` (array, required): Ads in page order, promoted ones included. Empty when nothing matches or the page is past the end.
- `query` (string, required)
- `total` (integer | null, required): Number of matching ads, as the site reports it.
- `currency` (string, required): EUR: every price on Kleinanzeigen is in euros.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Kleinanzeigen ads" do?

Search Kleinanzeigen (Germany's largest classifieds site) by keyword across Germany, with the site's own sort (relevance, newest, lowest or highest price) and filters (price range, private or business sellers, offers or wanted ads, direct buy, shipping possible). Returns one page of 25 ads with each ad's id and link, name, start of its description, price as a number and as shown (e.g. "900 € VB", VB meaning negotiable, or "Zu verschenken" for free), the earlier price when the seller lowered it, picture, location, posting date, tags such as "Versand möglich", whether it can be bought directly, and the shop for business sellers; plus the total count and whether a next page exists. Cards show no rating, stock or delivery price: those fields are null. A page past the end returns no ads. When Kleinanzeigen refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search Kleinanzeigen ads on kleinanzeigen.de?

Ask an AI agent connected to Reduck to run reduck/kleinanzeigen.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kleinanzeigen.de/search-products

### Is there a kleinanzeigen.de API to search Kleinanzeigen ads?

You do not need one. "Search Kleinanzeigen ads" drives the real kleinanzeigen.de pages in a browser, so it works whether or not kleinanzeigen.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, ad_type, shipping, price_max, price_min, direct_buy, seller_type.

### What does it return?

It returns url, page, items, query, total, currency, has_next_page.

### Do I need to be logged in to kleinanzeigen.de?

No. It only uses pages of kleinanzeigen.de that are reachable without signing in.

### Does it change anything on kleinanzeigen.de, or only read data?

It only reads. It looks things up on kleinanzeigen.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kleinanzeigen.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kleinanzeigen.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kleinanzeigen.de/search-products
