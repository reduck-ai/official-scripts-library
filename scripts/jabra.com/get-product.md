# Get Jabra US product

Automatically get Jabra US product on jabra.com. Read one product of Jabra's US store (www.jabra.com) from its product page or buy page URL, as List Jabra US deals and Search Jabra US products return them, optionally with the SKU of one version. Returns the product family (id, name, selling point, features, warranty, support page), the option pickers of its buy page (for example Connectivity, Optimized for, Include charging stand) and every version (SKU) with its name, model, options, pictures, price and price before the discount in US dollars, discount, the store's callout and availability state, plus the selected version (the SKU asked, else the page's default) and its price. Customer reviews are returned when the store has some for the product. A product without a buy page fails with a user error. Jabra sends browsers outside the US to another country's store: run it on a managed browser with a US proxy (browser: "cloud", country: "US").

- Site: jabra.com
- Address: `reduck/jabra.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jabra.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jabra.com/get-product
```

## Input

- `url` (string, required): The product page or its buy page, e.g. https://www.jabra.com/business/office-headsets/jabra-evolve/jabra-evolve2-75 (its buy page ends with /buy).
- `sku` (string, optional): The SKU of one version, from variants, e.g. 27599-999-999. Omit for the page's default version.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `variants` (array, required)
- `family_id` (string, required)
- `price` (number | null, optional): Of the selected version, in USD.
- `images` (array, optional): Of the selected version.
- `options` (array, optional)
- `reviews` (array, optional)
- `segment` (string | null, optional)
- `currency` (string | null, optional)
- `features` (array, optional)
- `warranty` (string | null, optional)
- `image_url` (string | null, optional)
- `list_price` (number | null, optional): Of the selected version, when the store marks it discounted.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `product_url` (string | null, optional)
- `support_url` (string | null, optional)
- `selected_sku` (string | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Jabra US product" do?

Read one product of Jabra's US store (www.jabra.com) from its product page or buy page URL, as List Jabra US deals and Search Jabra US products return them, optionally with the SKU of one version. Returns the product family (id, name, selling point, features, warranty, support page), the option pickers of its buy page (for example Connectivity, Optimized for, Include charging stand) and every version (SKU) with its name, model, options, pictures, price and price before the discount in US dollars, discount, the store's callout and availability state, plus the selected version (the SKU asked, else the page's default) and its price. Customer reviews are returned when the store has some for the product. A product without a buy page fails with a user error. Jabra sends browsers outside the US to another country's store: run it on a managed browser with a US proxy (browser: "cloud", country: "US").

### How do I automatically get Jabra US product on jabra.com?

Ask an AI agent connected to Reduck to run reduck/jabra.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jabra.com/get-product

### Is there a jabra.com API to get Jabra US product?

You do not need one. "Get Jabra US product" drives the real jabra.com pages in a browser, so it works whether or not jabra.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: sku.

### What does it return?

It returns url, name, price, images, options, reviews, segment, currency, features, variants, warranty, family_id, image_url, list_price, price_text, description, product_url, support_url, selected_sku, list_price_text.

### Do I need to be logged in to jabra.com?

No. It only uses pages of jabra.com that are reachable without signing in.

### Does it change anything on jabra.com, or only read data?

It only reads. It looks things up on jabra.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jabra.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jabra.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jabra.com/get-product
