# Get Veepee product

Automatically get Veepee product on veepee.fr. Get one Veepee product: price, retail price, discount, images and the stock left for each size.

- Site: veepee.fr
- Address: `reduck/veepee.fr/get-product`
- Updated: 2026-12-02 (v2)
- Author: Reduck AI (reduck)

## About

Use it to check a product of a Veepee sale from the link that Search Veepee products gives. You get the name, sale, seller, prices in euros, details, and each size or model with its stock. It needs a browser signed in to a Veepee member account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/veepee.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/veepee.fr/get-product
```

## Input

- `url` (string, required): The product's link as Search Veepee products returns it (https://www.veepee.fr/gr/product/<sale id>/<product id>).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `options` (array, required)
- `sale_id` (string, required)
- `price` (number | null, optional)
- `images` (array, optional)
- `seller` (string | null, optional)
- `details` (string | null, optional)
- `currency` (string, optional)
- `retail_price` (number | null, optional)
- `discount_percent` (number | null, optional)

## FAQ

### What does "Get Veepee product" do?

Read one veepee.fr product by its link: name, sale, seller, price, retail price and discount in euros, images, details, and every size or model with its option id and the stock left. Takes the link Search Veepee products returns; needs a signed-in Veepee member.

### How do I automatically get Veepee product on veepee.fr?

Ask an AI agent connected to Reduck to run reduck/veepee.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/veepee.fr/get-product

### Is there a veepee.fr API to get Veepee product?

You do not need one. "Get Veepee product" drives the real veepee.fr pages in a browser, so it works whether or not veepee.fr offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, price, images, seller, details, options, sale_id, currency, retail_price, discount_percent.

### Do I need to be logged in to veepee.fr?

Yes. It acts as you on veepee.fr: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for veepee.fr.

### Does it change anything on veepee.fr, or only read data?

It only reads. It looks things up on veepee.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/veepee.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/veepee.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/veepee.fr/get-product
