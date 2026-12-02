# Get Amazfit product

Automatically get Amazfit product on amazfit.com. Get the details of one product of the Amazfit US store: price, availability, options, variants and images.

- Site: amazfit.com
- Address: `reduck/amazfit.com/get-product`
- Updated: 2026-12-01 (v2)
- Author: Reduck AI (reduck)

## About

Use it before you add a product to the cart, to pick the right variant, for example a colour. You get the title, price and struck-through price in US dollars, the description and every variant with its price and availability. An unknown product fails with an error that says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazfit.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazfit.com/get-product
```

## Input

- `product` (string, required): Product handle (the handle of Search Amazfit products, e.g. "t-rex-3") or a us.amazfit.com product link.

## Output

- `url` (string, required)
- `title` (string | null, required)
- `handle` (string, required)
- `variants` (array, required)
- `product_id` (string, required)
- `tags` (array, optional)
- `type` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `options` (array, optional)
- `currency` (string, optional)
- `available` (boolean, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get Amazfit product" do?

Get one product of the Amazfit US store (us.amazfit.com) by its handle or product link: title, type, tags, link, price and struck-through price in US dollars, availability, description, options (e.g. colour) and every variant with its id (pass it to Add to Amazfit cart), title, SKU, price and availability, and the images. An unknown handle fails with an error that says so.

### How do I automatically get Amazfit product on amazfit.com?

Ask an AI agent connected to Reduck to run reduck/amazfit.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazfit.com/get-product

### Is there a amazfit.com API to get Amazfit product?

You do not need one. "Get Amazfit product" drives the real amazfit.com pages in a browser, so it works whether or not amazfit.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, tags, type, price, title, handle, images, options, currency, variants, available, list_price, product_id, description.

### Do I need to be logged in to amazfit.com?

No. It only uses pages of amazfit.com that are reachable without signing in.

### Does it change anything on amazfit.com, or only read data?

It only reads. It looks things up on amazfit.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazfit.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazfit.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazfit.com/get-product
