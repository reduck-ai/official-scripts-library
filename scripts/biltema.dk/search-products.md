# Search Biltema Denmark products

Automatically search Biltema Denmark products on biltema.dk. Search Biltema's Danish shop (biltema.dk) by text or article number, with the shop's own sort orders and filters: categories, new products, reduced prices and tested products. Returns one page of up to 20 products in items, each with its URL, name, article numbers, price in Danish kroner, previous price when it is reduced, coupon, multi-buy prices, bottle deposit and picture. price is what one costs, without the deposit; coupon is what to buy to pay less, in the shop's words: several of the product, or a mix of products of the same offer. total is the number of matches, has_next_page says when to stop, and categories lists the categories of the matches with the id that the categories input takes. Give a store by its name to get the stock line and the shelf in that store: without one, Biltema shows no stock on its search results and availability is null. Biltema has no home delivery and no product ratings, so those fields are null. items is empty when nothing matches.

- Site: biltema.dk
- Address: `reduck/biltema.dk/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biltema.dk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biltema.dk/search-products
```

## Input

- `query` (string, required): What to search for: words in Danish, or an article number such as 15-221.
- `page` (integer, optional): Result page, 20 products a page.
- `sort` (string, optional): Sort order: recommended (the shop's default), price_asc, price_desc or name (alphabetical).
- `store` (string, optional): The store to show stock and shelf for, by its name in Biltema's store picker, such as Odense or Aalborg.
- `only_new` (boolean, optional): Keep only new products (Nyheder).
- `categories` (array, optional): Keep only these categories, by the ids that categories of an earlier result gives.
- `only_tested` (boolean, optional): Keep only products marked as tested.
- `only_reduced` (boolean, optional): Keep only products with a reduced price (Nedsat pris).

## Output

- `url` (string, required): The shop's result page for this query.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `store` (string | null, required): The store the stock is shown for. Null when none was given.
- `total` (integer, required): The count the shop shows, guides included.
- `guides` (array, required): The guides and other pages of the shop that match.
- `categories` (array, required): The categories of the matches.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Biltema Denmark products" do?

Search Biltema's Danish shop (biltema.dk) by text or article number, with the shop's own sort orders and filters: categories, new products, reduced prices and tested products. Returns one page of up to 20 products in items, each with its URL, name, article numbers, price in Danish kroner, previous price when it is reduced, coupon, multi-buy prices, bottle deposit and picture. price is what one costs, without the deposit; coupon is what to buy to pay less, in the shop's words: several of the product, or a mix of products of the same offer. total is the number of matches, has_next_page says when to stop, and categories lists the categories of the matches with the id that the categories input takes. Give a store by its name to get the stock line and the shelf in that store: without one, Biltema shows no stock on its search results and availability is null. Biltema has no home delivery and no product ratings, so those fields are null. items is empty when nothing matches.

### How do I automatically search Biltema Denmark products on biltema.dk?

Ask an AI agent connected to Reduck to run reduck/biltema.dk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biltema.dk/search-products

### Is there a biltema.dk API to search Biltema Denmark products?

You do not need one. "Search Biltema Denmark products" drives the real biltema.dk pages in a browser, so it works whether or not biltema.dk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, store, only_new, categories, only_tested, only_reduced.

### What does it return?

It returns url, page, items, query, store, total, guides, categories, has_next_page.

### Do I need to be logged in to biltema.dk?

No. It only uses pages of biltema.dk that are reachable without signing in.

### Does it change anything on biltema.dk, or only read data?

It only reads. It looks things up on biltema.dk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biltema.dk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biltema.dk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biltema.dk/search-products
