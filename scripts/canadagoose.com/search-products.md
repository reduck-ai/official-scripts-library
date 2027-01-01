# Search Canada Goose products

Automatically search Canada Goose products on canadagoose.com. Search canadagoose.com by free text, with the site's sort and filters (gender, colour, size, disc type, warmth, length), one page of about 24 results at a time. Returns query, page, total_results, has_next_page, currency, ships_to and items (id, url, name, price, list_price, coupon, currency, images, badge, category, colours with each colour's price, availability and URL, and the contract fields the cards do not show as null). country picks the store of another country, as the site's country picker does (US by default); prices are then in that store's currency. An empty list means the site says it found nothing.

- Site: canadagoose.com
- Address: `reduck/canadagoose.com/search-products`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canadagoose.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canadagoose.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, about 24 results a page. has_next_page says when to stop.
- `country` (string, optional): Country code of the store to browse (US, CA, GB, DE, FR...), from the site's country picker. Default US.
- `filters` (array, optional): Filters of the site's Filter & Sort panel, each as name=value, e.g. "filter.v.option.size=M", "filter.p.m.details.disc_type=black-disc", "filter.p.m.details.length=Knee". Values of one name are alternatives.
- `sort_by` (string, optional): Sort order of the site.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string | null, required)
- `has_next_page` (boolean, required)
- `url` (string, optional)
- `ships_to` (string | null, optional): Always null: the search page names no delivery place; prices are those of the country store.
- `total_results` (integer | null, optional): The product count the page shows for the search.

## FAQ

### What does "Search Canada Goose products" do?

Search canadagoose.com by free text, with the site's sort and filters (gender, colour, size, disc type, warmth, length), one page of about 24 results at a time. Returns query, page, total_results, has_next_page, currency, ships_to and items (id, url, name, price, list_price, coupon, currency, images, badge, category, colours with each colour's price, availability and URL, and the contract fields the cards do not show as null). country picks the store of another country, as the site's country picker does (US by default); prices are then in that store's currency. An empty list means the site says it found nothing.

### How do I automatically search Canada Goose products on canadagoose.com?

Ask an AI agent connected to Reduck to run reduck/canadagoose.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadagoose.com/search-products

### Is there a canadagoose.com API to search Canada Goose products?

You do not need one. "Search Canada Goose products" drives the real canadagoose.com pages in a browser, so it works whether or not canadagoose.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, country, filters, sort_by.

### What does it return?

It returns url, page, items, query, currency, ships_to, has_next_page, total_results.

### Do I need to be logged in to canadagoose.com?

No. It only uses pages of canadagoose.com that are reachable without signing in.

### Does it change anything on canadagoose.com, or only read data?

It only reads. It looks things up on canadagoose.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canadagoose.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadagoose.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canadagoose.com/search-products
