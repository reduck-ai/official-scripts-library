# Search Anker products

Automatically search Anker products on anker.com. Search the products of the Anker store (anker.com: Anker, soundcore, eufy) by free text, with the sorts the site offers (relevance, price low to high, price high to low). Returns one page of up to 8 results, as the site pages them: each product's name, URL, price and struck price as the card shows them, badges, stock line when it is sold out, rating, review count and picture, with the number of results and has_next_page. Most discounts need a code: discount_code gives it and price_with_code what the shopper then pays. In most stores the card shows that lower price already, with the regular one struck; in the US store it shows the regular price. country picks the store of a country (DE, US, GB, NL, ES, MX, CA, AU, SE, IE, CZ; AT and BE use the German and the Dutch store, as the site does); without it, the German one. ships_to names the store that was read, when the page names it. The Mexican store shows no price on its cards. The site's search is broad: it returns loosely related products for nearly any query, so check the names. The cards show no delivery line: Get Anker product does.

- Site: anker.com
- Address: `reduck/anker.com/search-products`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/anker.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/anker.com/search-products
```

## Input

- `query` (string, required): Free-text search query. The store's own language works best.
- `page` (integer, optional): Result page, 8 results a page. has_next_page says when to stop.
- `sort` (string, optional): relevance (the site's default), price_asc or price_desc. The site ranks by the regular price, before discounts.
- `country` (string, optional): Country code of the store to search, for example DE or US.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required): The results in the site's order.
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `sort` (string, optional)
- `total_pages` (integer | null, optional)

## FAQ

### What does "Search Anker products" do?

Search the products of the Anker store (anker.com: Anker, soundcore, eufy) by free text, with the sorts the site offers (relevance, price low to high, price high to low). Returns one page of up to 8 results, as the site pages them: each product's name, URL, price and struck price as the card shows them, badges, stock line when it is sold out, rating, review count and picture, with the number of results and has_next_page. Most discounts need a code: discount_code gives it and price_with_code what the shopper then pays. In most stores the card shows that lower price already, with the regular one struck; in the US store it shows the regular price. country picks the store of a country (DE, US, GB, NL, ES, MX, CA, AU, SE, IE, CZ; AT and BE use the German and the Dutch store, as the site does); without it, the German one. ships_to names the store that was read, when the page names it. The Mexican store shows no price on its cards. The site's search is broad: it returns loosely related products for nearly any query, so check the names. The cards show no delivery line: Get Anker product does.

### How do I automatically search Anker products on anker.com?

Ask an AI agent connected to Reduck to run reduck/anker.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anker.com/search-products

### Is there a anker.com API to search Anker products?

You do not need one. "Search Anker products" drives the real anker.com pages in a browser, so it works whether or not anker.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country.

### What does it return?

It returns url, page, sort, items, query, total_pages, has_next_page, total_results.

### Do I need to be logged in to anker.com?

No. It only uses pages of anker.com that are reachable without signing in.

### Does it change anything on anker.com, or only read data?

It only reads. It looks things up on anker.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/anker.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anker.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/anker.com/search-products
