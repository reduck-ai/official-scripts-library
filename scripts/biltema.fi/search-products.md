# Search Biltema Finland products

Automatically search Biltema Finland products on biltema.fi. Search Biltema's Finnish shop (biltema.fi) by text or article number, in Finnish, Swedish or English, with the shop's own sort orders and filters: categories, new products, reduced prices and tested products. Returns one page of up to 20 products in items, each with its URL, name, article numbers, price in euros, previous price when it is reduced, multi-buy prices, picture and web shop stock line. total is the number of matches, has_next_page says when to stop, and categories lists the categories of the matches with the id that the categories input takes. Give a store by its name to get the stock and the shelf in that store too. delivery is the web shop's delivery line, for a product the web shop has; the exact delivery price depends on weight and address and is only worked out at the checkout, so shipping_price is null. The shop shows no product ratings, so those fields are null. items is empty when nothing matches.

- Site: biltema.fi
- Address: `reduck/biltema.fi/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biltema.fi/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biltema.fi/search-products
```

## Input

- `query` (string, required): What to search for: words in the chosen language, or an article number such as 15-886.
- `page` (integer, optional): Result page, 20 products a page.
- `sort` (string, optional): Sort order: recommended (the shop's default), price_asc, price_desc or name (alphabetical).
- `store` (string, optional): The store to show stock and shelf for, by its name in Biltema's store picker, such as Tampere or Joensuu (Pilkko). Verkkokauppa is the web shop.
- `language` (string, optional): The language of the shop: fi (Finnish), sv (Swedish) or en (English).
- `only_new` (boolean, optional): Keep only new products (Uutta).
- `categories` (array, optional): Keep only these categories, by the ids that categories of an earlier result gives.
- `only_tested` (boolean, optional): Keep only products marked as tested.
- `only_reduced` (boolean, optional): Keep only products with a reduced price (Alennettu hinta).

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

### What does "Search Biltema Finland products" do?

Search Biltema's Finnish shop (biltema.fi) by text or article number, in Finnish, Swedish or English, with the shop's own sort orders and filters: categories, new products, reduced prices and tested products. Returns one page of up to 20 products in items, each with its URL, name, article numbers, price in euros, previous price when it is reduced, multi-buy prices, picture and web shop stock line. total is the number of matches, has_next_page says when to stop, and categories lists the categories of the matches with the id that the categories input takes. Give a store by its name to get the stock and the shelf in that store too. delivery is the web shop's delivery line, for a product the web shop has; the exact delivery price depends on weight and address and is only worked out at the checkout, so shipping_price is null. The shop shows no product ratings, so those fields are null. items is empty when nothing matches.

### How do I automatically search Biltema Finland products on biltema.fi?

Ask an AI agent connected to Reduck to run reduck/biltema.fi/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biltema.fi/search-products

### Is there a biltema.fi API to search Biltema Finland products?

You do not need one. "Search Biltema Finland products" drives the real biltema.fi pages in a browser, so it works whether or not biltema.fi offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, store, language, only_new, categories, only_tested, only_reduced.

### What does it return?

It returns url, page, items, query, store, total, guides, categories, has_next_page.

### Do I need to be logged in to biltema.fi?

No. It only uses pages of biltema.fi that are reachable without signing in.

### Does it change anything on biltema.fi, or only read data?

It only reads. It looks things up on biltema.fi and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biltema.fi/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biltema.fi/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biltema.fi/search-products
