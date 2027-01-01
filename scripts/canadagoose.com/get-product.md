# Get a Canada Goose product

Automatically get a Canada Goose product on canadagoose.com. Read one canadagoose.com product from its URL or its handle (the id that search-products returns): name, price, list price, currency, badge, warmth rating, selected colour, colours, sizes with their stock, pictures of the selected colour, the delivery line, description and the contract fields the page does not show as null. country picks the store of another country, as the site's country picker does (US by default); prices are then in that store's currency. A URL with a variant reads that colour.

- Site: canadagoose.com
- Address: `reduck/canadagoose.com/get-product`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canadagoose.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canadagoose.com/get-product
```

## Input

- `id` (string, optional): The product handle, as search-products returns it in id, e.g. junction-parka-black-disc-2602lb. Used when url is not given.
- `url` (string, optional): The product's URL on canadagoose.com, e.g. https://www.canadagoose.com/en-us/products/junction-parka-black-disc-2602lb?variant=53275514077408.
- `country` (string, optional): Country code of the store to read (US, CA, GB, DE, FR...), from the site's country picker. Default US.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `badge` (string | null, optional)
- `sizes` (array, optional)
- `colour` (string | null, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `warmth` (string | null, optional)
- `colours` (array, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `variant_id` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)

## FAQ

### What does "Get a Canada Goose product" do?

Read one canadagoose.com product from its URL or its handle (the id that search-products returns): name, price, list price, currency, badge, warmth rating, selected colour, colours, sizes with their stock, pictures of the selected colour, the delivery line, description and the contract fields the page does not show as null. country picks the store of another country, as the site's country picker does (US by default); prices are then in that store's currency. A URL with a variant reads that colour.

### How do I automatically get a Canada Goose product on canadagoose.com?

Ask an AI agent connected to Reduck to run reduck/canadagoose.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadagoose.com/get-product

### Is there a canadagoose.com API to get a Canada Goose product?

You do not need one. "Get a Canada Goose product" drives the real canadagoose.com pages in a browser, so it works whether or not canadagoose.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, url, name, badge, price, sizes, colour, coupon, images, rating, warmth, colours, category, currency, delivery, ships_to, condition, list_price, price_text, variant_id, description, availability, review_count, shipping_price.

### Do I need to be logged in to canadagoose.com?

No. It only uses pages of canadagoose.com that are reachable without signing in.

### Does it change anything on canadagoose.com, or only read data?

It only reads. It looks things up on canadagoose.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canadagoose.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadagoose.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canadagoose.com/get-product
