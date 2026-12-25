# Get Farmers product

Automatically get Farmers product on farmers.co.nz. Read one product page of the New Zealand department store Farmers (farmers.co.nz), from its URL or its product number: name, brand, price in New Zealand dollars, price before the discount and the end of the offer, pictures, stock line, delivery line and its price, collect in store line, category path, description, and its options (colour, size) with the ones that are out of stock. Farmers delivers only within New Zealand: most items at one price for the country, large items at a price that depends on the address, for which delivery gives the starting price and shipping_price is null. The store shows no ratings and no reviews: these are null. A number or a URL that opens no product is refused with the cause not_found.

- Site: farmers.co.nz
- Address: `reduck/farmers.co.nz/get-product`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/farmers.co.nz/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/farmers.co.nz/get-product
```

## Input

- `id` (string, optional): The product number, for example 6745257 (product_id of Search Farmers products). Give url or id.
- `url` (string, optional): The URL of the product page on farmers.co.nz. Give url or id.

## Output

- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price the page shows first. When it shows a range for its options, the lowest one: price_text has the range.
- `badges` (array, required)
- `images` (array, required)
- `rating` (number | null, required): Null: Farmers shows no ratings.
- `options` (array, required): What the shopper chooses on the page, such as Colour and Size. Empty for a product with no options.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: the page names no delivery place. Farmers delivers within New Zealand.
- `condition` (string | null, required): Null: the page states no condition.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The crossed-out price before the discount. Null when the page shows none.
- `offer_ends` (string | null, required): The end of the offer as the page writes it, for example OFFER ENDS 31 Dec 2026.
- `price_text` (string | null, required)
- `product_id` (string, required)
- `description` (string | null, required)
- `availability` (string | null, required): The stock line of the page, else its delivery line, else its collect in store line.
- `review_count` (integer | null, required): Null: Farmers shows no reviews.
- `shipping_price` (number | null, required): What delivery in New Zealand adds to the price. Null when the page shows no single amount, as for large items, whose delivery line gives a price from which it starts.
- `collect_in_store` (string | null, required)

## FAQ

### What does "Get Farmers product" do?

Read one product page of the New Zealand department store Farmers (farmers.co.nz), from its URL or its product number: name, brand, price in New Zealand dollars, price before the discount and the end of the offer, pictures, stock line, delivery line and its price, collect in store line, category path, description, and its options (colour, size) with the ones that are out of stock. Farmers delivers only within New Zealand: most items at one price for the country, large items at a price that depends on the address, for which delivery gives the starting price and shipping_price is null. The store shows no ratings and no reviews: these are null. A number or a URL that opens no product is refused with the cause not_found.

### How do I automatically get Farmers product on farmers.co.nz?

Ask an AI agent connected to Reduck to run reduck/farmers.co.nz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farmers.co.nz/get-product

### Is there a farmers.co.nz API to get Farmers product?

You do not need one. "Get Farmers product" drives the real farmers.co.nz pages in a browser, so it works whether or not farmers.co.nz offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns url, name, brand, price, badges, images, rating, options, currency, delivery, ships_to, condition, breadcrumb, list_price, offer_ends, price_text, product_id, description, availability, review_count, shipping_price, collect_in_store.

### Do I need to be logged in to farmers.co.nz?

No. It only uses pages of farmers.co.nz that are reachable without signing in.

### Does it change anything on farmers.co.nz, or only read data?

It only reads. It looks things up on farmers.co.nz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/farmers.co.nz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farmers.co.nz/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/farmers.co.nz/get-product
