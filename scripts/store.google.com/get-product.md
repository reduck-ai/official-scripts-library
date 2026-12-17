# Get Google Store product

Automatically get Google Store product on store.google.com. Get one Google Store US product: price, whether you can buy it online and its options.

- Site: store.google.com
- Address: `reduck/store.google.com/get-product`
- Updated: 2026-12-05 (v3)
- Author: Reduck AI (reduck)

## About

Give the product's slug or link. You get the name, the price and struck-through price in US dollars, and each option panel, such as color or storage, with the options that are available. Pass the option labels to Add to Google Store cart. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/store.google.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/store.google.com/get-product
```

## Input

- `product` (string, required): The product's slug (the slug of Search Google Store products, e.g. pixel_buds_2a) or a store.google.com product link.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `slug` (string, required)
- `images` (array, required): Empty: the script does not read the pictures.
- `options` (array, required)
- `price` (number | null, optional)
- `buyable` (boolean, optional)
- `currency` (string, optional)
- `list_price` (number | null, optional)

## FAQ

### What does "Get Google Store product" do?

Get one product of the Google Store US (store.google.com/us) by its slug or link, from its buy page: name, link, price and struck-through price in US dollars as the page shows them, whether it can be bought online, and its option panels (e.g. color, storage, model/carrier) with each option's label and whether it is available. Pass option labels to Add to Google Store cart. An unknown product fails with an error that says so.

### How do I automatically get Google Store product on store.google.com?

Ask an AI agent connected to Reduck to run reduck/store.google.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/store.google.com/get-product

### Is there a store.google.com API to get Google Store product?

You do not need one. "Get Google Store product" drives the real store.google.com pages in a browser, so it works whether or not store.google.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, slug, price, images, buyable, options, currency, list_price.

### Do I need to be logged in to store.google.com?

No. It only uses pages of store.google.com that are reachable without signing in.

### Does it change anything on store.google.com, or only read data?

It only reads. It looks things up on store.google.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/store.google.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/store.google.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/store.google.com/get-product
