# Search CompraGamer products

Automatically search CompraGamer products on compragamer.com. Search CompraGamer (Argentina) by free text, with the site's sort (featured, higher or lower price). Returns the results in page order, up to limit: each product's id, url, name, brand, price in Argentine pesos (the best price, paid by bank deposit or transfer), the struck-through price and the discount label when the card shows a discount, its sale logo and its picture. condition is Outlet on a used or open-box product. coupon is null: CompraGamer shows no coupon on its products. zipCode sets the delivery place, by an Argentine postal code of 4 digits: each product then has its delivery line, and ships_to names the place. Without it, CompraGamer names no place and gives no delivery date. A postal code that CompraGamer does not know fails with an error. When nothing matches, CompraGamer says so and shows other products: the script then returns no items and no_results true. complete is true when the list ended before limit.

- Site: compragamer.com
- Address: `reduck/compragamer.com/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/compragamer.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/compragamer.com/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "rtx 5060".
- `sort` (string, optional): Sort order of the site: featured (Destacados), higher_price (Mayor precio), lower_price (Menor precio). Omit for the site's relevance order.
- `limit` (integer, optional): Maximum number of results. The page shows 20 and loads more as it scrolls.
- `zipCode` (string, optional): Delivery postal code in Argentina, in 4 digits, e.g. "5000" (Córdoba) or "1414" (CABA). Omit it and CompraGamer names no delivery place and gives no delivery date.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `complete` (boolean, required): True when the list ended before limit.
- `currency` (string, required): ARS: Argentine pesos.
- `no_results` (boolean, required): True when CompraGamer says it found no result for the query.

## FAQ

### What does "Search CompraGamer products" do?

Search CompraGamer (Argentina) by free text, with the site's sort (featured, higher or lower price). Returns the results in page order, up to limit: each product's id, url, name, brand, price in Argentine pesos (the best price, paid by bank deposit or transfer), the struck-through price and the discount label when the card shows a discount, its sale logo and its picture. condition is Outlet on a used or open-box product. coupon is null: CompraGamer shows no coupon on its products. zipCode sets the delivery place, by an Argentine postal code of 4 digits: each product then has its delivery line, and ships_to names the place. Without it, CompraGamer names no place and gives no delivery date. A postal code that CompraGamer does not know fails with an error. When nothing matches, CompraGamer says so and shows other products: the script then returns no items and no_results true. complete is true when the list ended before limit.

### How do I automatically search CompraGamer products on compragamer.com?

Ask an AI agent connected to Reduck to run reduck/compragamer.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/compragamer.com/search-products

### Is there a compragamer.com API to search CompraGamer products?

You do not need one. "Search CompraGamer products" drives the real compragamer.com pages in a browser, so it works whether or not compragamer.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, zipCode.

### What does it return?

It returns url, items, query, complete, currency, no_results.

### Do I need to be logged in to compragamer.com?

No. It only uses pages of compragamer.com that are reachable without signing in.

### Does it change anything on compragamer.com, or only read data?

It only reads. It looks things up on compragamer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/compragamer.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/compragamer.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/compragamer.com/search-products
