# Get Continente product

Automatically get Continente product on continente.pt. Read one product of Continente Online (continente.pt) from its link or its id: name, brand, pack size, price in euros, the price before a discount and its label (PVPR) when the page shows one, the price per unit, the promotion badge, coupon (a discount with a condition, not in the price), the bottle deposit paid on top of the price, the free delivery line, the description, the EAN, the category path, the pictures of its gallery, and "Indisponível" as availability when it is unavailable. zipCode sets the Portuguese postcode of the home delivery, and a postcode with no delivery is refused. ships_to names the place, the site's default one without zipCode. Continente shows no rating or review on its products. A product the site no longer sells, or does not sell for that place, is refused with the cause not_found.

- Site: continente.pt
- Address: `reduck/continente.pt/get-product`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/continente.pt/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/continente.pt/get-product
```

## Input

- `id` (string, optional): The product id, as search-products gives it. Used when url is not given.
- `url` (string, optional): The link of the product's page, as search-products gives it.
- `zipCode` (string, optional): A Portuguese postcode for home delivery, with its 7 digits (4000-322). Without it, the site's default place: ships_to names it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): A discount with a condition that price does not include, in the site's words, such as one of the Continente loyalty card. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `deposit` (number | null, optional): The refundable deposit of the packaging, paid on top of price. Null when the page shows none.
- `quantity` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `unit_price` (string | null, optional)
- `badge_title` (string | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `deposit_text` (string | null, optional)
- `list_price_label` (string | null, optional)

## FAQ

### What does "Get Continente product" do?

Read one product of Continente Online (continente.pt) from its link or its id: name, brand, pack size, price in euros, the price before a discount and its label (PVPR) when the page shows one, the price per unit, the promotion badge, coupon (a discount with a condition, not in the price), the bottle deposit paid on top of the price, the free delivery line, the description, the EAN, the category path, the pictures of its gallery, and "Indisponível" as availability when it is unavailable. zipCode sets the Portuguese postcode of the home delivery, and a postcode with no delivery is refused. ships_to names the place, the site's default one without zipCode. Continente shows no rating or review on its products. A product the site no longer sells, or does not sell for that place, is refused with the cause not_found.

### How do I automatically get Continente product on continente.pt?

Ask an AI agent connected to Reduck to run reduck/continente.pt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/continente.pt/get-product

### Is there a continente.pt API to get Continente product?

You do not need one. "Get Continente product" drives the real continente.pt pages in a browser, so it works whether or not continente.pt offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, ean, url, name, brand, price, coupon, images, rating, deposit, currency, delivery, quantity, ships_to, condition, list_price, price_text, unit_price, badge_title, breadcrumbs, description, availability, deposit_text, review_count, shipping_price, list_price_label.

### Do I need to be logged in to continente.pt?

No. It only uses pages of continente.pt that are reachable without signing in.

### Does it change anything on continente.pt, or only read data?

It only reads. It looks things up on continente.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/continente.pt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/continente.pt/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/continente.pt/get-product
