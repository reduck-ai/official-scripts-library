# Get Elgiganten product

Automatically get Elgiganten product on elgiganten.se. Read one product of elgiganten.se (Sweden) from its URL or its article number (Varukod), as search-products returns them: name, price in SEK and the earlier price when the page shows one, pictures, stock lines, rating and review count, brand, seller, EAN, manufacturer number, condition, description and breadcrumb. Delivery dates and costs depend on a postcode the page asks for, so delivery and shipping_price are null.

- Site: elgiganten.se
- Address: `reduck/elgiganten.se/get-product`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elgiganten.se/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elgiganten.se/get-product
```

## Input

- `id` (string, optional): The article number (Varukod), the id of search-products. Give url or id.
- `url` (string, optional): The product's link on elgiganten.se, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `mpn` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `seller` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `stock_lines` (array, optional)

## FAQ

### What does "Get Elgiganten product" do?

Read one product of elgiganten.se (Sweden) from its URL or its article number (Varukod), as search-products returns them: name, price in SEK and the earlier price when the page shows one, pictures, stock lines, rating and review count, brand, seller, EAN, manufacturer number, condition, description and breadcrumb. Delivery dates and costs depend on a postcode the page asks for, so delivery and shipping_price are null.

### How do I automatically get Elgiganten product on elgiganten.se?

Ask an AI agent connected to Reduck to run reduck/elgiganten.se/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elgiganten.se/get-product

### Is there a elgiganten.se API to get Elgiganten product?

You do not need one. "Get Elgiganten product" drives the real elgiganten.se pages in a browser, so it works whether or not elgiganten.se offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, mpn, url, gtin, name, brand, price, images, rating, seller, currency, delivery, condition, breadcrumb, list_price, description, stock_lines, availability, review_count, shipping_price.

### Do I need to be logged in to elgiganten.se?

No. It only uses pages of elgiganten.se that are reachable without signing in.

### Does it change anything on elgiganten.se, or only read data?

It only reads. It looks things up on elgiganten.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elgiganten.se/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elgiganten.se/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elgiganten.se/get-product
