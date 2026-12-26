# Search Histoire d'Or products

Automatically search Histoire d'Or products on histoiredor.com. Search Histoire d'Or (histoiredor.com) for jewellery and watches, in its French store or, with country BE, its Belgian one: each product's id, URL, name, price in euros, price before a discount when the page shows one, pictures and sticker (for example "Nouveauté"), one page at a time. Optional filters as name and value pairs, as the site's filter panel offers them (metal, length, width, watch case shape). zipCode sets the first store the site's store locator lists for a postcode, which ships_to then names; without it, or when the site has no store near the postcode, ships_to is the country. A country other than FR and BE is refused. Pass next_start back as start for the next page; it is null on the last page. A search with no match returns an empty list.

- Site: histoiredor.com
- Address: `reduck/histoiredor.com/search-products`
- Updated: 2026-12-24 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/histoiredor.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/histoiredor.com/search-products
```

## Input

- `query` (string, required): The words to search for, as typed in the site's search box (for example "bague or").
- `size` (integer, optional): Products per page, as the site pages them (32 at most).
- `start` (integer, optional): next_start of the previous page; 0 for the first.
- `country` (string, optional): Delivery country, as a code. The site's country picker offers two: FR (France, the default) and BE (Belgium). Any other is refused.
- `filters` (array, optional): Filters of the site's panel, each as {name, value}, for example {name: "THOM-caract-metal-titrage", value: "Or 750/1000eme"}.
- `zipCode` (string, optional): A postcode of the delivery country (five digits in France, four in Belgium, with country BE). It sets the first store the site's store locator lists for it as the preferred store, which ships_to then names.

## Output

- `url` (string, required)
- `items` (array, required)
- `currency` (string, required)
- `next_start` (integer | null, required)

## FAQ

### What does "Search Histoire d'Or products" do?

Search Histoire d'Or (histoiredor.com) for jewellery and watches, in its French store or, with country BE, its Belgian one: each product's id, URL, name, price in euros, price before a discount when the page shows one, pictures and sticker (for example "Nouveauté"), one page at a time. Optional filters as name and value pairs, as the site's filter panel offers them (metal, length, width, watch case shape). zipCode sets the first store the site's store locator lists for a postcode, which ships_to then names; without it, or when the site has no store near the postcode, ships_to is the country. A country other than FR and BE is refused. Pass next_start back as start for the next page; it is null on the last page. A search with no match returns an empty list.

### How do I automatically search Histoire d'Or products on histoiredor.com?

Ask an AI agent connected to Reduck to run reduck/histoiredor.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/histoiredor.com/search-products

### Is there a histoiredor.com API to search Histoire d'Or products?

You do not need one. "Search Histoire d'Or products" drives the real histoiredor.com pages in a browser, so it works whether or not histoiredor.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: size, start, country, filters, zipCode.

### What does it return?

It returns url, items, currency, next_start.

### Do I need to be logged in to histoiredor.com?

No. It only uses pages of histoiredor.com that are reachable without signing in.

### Does it change anything on histoiredor.com, or only read data?

It only reads. It looks things up on histoiredor.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/histoiredor.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/histoiredor.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/histoiredor.com/search-products
