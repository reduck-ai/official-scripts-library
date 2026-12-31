# Get AUTODOC Portugal (auto-doc.pt) product

Automatically get AUTODOC Portugal (auto-doc.pt) product on auto-doc.pt. Read one car part or tyre of AUTODOC Portugal (auto-doc.pt) from its URL or its numeric id, as Search AUTODOC Portugal car parts returns them: name and the line under it, brand, article number, EAN, price in euros with VAT and its unit, the price of a set (tyres), the pack contents (wiper blades), the recommended retail price (PVPR) and discount when shown, the deposit line, the other volumes of an oil with their prices, stock line, seller, condition, badges, pictures, rating on a 10-point scale and review count, category path, every specification, OE numbers and the customer reviews the page carries. shipping_price is 0 when the page says delivery is free; otherwise the price is without delivery costs, which the page does not give, and it is null. The shop gives no delivery date for Portugal: delivery is null. A part out of stock keeps its last price, and availability says so. An id the shop no longer has, or that leads to another part, fails with cause "not_found". The page does not confirm that a part fits a given car. The shop has no choice of delivery place, and shows no coupon on a product.

- Site: auto-doc.pt
- Address: `reduck/auto-doc.pt/get-product`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/auto-doc.pt/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/auto-doc.pt/get-product
```

## Input

- `url` (string, required): The product's URL on auto-doc.pt (https://www.auto-doc.pt/ridex/8149125, or https://www.auto-doc.pt/pneus/bridgestone-3286342228310-22283 for a tyre) or its numeric id (8149125).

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
- `delivery` (string | null, optional): Null while the shop gives no delivery line for Portugal.
- `discount` (string | null, optional)
- `ships_to` (string | null, optional): Null: the page names no place.
- `subtitle` (string | null, optional)
- `condition` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `oe_numbers` (array, optional)
- `price_text` (string | null, optional)
- `price_unit` (string | null, optional): What is written beside the price, when the page says it: "/ Preço por unidade", or the price of a litre.
- `rating_max` (number, optional)
- `price_notes` (array, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `delivery_date` (string | null, optional)
- `pack_contents` (string | null, optional): How many pieces the price is for, when the page says it ("1 limpa para-brisas na embalagem").
- `article_number` (string | null, optional)
- `shipping_price` (number | null, optional): 0 when the page says delivery is free. Null otherwise: the price is without delivery costs, which the page does not give.
- `specifications` (array, optional)
- `list_price_text` (string | null, optional)
- `pack_price_text` (string | null, optional): The second price line of a part the shop proposes in sets ("321,96 € / Preço por 4 artigos").

## FAQ

### What does "Get AUTODOC Portugal (auto-doc.pt) product" do?

Read one car part or tyre of AUTODOC Portugal (auto-doc.pt) from its URL or its numeric id, as Search AUTODOC Portugal car parts returns them: name and the line under it, brand, article number, EAN, price in euros with VAT and its unit, the price of a set (tyres), the pack contents (wiper blades), the recommended retail price (PVPR) and discount when shown, the deposit line, the other volumes of an oil with their prices, stock line, seller, condition, badges, pictures, rating on a 10-point scale and review count, category path, every specification, OE numbers and the customer reviews the page carries. shipping_price is 0 when the page says delivery is free; otherwise the price is without delivery costs, which the page does not give, and it is null. The shop gives no delivery date for Portugal: delivery is null. A part out of stock keeps its last price, and availability says so. An id the shop no longer has, or that leads to another part, fails with cause "not_found". The page does not confirm that a part fits a given car. The shop has no choice of delivery place, and shows no coupon on a product.

### How do I automatically get AUTODOC Portugal (auto-doc.pt) product on auto-doc.pt?

Ask an AI agent connected to Reduck to run reduck/auto-doc.pt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.pt/get-product

### Is there a auto-doc.pt API to get AUTODOC Portugal (auto-doc.pt) product?

You do not need one. "Get AUTODOC Portugal (auto-doc.pt) product" drives the real auto-doc.pt pages in a browser, so it works whether or not auto-doc.pt offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, ean, url, name, brand, price, sizes, badges, coupon, images, rating, deposit, reviews, sold_by, currency, delivery, discount, ships_to, subtitle, condition, breadcrumb, list_price, oe_numbers, price_text, price_unit, rating_max, price_notes, availability, review_count, delivery_date, pack_contents, article_number, shipping_price, specifications, list_price_text, pack_price_text.

### Do I need to be logged in to auto-doc.pt?

No. It only uses pages of auto-doc.pt that are reachable without signing in.

### Does it change anything on auto-doc.pt, or only read data?

It only reads. It looks things up on auto-doc.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/auto-doc.pt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.pt/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/auto-doc.pt/get-product
