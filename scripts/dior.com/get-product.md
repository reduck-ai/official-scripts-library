# Get Dior product

Automatically get Dior product on dior.com. Read one product of Dior (dior.com), fashion or beauty, from its link or its id, as Search Dior products returns them. Returns name, subtitle, price and currency, pictures of the gallery, stock line, delivery line and delivery price, colour, material, breadcrumb, description, tags, rating and review count, every size or shade with whether it is available and its price, and the other colours of a fashion product with their links. A fashion product with several sizes shows no delivery line before a size is chosen, and a beauty page shows none at all: delivery is then null, and so is availability unless the product cannot be bought online. The fashion shop shows no ratings. Reviews themselves are not returned. country reads the product in the store of another country that Dior delivers to, with its price, currency and language; without it, the store of the link is used, or the United States. A product that the store does not have fails with cause not_found, and so does a link that Dior sends to another product.

- Site: dior.com
- Address: `reduck/dior.com/get-product`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dior.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dior.com/get-product
```

## Input

- `url` (string, required): The product's link, or its id: S2612OUWY_M030 (fashion), F068524009 or Y0000149 (beauty).
- `country` (string, optional): A country code (FR) to read the product in the store of that country, with delivery there. Default: the store of the link, else US.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows first: that of the selected size or shade.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when the page shows none.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The country the site names, in its words.
- `universe` (string, required)
- `condition` (string | null, required)
- `availability` (string | null, required): The stock line (Last piece available, Sold out online), else the delivery line. Null when the page shows neither.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 in the fashion shop where its pages say standard delivery is free. Null when the page shows no delivery price.
- `brand` (string, optional)
- `color` (string | null, optional)
- `badges` (array, optional)
- `material` (string | null, optional)
- `subtitle` (string | null, optional)
- `variants` (array, optional): The sizes of a fashion product, or the sizes or shades of a beauty product.
- `breadcrumb` (array, optional)
- `price_text` (string | null, optional): The price as a beauty page writes it.
- `description` (string | null, optional)
- `other_colors` (array, optional)
- `available_online` (boolean, optional): Whether the product, or the selected shade or size, can be bought online.

## FAQ

### What does "Get Dior product" do?

Read one product of Dior (dior.com), fashion or beauty, from its link or its id, as Search Dior products returns them. Returns name, subtitle, price and currency, pictures of the gallery, stock line, delivery line and delivery price, colour, material, breadcrumb, description, tags, rating and review count, every size or shade with whether it is available and its price, and the other colours of a fashion product with their links. A fashion product with several sizes shows no delivery line before a size is chosen, and a beauty page shows none at all: delivery is then null, and so is availability unless the product cannot be bought online. The fashion shop shows no ratings. Reviews themselves are not returned. country reads the product in the store of another country that Dior delivers to, with its price, currency and language; without it, the store of the link is used, or the United States. A product that the store does not have fails with cause not_found, and so does a link that Dior sends to another product.

### How do I automatically get Dior product on dior.com?

Ask an AI agent connected to Reduck to run reduck/dior.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dior.com/get-product

### Is there a dior.com API to get Dior product?

You do not need one. "Get Dior product" drives the real dior.com pages in a browser, so it works whether or not dior.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country.

### What does it return?

It returns id, url, name, brand, color, price, badges, images, rating, currency, delivery, material, ships_to, subtitle, universe, variants, condition, breadcrumb, price_text, description, availability, other_colors, review_count, shipping_price, available_online.

### Do I need to be logged in to dior.com?

No. It only uses pages of dior.com that are reachable without signing in.

### Does it change anything on dior.com, or only read data?

It only reads. It looks things up on dior.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dior.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dior.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dior.com/get-product
