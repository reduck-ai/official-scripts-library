# Get a Canadian Appliance Source product

Automatically get a Canadian Appliance Source product on canadianappliance.ca. Reads one product of canadianappliance.ca (Canadian Appliance Source) from its page link or its model number: name, online price in CAD and the earlier price it shows, stock in the selected region, delivery option and its price, rating and review count, pictures and identifiers. Prices and stock are for the region the site picks (Ontario by default), named in ships_to. Fails when the model number matches no product.

- Site: canadianappliance.ca
- Address: `reduck/canadianappliance.ca/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canadianappliance.ca/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canadianappliance.ca/get-product
```

## Input

- `id` (string, optional): The model number (SHE53B75UC), when no link is known.
- `url` (string, optional): A canadianappliance.ca product link, as search-products returns it.

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `title` (string | null, optional)
- `coupon` (string | null, optional): The promotions shown beside the price (a brand promo, Mix & Match), each on its own line, in the page's words: what to buy with this item to save, and how much.
- `images` (array, optional)
- `rating` (number | null, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `showrooms` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `price_label` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)

## FAQ

### What does "Get a Canadian Appliance Source product" do?

Reads one product of canadianappliance.ca (Canadian Appliance Source) from its page link or its model number: name, online price in CAD and the earlier price it shows, stock in the selected region, delivery option and its price, rating and review count, pictures and identifiers. Prices and stock are for the region the site picks (Ontario by default), named in ships_to. Fails when the model number matches no product.

### How do I automatically get a Canadian Appliance Source product on canadianappliance.ca?

Ask an AI agent connected to Reduck to run reduck/canadianappliance.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadianappliance.ca/get-product

### Is there a canadianappliance.ca API to get a Canadian Appliance Source product?

You do not need one. "Get a Canadian Appliance Source product" drives the real canadianappliance.ca pages in a browser, so it works whether or not canadianappliance.ca offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, gtin, name, brand, price, title, coupon, images, rating, category, currency, delivery, discount, ships_to, condition, showrooms, list_price, price_text, price_label, availability, review_count, shipping_price.

### Do I need to be logged in to canadianappliance.ca?

No. It only uses pages of canadianappliance.ca that are reachable without signing in.

### Does it change anything on canadianappliance.ca, or only read data?

It only reads. It looks things up on canadianappliance.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canadianappliance.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadianappliance.ca/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canadianappliance.ca/get-product
