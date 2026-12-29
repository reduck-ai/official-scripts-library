# Get AUTODOC Italy (auto-doc.it) product

Automatically get AUTODOC Italy (auto-doc.it) product on auto-doc.it. Read one car part of AUTODOC Italy (auto-doc.it) from its URL or its numeric id, as Search AUTODOC Italy car parts returns them: name and the line under it, brand, article number, EAN, price in euros with VAT and its unit, the recommended retail price (PVC) and discount when shown, the price of the pack for a part sold in twos, the deposit line, stock line, delivery date line, seller, condition, badges, pictures, rating on a 10-point scale and review count, category path, every specification, OE numbers and the customer reviews the page carries. The site gives the delivery line a moment after the page, and sometimes not in time: delivery is then null, though the part is in stock; the search gives it too. shipping_price is 0 when the page says delivery is free, as for some marketplace sellers; otherwise the price is without delivery costs, which the page does not give, and it is null. A part out of stock keeps its last price, and availability says so. An id the shop no longer has, or that leads to another part, fails with cause "not_found". The page does not confirm that a part fits a given car. The shop has no choice of delivery place.

- Site: auto-doc.it
- Address: `reduck/auto-doc.it/get-product`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/auto-doc.it/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/auto-doc.it/get-product
```

## Input

- `url` (string, required): The product's URL on auto-doc.it (https://www.auto-doc.it/ridex/7998953, or https://www.auto-doc.it/pneumatici/star-performer-6959956786411-221031462 for a tyre) or its numeric id (7998953).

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
- `deposit` (string | null, optional): What the page says of a deposit on the old part, in its words. Null when it says nothing.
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
- `price_unit` (string | null, optional): What is written beside the price, when the page says it: "/ Prezzo per unità", or the price of a litre.
- `rating_max` (number, optional)
- `price_notes` (array, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `delivery_date` (string | null, optional)
- `pack_contents` (string | null, optional): How many pieces the price is for, when the page says it ("2 spazzole tergicristallo nella confezione").
- `article_number` (string | null, optional)
- `shipping_price` (number | null, optional): 0 when the page says delivery is free. Null otherwise: the price is without delivery costs, which the page does not give.
- `specifications` (array, optional)
- `list_price_text` (string | null, optional)
- `pack_price_text` (string | null, optional): The second price line of a part the shop proposes in sets ("237,96 € / Prezzo per 4 articoli").

## FAQ

### What does "Get AUTODOC Italy (auto-doc.it) product" do?

Read one car part of AUTODOC Italy (auto-doc.it) from its URL or its numeric id, as Search AUTODOC Italy car parts returns them: name and the line under it, brand, article number, EAN, price in euros with VAT and its unit, the recommended retail price (PVC) and discount when shown, the price of the pack for a part sold in twos, the deposit line, stock line, delivery date line, seller, condition, badges, pictures, rating on a 10-point scale and review count, category path, every specification, OE numbers and the customer reviews the page carries. The site gives the delivery line a moment after the page, and sometimes not in time: delivery is then null, though the part is in stock; the search gives it too. shipping_price is 0 when the page says delivery is free, as for some marketplace sellers; otherwise the price is without delivery costs, which the page does not give, and it is null. A part out of stock keeps its last price, and availability says so. An id the shop no longer has, or that leads to another part, fails with cause "not_found". The page does not confirm that a part fits a given car. The shop has no choice of delivery place.

### How do I automatically get AUTODOC Italy (auto-doc.it) product on auto-doc.it?

Ask an AI agent connected to Reduck to run reduck/auto-doc.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.it/get-product

### Is there a auto-doc.it API to get AUTODOC Italy (auto-doc.it) product?

You do not need one. "Get AUTODOC Italy (auto-doc.it) product" drives the real auto-doc.it pages in a browser, so it works whether or not auto-doc.it offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, ean, url, name, brand, price, sizes, badges, coupon, images, rating, deposit, reviews, sold_by, currency, delivery, discount, ships_to, subtitle, condition, breadcrumb, list_price, oe_numbers, price_text, price_unit, rating_max, price_notes, availability, review_count, delivery_date, pack_contents, article_number, shipping_price, specifications, list_price_text, pack_price_text.

### Do I need to be logged in to auto-doc.it?

No. It only uses pages of auto-doc.it that are reachable without signing in.

### Does it change anything on auto-doc.it, or only read data?

It only reads. It looks things up on auto-doc.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/auto-doc.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.it/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/auto-doc.it/get-product
