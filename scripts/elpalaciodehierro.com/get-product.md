# Get El Palacio de Hierro product

Automatically get El Palacio de Hierro product on elpalaciodehierro.com. Read one product of elpalaciodehierro.com (Mexico) from its URL or its id: name, brand, price and price before a discount in Mexican pesos, the discount label, the promotion label, every picture of its gallery, its options (colour, size) with the state of each value, its stock message, the delivery line, the description, SKU and model, the specification rows and the breadcrumb. The store shows no ratings or reviews. A link that sends to another product fails with an error that names it; an unknown id fails with a UserError.

- Site: elpalaciodehierro.com
- Address: `reduck/elpalaciodehierro.com/get-product`
- Updated: 2026-12-23 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elpalaciodehierro.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elpalaciodehierro.com/get-product
```

## Input

- `id` (string, optional): The product id (the number at the end of its URL, before .html). Give url or id.
- `url` (string, optional): The product page, as search-products or list_deals returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `options` (array, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line under the button, as written ("Envío gratis en compras superiores a $399.00 M.N.").
- `ships_to` (string | null, required): Null: the page names no place for its delivery line, which holds for all of Mexico.
- `condition` (string | null, required)
- `list_price` (number | null, required)
- `availability` (string | null, required): The stock message of the page, as written. Null when it shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says delivery is free with no condition. Null when free delivery depends on a minimum purchase, as the page usually says.
- `sku` (string | null, optional)
- `badge` (string | null, optional): The promotion label under the price ("Cupón 10%: PALACIO").
- `model` (string | null, optional)
- `requested` (string, optional)
- `breadcrumb` (array, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `discount_label` (string | null, optional): The discount badge on the picture, as written ("-60%").
- `specifications` (object, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get El Palacio de Hierro product" do?

Read one product of elpalaciodehierro.com (Mexico) from its URL or its id: name, brand, price and price before a discount in Mexican pesos, the discount label, the promotion label, every picture of its gallery, its options (colour, size) with the state of each value, its stock message, the delivery line, the description, SKU and model, the specification rows and the breadcrumb. The store shows no ratings or reviews. A link that sends to another product fails with an error that names it; an unknown id fails with a UserError.

### How do I automatically get El Palacio de Hierro product on elpalaciodehierro.com?

Ask an AI agent connected to Reduck to run reduck/elpalaciodehierro.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elpalaciodehierro.com/get-product

### Is there a elpalaciodehierro.com API to get El Palacio de Hierro product?

You do not need one. "Get El Palacio de Hierro product" drives the real elpalaciodehierro.com pages in a browser, so it works whether or not elpalaciodehierro.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, sku, url, name, badge, brand, model, price, images, rating, options, currency, delivery, ships_to, condition, requested, breadcrumb, list_price, price_text, description, availability, review_count, discount_label, shipping_price, specifications, list_price_text.

### Do I need to be logged in to elpalaciodehierro.com?

No. It only uses pages of elpalaciodehierro.com that are reachable without signing in.

### Does it change anything on elpalaciodehierro.com, or only read data?

It only reads. It looks things up on elpalaciodehierro.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elpalaciodehierro.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elpalaciodehierro.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elpalaciodehierro.com/get-product
