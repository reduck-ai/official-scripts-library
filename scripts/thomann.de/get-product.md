# Get Thomann product

Automatically get Thomann product on thomann.de. Get a Thomann product by its article number or link: price in euros, availability, stock, rating, description and features.

- Site: thomann.de
- Address: `reduck/thomann.de/get-product`
- Updated: 2026-12-05 (v7)
- Author: Reduck AI (reduck)

## About

Use it to check the price and stock of an instrument or piece of music gear. Get the article number from Search Thomann products. An unknown article number or link gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/thomann.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/thomann.de/get-product
```

## Input

- `product` (string, required): The article number (e.g. 281000) or the thomann.de product link (…/de/<name>.htm).

## Output

- `url` (string, required): The product's thomann.de page; Get Thomann product takes it.
- `article_number` (string, required)
- `name` (string | null, optional): Brand and model, as the page writes them.
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `price` (number | null, optional): The price the page shows, in euros, VAT included.
- `stock` (integer | null, optional)
- `images` (array, optional): Every picture of the product page's gallery, main one first, over https.
- `rating` (number | null, optional): Out of 5.
- `b_stock` (boolean, optional)
- `currency` (string, optional): The currency of price: EUR.
- `features` (array, optional)
- `subtitle` (string | null, optional)
- `available` (boolean, optional)
- `list_price` (number | null, optional): The struck-through price, when the page shows one.
- `description` (string | null, optional)
- `availability` (string | null, optional): The availability text of the page, e.g. "Sofort lieferbar".
- `max_quantity` (integer | null, optional)
- `review_count` (integer, optional)

## FAQ

### What does "Get Thomann product" do?

Get one Thomann (thomann.de, Germany) product from its article number (as Search Thomann products returns it, e.g. 281000) or its thomann.de product link: article number, name, brand, model, subtitle, link, price and struck-through price in euros, availability, stock, the most that can be ordered, rating out of 5, review count, every picture of the product page's gallery, whether it is a B-stock item, the description and the feature list. An unknown article number or link fails with an error that says so. Works on a cloud browser without a proxy (it waits for Cloudflare's check to pass).

### How do I automatically get Thomann product on thomann.de?

Ask an AI agent connected to Reduck to run reduck/thomann.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thomann.de/get-product

### Is there a thomann.de API to get Thomann product?

You do not need one. "Get Thomann product" drives the real thomann.de pages in a browser, so it works whether or not thomann.de offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, brand, model, price, stock, images, rating, b_stock, currency, features, subtitle, available, list_price, description, availability, max_quantity, review_count, article_number.

### Do I need to be logged in to thomann.de?

No. It only uses pages of thomann.de that are reachable without signing in.

### Does it change anything on thomann.de, or only read data?

It only reads. It looks things up on thomann.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/thomann.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thomann.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/thomann.de/get-product
