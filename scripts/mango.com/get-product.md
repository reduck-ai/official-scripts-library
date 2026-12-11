# Get Mango product

Automatically get Mango product on mango.com. Read one product page of a Mango shop from its link (as Search Mango products returns it): name, reference, collection, family, link, tags the page shows (for example a promotion code), and each color with its price, crossed-out price and discount rate when the page shows them, currency, sizes with their stock (available or not), description features, measures, composition, washing rules, origin countries, last units and best seller flags, and images. Mango shows no reviews. A link that is not a Mango product page, or a product the shop no longer has, fails with an error that says so.

- Site: mango.com
- Address: `reduck/mango.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mango.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mango.com/get-product
```

## Input

- `url` (string, required): Link of the product page, for example https://shop.mango.com/us/en/p/women/dresses-and-jumpsuits/dresses/ribbed-lyocell-dress-with-bow-detail/37084079/32/00 (the url of Search Mango products). The country and language of the link choose the shop.

## Output

- `url` (string, required): Canonical link of the page read.
- `name` (string | null, required): Product name.
- `colors` (array, required): Every color of the product.
- `product_id` (string, required): Mango product reference.
- `tags` (array, optional): Tags the page shows on the product, as the shop writes them (for example a promotion code).
- `family` (string | null, optional): Main product family.
- `collection` (string | null, optional): Collection code.
- `selected_color_id` (string | null, optional): Color the link opens.

## FAQ

### What does "Get Mango product" do?

Read one product page of a Mango shop from its link (as Search Mango products returns it): name, reference, collection, family, link, tags the page shows (for example a promotion code), and each color with its price, crossed-out price and discount rate when the page shows them, currency, sizes with their stock (available or not), description features, measures, composition, washing rules, origin countries, last units and best seller flags, and images. Mango shows no reviews. A link that is not a Mango product page, or a product the shop no longer has, fails with an error that says so.

### How do I automatically get Mango product on mango.com?

Ask an AI agent connected to Reduck to run reduck/mango.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mango.com/get-product

### Is there a mango.com API to get Mango product?

You do not need one. "Get Mango product" drives the real mango.com pages in a browser, so it works whether or not mango.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, name, tags, colors, family, collection, product_id, selected_color_id.

### Do I need to be logged in to mango.com?

No. It only uses pages of mango.com that are reachable without signing in.

### Does it change anything on mango.com, or only read data?

It only reads. It looks things up on mango.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mango.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mango.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mango.com/get-product
