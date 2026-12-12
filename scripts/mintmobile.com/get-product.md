# Get a Mint Mobile device

Automatically get a Mint Mobile device on mintmobile.com. Get one device sold on mintmobile.com (a phone or a smartwatch) from its URL, as list_deals and search-products return it: id, name, brand, model, type, condition, badge, the variant the page selects with its price, price before a reduction and stock, every variant with its options as the page names them (colour, storage, case size, band…), sku, price, price before a reduction and stock, the colours, the discount and the offers the page shows (with their banner and terms), the specs, the protection plans, the order limit and the pictures. Prices are in US dollars. Mint shows no ratings or reviews. A URL whose device the site does not know is refused. Run it on a managed browser with a US proxy (browser: "cloud", country: "US") like the other Mint scripts: the site stops serving its pages' scripts to other browsers after a few loads.

- Site: mintmobile.com
- Address: `reduck/mintmobile.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mintmobile.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/get-product
```

## Input

- `url` (string, required): A device page, such as https://www.mintmobile.com/devices/google-pixel-11/13630805, as list_deals and search-products return it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `slug` (string | null, optional)
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `price` (number | null, optional): The price of the selected variant.
- `specs` (object, optional): The page's specs as the site names them (display, camera, OS, battery…).
- `colors` (array, optional)
- `images` (array, optional)
- `offers` (array, optional): The promotions the page attaches to the device (e.g. a plan offer).
- `currency` (string, optional)
- `in_stock` (boolean | null, optional)
- `variants` (array, optional)
- `condition` (string | null, optional)
- `discounts` (array, optional)
- `image_url` (string | null, optional)
- `list_price` (number | null, optional): The regular price of the selected variant; equal to price when there is no reduction.
- `device_type` (string | null, optional): As the site files it, e.g. Android, iOS or Smartwatch.
- `max_quantity` (integer | null, optional)
- `preorder_message` (string | null, optional)
- `protection_plans` (array, optional)
- `selected_variant` (object | null, optional)

## FAQ

### What does "Get a Mint Mobile device" do?

Get one device sold on mintmobile.com (a phone or a smartwatch) from its URL, as list_deals and search-products return it: id, name, brand, model, type, condition, badge, the variant the page selects with its price, price before a reduction and stock, every variant with its options as the page names them (colour, storage, case size, band…), sku, price, price before a reduction and stock, the colours, the discount and the offers the page shows (with their banner and terms), the specs, the protection plans, the order limit and the pictures. Prices are in US dollars. Mint shows no ratings or reviews. A URL whose device the site does not know is refused. Run it on a managed browser with a US proxy (browser: "cloud", country: "US") like the other Mint scripts: the site stops serving its pages' scripts to other browsers after a few loads.

### How do I automatically get a Mint Mobile device on mintmobile.com?

Ask an AI agent connected to Reduck to run reduck/mintmobile.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/get-product

### Is there a mintmobile.com API to get a Mint Mobile device?

You do not need one. "Get a Mint Mobile device" drives the real mintmobile.com pages in a browser, so it works whether or not mintmobile.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, slug, badge, brand, model, price, specs, colors, images, offers, currency, in_stock, variants, condition, discounts, image_url, list_price, device_type, max_quantity, preorder_message, protection_plans, selected_variant.

### Do I need to be logged in to mintmobile.com?

No. It only uses pages of mintmobile.com that are reachable without signing in.

### Does it change anything on mintmobile.com, or only read data?

It only reads. It looks things up on mintmobile.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mintmobile.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mintmobile.com/get-product
