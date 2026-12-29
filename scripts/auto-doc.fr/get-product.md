# Get AUTODOC France (auto-doc.fr) product

Automatically get AUTODOC France (auto-doc.fr) product on auto-doc.fr. Read one car part or tyre of AUTODOC France (auto-doc.fr) from its URL or its numeric id, as Search AUTODOC France car parts returns them: name and the line under it, brand, article number, EAN, price in euros with VAT and its unit, the price of a set (tyres), the recommended retail price (PVC) and discount when shown, the credit line for the old part, the other volumes of an oil with their prices, stock line, delivery date line, seller, condition, badges, pictures, rating on a 10-point scale and review count, category path, every specification, OE numbers and the customer reviews the page carries. The site gives the delivery line a moment after the page, and sometimes not in time: delivery is then null, though the part is in stock. shipping_price is 0 when the page says delivery is free, as for some marketplace sellers; otherwise the price is without delivery costs, and it is null. A part out of stock keeps its last price, and availability says so. An id the shop no longer has, or that leads to another part, fails with cause "not_found". The page does not confirm that a part fits a given car. The shop has no choice of delivery place, and shows no coupon on a product.

- Site: auto-doc.fr
- Address: `reduck/auto-doc.fr/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/auto-doc.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/auto-doc.fr/get-product
```

## Input

- `url` (string, required): The product's URL on auto-doc.fr (https://www.auto-doc.fr/ridex/7998995, or https://www.auto-doc.fr/pneus/kleber-3528700029291-002929 for a tyre) or its numeric id (7998995).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `sizes` (array, optional): The volumes of an oil or a fluid, each a product of its own. Empty when the page lists none.
- `badges` (array, optional)
- `coupon` (string | null, optional): Null: the site shows no coupon on a product, its reductions are already in the price.
- `images` (array, optional)
- `rating` (number | null, optional)
- `deposit` (string | null, optional): What the page says of the credit given when the old part is returned, in its words. Null when it says nothing.
- `reviews` (array, optional)
- `sold_by` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `ships_to` (string | null, optional): Null: the site names no place for its delivery line.
- `subtitle` (string | null, optional)
- `condition` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `oe_numbers` (array, optional)
- `price_text` (string | null, optional)
- `price_unit` (string | null, optional): What is written beside the price, when the page says it: "/ Prix par pièce", or the price of a litre.
- `rating_max` (number, optional)
- `price_notes` (array, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `delivery_date` (string | null, optional)
- `article_number` (string | null, optional)
- `shipping_price` (number | null, optional): 0 when the page says delivery is free. Null otherwise: the price is without delivery costs, which depend on the amount of the order.
- `specifications` (array, optional)
- `list_price_text` (string | null, optional)
- `pack_price_text` (string | null, optional): The second price line of a part the shop proposes in sets ("267,96 €/Prix pour 4 articles").

## FAQ

### What does "Get AUTODOC France (auto-doc.fr) product" do?

Read one car part or tyre of AUTODOC France (auto-doc.fr) from its URL or its numeric id, as Search AUTODOC France car parts returns them: name and the line under it, brand, article number, EAN, price in euros with VAT and its unit, the price of a set (tyres), the recommended retail price (PVC) and discount when shown, the credit line for the old part, the other volumes of an oil with their prices, stock line, delivery date line, seller, condition, badges, pictures, rating on a 10-point scale and review count, category path, every specification, OE numbers and the customer reviews the page carries. The site gives the delivery line a moment after the page, and sometimes not in time: delivery is then null, though the part is in stock. shipping_price is 0 when the page says delivery is free, as for some marketplace sellers; otherwise the price is without delivery costs, and it is null. A part out of stock keeps its last price, and availability says so. An id the shop no longer has, or that leads to another part, fails with cause "not_found". The page does not confirm that a part fits a given car. The shop has no choice of delivery place, and shows no coupon on a product.

### How do I automatically get AUTODOC France (auto-doc.fr) product on auto-doc.fr?

Ask an AI agent connected to Reduck to run reduck/auto-doc.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.fr/get-product

### Is there a auto-doc.fr API to get AUTODOC France (auto-doc.fr) product?

You do not need one. "Get AUTODOC France (auto-doc.fr) product" drives the real auto-doc.fr pages in a browser, so it works whether or not auto-doc.fr offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, ean, url, name, brand, price, sizes, badges, coupon, images, rating, deposit, reviews, sold_by, currency, delivery, discount, ships_to, subtitle, condition, breadcrumb, list_price, oe_numbers, price_text, price_unit, rating_max, price_notes, availability, review_count, delivery_date, article_number, shipping_price, specifications, list_price_text, pack_price_text.

### Do I need to be logged in to auto-doc.fr?

No. It only uses pages of auto-doc.fr that are reachable without signing in.

### Does it change anything on auto-doc.fr, or only read data?

It only reads. It looks things up on auto-doc.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/auto-doc.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/auto-doc.fr/get-product
