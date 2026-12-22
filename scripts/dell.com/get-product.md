# Get a Dell product

Automatically get a Dell product on dell.com. Get one product of the Dell US store with its price, availability and configurations.

- Site: dell.com
- Address: `reduck/dell.com/get-product`
- Updated: 2026-12-21 (v6)
- Author: Reduck AI (reduck)

## About

Give it a product id or link. Use it to check a price or compare the configurations of a computer. You get the name, price, list price, availability, rating, images and configurations. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dell.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dell.com/get-product
```

## Input

- `product` (string, required): Product id (e.g. "se2426h" or "dx13260_so_42") or the link of a Dell US product page.
- `zipCode` (string, optional): A US ZIP code the delivery line is for, e.g. "10001". Without it, the store picks one from the visitor's address.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Dell price in USD.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string, required)
- `delivery` (string | null, required): The product's delivery line, e.g. Get it free by Thursday, Dec 24.
- `ships_to` (string | null, required): The ZIP code the store names for the delivery line.
- `condition` (string | null, required): Null: the store sells new items and states no condition.
- `availability` (string | null, required): The product's stock line, else its delivery line, in the store's words.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the delivery line says free.
- `mpn` (string | null, optional)
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `seller` (string | null, optional)
- `variants` (array, optional): Other configurations or colors of the same model, each with its own product id.
- `list_price` (number | null, optional): Price before discount (estimated value) in USD.
- `description` (string | null, optional)
- `stock_status` (string | null, optional): The stock status of the page's data, e.g. instock, or available / unavailable from its Add to Cart button.

## FAQ

### What does "Get a Dell product" do?

Read one product of the Dell US store by its id or link: name, price, list price, availability, rating, images and configurations.

### How do I automatically get a Dell product on dell.com?

Ask an AI agent connected to Reduck to run reduck/dell.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dell.com/get-product

### Is there a dell.com API to get a Dell product?

You do not need one. "Get a Dell product" drives the real dell.com pages in a browser, so it works whether or not dell.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, mpn, sku, url, gtin, name, brand, model, price, images, rating, seller, currency, delivery, ships_to, variants, condition, list_price, description, availability, review_count, stock_status, shipping_price.

### Do I need to be logged in to dell.com?

No. It only uses pages of dell.com that are reachable without signing in.

### Does it change anything on dell.com, or only read data?

It only reads. It looks things up on dell.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dell.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dell.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dell.com/get-product
