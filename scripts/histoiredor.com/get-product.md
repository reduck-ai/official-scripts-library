# Get Histoire d'Or product

Automatically get Histoire d'Or product on histoiredor.com. Read one product or product set of Histoire d'Or (histoiredor.com) from its URL or its id (as Search Histoire d'Or products returns them), in its French store or, with country BE, its Belgian one: name, price in euros, price before a discount when the page shows one, pictures of its gallery, stock or delivery line, delivery, returns and click-and-collect lines, average rating and review count, selected options (colour, carat, ring size) and the colours offered, breadcrumb, brand and description. zipCode sets the first store the site's store locator lists for a postcode: ships_to then names it and store_availability gives the product's stock there; without it, or when the site has no store near the postcode, ships_to is the country. A country other than FR and BE is refused, and so is a link that leads to another product.

- Site: histoiredor.com
- Address: `reduck/histoiredor.com/get-product`
- Updated: 2026-12-24 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/histoiredor.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/histoiredor.com/get-product
```

## Input

- `id` (string, optional): The product id (for example 40660087397R30), when no URL is given.
- `url` (string, optional): The product's page on histoiredor.com, as Search Histoire d'Or products returns it.
- `country` (string, optional): Delivery country, as a code. The site's country picker offers two: FR (France) and BE (Belgium). Any other is refused. Default: the country of the URL, else France.
- `zipCode` (string, optional): A postcode of the delivery country (five digits in France, four in Belgium, with country BE). It sets the first store the site's store locator lists for it as the preferred store: ships_to then names it and store_availability gives the product's stock there.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The place the page names: the preferred store when zipCode found one (for example "Lyon - C.c. Carrefour La Part Dieu - Niveau 2"), else the country ("France", "Belgique"). Home delivery is the same in the whole country. Null when the page names none.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page gives free delivery only from a minimum basket.
- `brand` (string | null, optional)
- `pickup` (string | null, optional)
- `colours` (array, optional)
- `options` (array, optional)
- `returns` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `store_availability` (string | null, optional): The stock line of the store that ships_to names, in the page's words (for example "Faible quantité disponible en magasin"). Null without zipCode, or when the page shows none.

## FAQ

### What does "Get Histoire d'Or product" do?

Read one product or product set of Histoire d'Or (histoiredor.com) from its URL or its id (as Search Histoire d'Or products returns them), in its French store or, with country BE, its Belgian one: name, price in euros, price before a discount when the page shows one, pictures of its gallery, stock or delivery line, delivery, returns and click-and-collect lines, average rating and review count, selected options (colour, carat, ring size) and the colours offered, breadcrumb, brand and description. zipCode sets the first store the site's store locator lists for a postcode: ships_to then names it and store_availability gives the product's stock there; without it, or when the site has no store near the postcode, ships_to is the country. A country other than FR and BE is refused, and so is a link that leads to another product.

### How do I automatically get Histoire d'Or product on histoiredor.com?

Ask an AI agent connected to Reduck to run reduck/histoiredor.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/histoiredor.com/get-product

### Is there a histoiredor.com API to get Histoire d'Or product?

You do not need one. "Get Histoire d'Or product" drives the real histoiredor.com pages in a browser, so it works whether or not histoiredor.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country, zipCode.

### What does it return?

It returns id, url, name, brand, price, images, pickup, rating, colours, options, returns, currency, delivery, ships_to, condition, breadcrumb, list_price, price_text, description, availability, review_count, shipping_price, store_availability.

### Do I need to be logged in to histoiredor.com?

No. It only uses pages of histoiredor.com that are reachable without signing in.

### Does it change anything on histoiredor.com, or only read data?

It only reads. It looks things up on histoiredor.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/histoiredor.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/histoiredor.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/histoiredor.com/get-product
