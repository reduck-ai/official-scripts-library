# Get Victoria's Secret product

Automatically get Victoria's Secret product on victoriassecret.com. Get a Victoria's Secret US product's colors, sizes, prices and stock from its link.

- Site: victoriassecret.com
- Address: `reduck/victoriassecret.com/get-product`
- Updated: 2026-12-05 (v5)
- Author: Reduck AI (reduck)

## About

Use it to check a product before you buy. You get the name, category, description, rating, and every style and color with images and each size with its price in US dollars and stock left. The size's variant id goes into the Add to Victoria's Secret bag script. A link that leads to no product fails. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/victoriassecret.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/victoriassecret.com/get-product
```

## Input

- `product` (string, required): A Victoria's Secret US product link (the url of Search Victoria's Secret products), e.g. https://www.victoriassecret.com/us/vs/sleepwear-and-lingerie-catalog/5000000360?genericId=11295006&choice=7ZBO.

## Output

- `url` (string, required): The product's page, without the colour.
- `name` (string | null, required)
- `price` (number | null, required): The price in US dollars the page shows first: that of the colour the link names (else the colour the page shows on load), for its first size in stock. Null when the page shows no price.
- `images` (array, required): Every picture of the colour that `price` is for, main one first.
- `colours` (array, required)
- `currency` (string, required): USD.
- `product_id` (string, required)
- `brand` (string | null, optional)
- `rating` (number | null, optional)
- `category` (string | null, optional)
- `selected` (object | null, optional): The colour the link names (its genericId and choice), when the product has it.
- `list_price` (number | null, optional): The struck-through price beside `price`, when the page shows one.
- `description` (string | null, optional)

## FAQ

### What does "Get Victoria's Secret product" do?

Get one product of the Victoria's Secret US store by its product link: name, brand, category, description, rating, and every style and colour of it with its images and every size (and length or cup where the product has one) with its variant id (pass it to Add to Victoria's Secret bag), price and struck-through price in US dollars, availability and stock left. A link that leads to no product fails with an error that says so.

### How do I automatically get Victoria's Secret product on victoriassecret.com?

Ask an AI agent connected to Reduck to run reduck/victoriassecret.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/victoriassecret.com/get-product

### Is there a victoriassecret.com API to get Victoria's Secret product?

You do not need one. "Get Victoria's Secret product" drives the real victoriassecret.com pages in a browser, so it works whether or not victoriassecret.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, brand, price, images, rating, colours, category, currency, selected, list_price, product_id, description.

### Do I need to be logged in to victoriassecret.com?

No. It only uses pages of victoriassecret.com that are reachable without signing in.

### Does it change anything on victoriassecret.com, or only read data?

It only reads. It looks things up on victoriassecret.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/victoriassecret.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/victoriassecret.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/victoriassecret.com/get-product
