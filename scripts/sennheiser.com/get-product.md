# Get Sennheiser US product

Automatically get Sennheiser US product on sennheiser.com. Read one product of Sennheiser's US store (www.sennheiser.com, the pro audio store) from its page URL, as Search Sennheiser US products and List Sennheiser US deals return it. Returns its name, article number, brand, description, pictures, breadcrumb, the price and the price before a discount in US dollars as the page shows them (the store's price answer), the discount, availability, stock and whether it can be bought online. The store shows no ratings or reviews. A URL that is not a product page of the store fails with a user error.

- Site: sennheiser.com
- Address: `reduck/sennheiser.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sennheiser.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/get-product
```

## Input

- `url` (string, required): The product page, e.g. https://www.sennheiser.com/en-us/catalog/products/headphones/hd-490-pro/hd-490-pro-700286.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `article_number` (string | null, required)
- `brand` (string | null, optional)
- `price` (number | null, optional): In USD, before sales tax, as the page shows it; null when the store gives none.
- `images` (array, optional)
- `buyable` (boolean | null, optional)
- `currency` (string | null, optional)
- `discount` (number | null, optional): In USD, as the store gives it.
- `in_stock` (boolean | null, optional)
- `tax_note` (string | null, optional): e.g. plus applicable sales tax.
- `image_url` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The MSRP in USD, when the store marks the price as discounted.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): As the page's data states it, e.g. InStock, OutOfStock.
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Sennheiser US product" do?

Read one product of Sennheiser's US store (www.sennheiser.com, the pro audio store) from its page URL, as Search Sennheiser US products and List Sennheiser US deals return it. Returns its name, article number, brand, description, pictures, breadcrumb, the price and the price before a discount in US dollars as the page shows them (the store's price answer), the discount, availability, stock and whether it can be bought online. The store shows no ratings or reviews. A URL that is not a product page of the store fails with a user error.

### How do I automatically get Sennheiser US product on sennheiser.com?

Ask an AI agent connected to Reduck to run reduck/sennheiser.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/get-product

### Is there a sennheiser.com API to get Sennheiser US product?

You do not need one. "Get Sennheiser US product" drives the real sennheiser.com pages in a browser, so it works whether or not sennheiser.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, name, brand, price, images, buyable, currency, discount, in_stock, tax_note, image_url, breadcrumb, list_price, price_text, description, availability, article_number, list_price_text.

### Do I need to be logged in to sennheiser.com?

No. It only uses pages of sennheiser.com that are reachable without signing in.

### Does it change anything on sennheiser.com, or only read data?

It only reads. It looks things up on sennheiser.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sennheiser.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sennheiser.com/get-product
