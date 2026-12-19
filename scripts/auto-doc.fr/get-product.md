# Get AUTODOC France (auto-doc.fr) product

Automatically get AUTODOC France (auto-doc.fr) product on auto-doc.fr. Read one car part of AUTODOC France (auto-doc.fr) from its URL or its numeric id (as Search AUTODOC France car parts returns them): name and the line under it, brand, article number, EAN, price in euros with VAT, the recommended retail price (PVC) and discount when shown, stock line, delivery date line, seller, condition, badges, pictures, rating on the site's 10-point scale and review count, breadcrumb, every specification, and the customer reviews the page carries. Prices are without delivery costs, which the page does not show, so shipping_price is null. An id the site does not know sends it back to its home page: the run then fails with cause "not_found". When the site refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: auto-doc.fr
- Address: `reduck/auto-doc.fr/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/auto-doc.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/auto-doc.fr/get-product
```

## Input

- `url` (string, required): The product's URL on auto-doc.fr (https://www.auto-doc.fr/ridex/7998995) or its numeric id (7998995).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `badges` (array, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `reviews` (array, optional)
- `sold_by` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `subtitle` (string | null, optional)
- `condition` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `rating_max` (number, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `delivery_date` (string | null, optional)
- `article_number` (string | null, optional)
- `shipping_price` (number | null, optional)
- `specifications` (array, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get AUTODOC France (auto-doc.fr) product" do?

Read one car part of AUTODOC France (auto-doc.fr) from its URL or its numeric id (as Search AUTODOC France car parts returns them): name and the line under it, brand, article number, EAN, price in euros with VAT, the recommended retail price (PVC) and discount when shown, stock line, delivery date line, seller, condition, badges, pictures, rating on the site's 10-point scale and review count, breadcrumb, every specification, and the customer reviews the page carries. Prices are without delivery costs, which the page does not show, so shipping_price is null. An id the site does not know sends it back to its home page: the run then fails with cause "not_found". When the site refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get AUTODOC France (auto-doc.fr) product on auto-doc.fr?

Ask an AI agent connected to Reduck to run reduck/auto-doc.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.fr/get-product

### Is there a auto-doc.fr API to get AUTODOC France (auto-doc.fr) product?

You do not need one. "Get AUTODOC France (auto-doc.fr) product" drives the real auto-doc.fr pages in a browser, so it works whether or not auto-doc.fr offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, ean, url, name, brand, price, badges, images, rating, reviews, sold_by, currency, delivery, discount, subtitle, condition, breadcrumb, list_price, price_text, rating_max, availability, review_count, delivery_date, article_number, shipping_price, specifications, list_price_text.

### Do I need to be logged in to auto-doc.fr?

No. It only uses pages of auto-doc.fr that are reachable without signing in.

### Does it change anything on auto-doc.fr, or only read data?

It only reads. It looks things up on auto-doc.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/auto-doc.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/auto-doc.fr/get-product
