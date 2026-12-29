# Search Aaron's products

Automatically search Aaron's products on aarons.com. Search Aaron's (rent-to-own) products by free-text query, with the site's sort orders, the filters of its left column (category, sub-category, brand and others) and its Show out of stock switch, for a US ZIP code, up to a limit. Returns the items in page order, each with its SKU, URL, name, brand, picture, deal badge and sale label, the weekly and monthly lease payment with the payment before the discount and the term (Own it in 78 weeks), stock line, rating and review count; plus the result count, whether more results exist, the filters the search offers (ids to pass back in refinements, with counts), the sort ids and the place the results are for. price is one weekly lease payment, as the page shows it first, not the price of the whole product: get-product gives the cash price and the total cost. A search with no match returns items empty.

- Site: aarons.com
- Address: `reduck/aarons.com/search-products`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aarons.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aarons.com/search-products
```

## Input

- `query` (string, required): Free-text search query, as typed in the site's search box.
- `sort` (string, optional): Sort order, an id from sorts: relevance (Best Matches, the default), price-asc (Payment: Low to High), price-desc (Payment: High to Low), rating (User Rating), newest (Newest) or best-seller (Best Seller).
- `limit` (integer, optional): Maximum number of items to return (the site shows 20 at a time and loads more on View More Products).
- `zipCode` (string, optional): US ZIP code to deliver to, e.g. 30303: the products in stock and their payments are for the store that serves it. Without it, the site picks the ZIP code from the browser's address, or 30303 (Atlanta) when no store serves that one, and ships_to says which. A ZIP code no Aaron's store serves is refused.
- `refinements` (array, optional): Filters to apply, each an id from filters, as attribute:value, e.g. "__primary_category.0:Electronics" or "brand:Samsung". Values of one attribute are alternatives; different attributes all apply.
- `show_out_of_stock` (boolean, optional): Turns on the site's Show out of stock switch, which lists products that are out of stock. Without it, the site lists only products in stock for the place.

## Output

- `url` (string, required): The search page read.
- `sort` (string, required): The sort applied.
- `items` (array, required): The results in page order. Empty when the site says it found nothing.
- `query` (string, required): The query searched.
- `sorts` (array, required): The sort orders the site offers.
- `filters` (array, required): The filters the search offers.
- `has_more` (boolean, required): True when the search has more results than the items returned.
- `ships_to` (string | null, optional): The place the page names, e.g. Deliver to 30303: the products and payments are for it.
- `total_results` (integer | null, optional): The result count the page states (e.g. 71 Results for "tv").

## FAQ

### What does "Search Aaron's products" do?

Search Aaron's (rent-to-own) products by free-text query, with the site's sort orders, the filters of its left column (category, sub-category, brand and others) and its Show out of stock switch, for a US ZIP code, up to a limit. Returns the items in page order, each with its SKU, URL, name, brand, picture, deal badge and sale label, the weekly and monthly lease payment with the payment before the discount and the term (Own it in 78 weeks), stock line, rating and review count; plus the result count, whether more results exist, the filters the search offers (ids to pass back in refinements, with counts), the sort ids and the place the results are for. price is one weekly lease payment, as the page shows it first, not the price of the whole product: get-product gives the cash price and the total cost. A search with no match returns items empty.

### How do I automatically search Aaron's products on aarons.com?

Ask an AI agent connected to Reduck to run reduck/aarons.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/search-products

### Is there a aarons.com API to search Aaron's products?

You do not need one. "Search Aaron's products" drives the real aarons.com pages in a browser, so it works whether or not aarons.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, zipCode, refinements, show_out_of_stock.

### What does it return?

It returns url, sort, items, query, sorts, filters, has_more, ships_to, total_results.

### Do I need to be logged in to aarons.com?

No. It only uses pages of aarons.com that are reachable without signing in.

### Does it change anything on aarons.com, or only read data?

It only reads. It looks things up on aarons.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aarons.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aarons.com/search-products
