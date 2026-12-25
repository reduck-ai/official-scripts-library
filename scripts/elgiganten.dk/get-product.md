# Get Elgiganten Denmark product

Automatically get Elgiganten Denmark product on elgiganten.dk. Read one product of elgiganten.dk (Denmark) from its URL or its article number, as Search Elgiganten Denmark products returns them: name, price in DKK and the earlier price when the page shows one, pictures, stock lines, rating and review count, brand, seller, EAN, manufacturer number, description and breadcrumb. Delivery dates and costs depend on a postcode the page asks for, so delivery and shipping_price are null. A product that does not exist fails with cause not_found.

- Site: elgiganten.dk
- Address: `reduck/elgiganten.dk/get-product`
- Updated: 2026-12-24 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elgiganten.dk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elgiganten.dk/get-product
```

## Input

- `id` (string, optional): The article number, the id of Search Elgiganten Denmark products. Give url or id.
- `url` (string, optional): The product's link on elgiganten.dk, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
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

### What does "Get Elgiganten Denmark product" do?

Read one product of elgiganten.dk (Denmark) from its URL or its article number, as Search Elgiganten Denmark products returns them: name, price in DKK and the earlier price when the page shows one, pictures, stock lines, rating and review count, brand, seller, EAN, manufacturer number, description and breadcrumb. Delivery dates and costs depend on a postcode the page asks for, so delivery and shipping_price are null. A product that does not exist fails with cause not_found.

### How do I automatically get Elgiganten Denmark product on elgiganten.dk?

Ask an AI agent connected to Reduck to run reduck/elgiganten.dk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elgiganten.dk/get-product

### Is there a elgiganten.dk API to get Elgiganten Denmark product?

You do not need one. "Get Elgiganten Denmark product" drives the real elgiganten.dk pages in a browser, so it works whether or not elgiganten.dk offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, mpn, url, gtin, name, brand, price, images, rating, seller, currency, delivery, ships_to, condition, breadcrumb, list_price, description, stock_lines, availability, review_count, shipping_price.

### Do I need to be logged in to elgiganten.dk?

No. It only uses pages of elgiganten.dk that are reachable without signing in.

### Does it change anything on elgiganten.dk, or only read data?

It only reads. It looks things up on elgiganten.dk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elgiganten.dk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elgiganten.dk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elgiganten.dk/get-product
