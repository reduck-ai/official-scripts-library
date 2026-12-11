# Get a franprix product on promotion

Automatically get a franprix product on promotion on franprix.fr. Reads one product of franprix.fr from its promotion page, by the page URL or by EAN: price, price before discount, loyalty-card cashback, offers and dates, plus description, images, ingredients, allergens, nutrition facts, labels and origin. franprix shows only products on promotion and has no customer reviews.

- Site: franprix.fr
- Address: `reduck/franprix.fr/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/franprix.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/franprix.fr/get-product
```

## Input

- `url` (string, optional): A franprix promotion page, e.g. the url of an item of search-products or list_deals.
- `product_id` (string, optional): The EAN of the product. Give url or product_id.

## Output

- `id` (string, optional): The id of the promotion, at the start of its link.
- `sku` (string | null, optional)
- `url` (string, optional): The promotion page of the product.
- `brand` (string | null, optional)
- `price` (number | null, optional): The shelf price of one unit with the offer. For a loyalty-card cashback offer, the shelf price does not change.
- `title` (string, optional)
- `badges` (array, optional): The stickers on the card, e.g. "-15%" or "5% cagnottés".
- `images` (array, optional)
- `labels` (array, optional): The product labels, e.g. certifications.
- `offers` (array, optional)
- `origin` (string | null, optional)
- `contact` (string | null, optional)
- `capacity` (string | null, optional): e.g. "75cl".
- `currency` (string, optional): ISO 4217 code.
- `end_date` (string | null, optional)
- `validity` (string | null, optional): The validity text of the offer, with its store conditions.
- `warnings` (array, optional)
- `allergens` (string | null, optional)
- `image_url` (string | null, optional)
- `nutrition` (array, optional): As the site gives them.
- `breadcrumb` (array, optional): The department of the product.
- `department` (string | null, optional): The sub-department of the product.
- `legal_name` (string | null, optional)
- `list_price` (number | null, optional): The price before an immediate discount. Null when the offer does not cut the shelf price.
- `nutriscore` (string | null, optional)
- `product_id` (string | null, optional): The EAN of the product.
- `start_date` (string | null, optional)
- `unit_price` (string | null, optional): The price per measure unit as the site shows it, e.g. "16,6€ Le litre au lieu de 19,53€".
- `batch_price` (string | null, optional): The price of a batch as the site shows it, e.g. "4,79€ les 2 au lieu de 6,6€".
- `description` (string | null, optional)
- `ingredients` (string | null, optional)
- `cooking_advice` (string | null, optional): As the site's data holds it, e.g. "SERVIR_FRAIS".
- `origin_country` (string | null, optional)
- `storage_advice` (string | null, optional)
- `loyalty_cashback` (number | null, optional): The amount credited on the bibi loyalty card, when the offer has one.

## FAQ

### What does "Get a franprix product on promotion" do?

Reads one product of franprix.fr from its promotion page, by the page URL or by EAN: price, price before discount, loyalty-card cashback, offers and dates, plus description, images, ingredients, allergens, nutrition facts, labels and origin. franprix shows only products on promotion and has no customer reviews.

### How do I automatically get a franprix product on promotion on franprix.fr?

Ask an AI agent connected to Reduck to run reduck/franprix.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/franprix.fr/get-product

### Is there a franprix.fr API to get a franprix product on promotion?

You do not need one. "Get a franprix product on promotion" drives the real franprix.fr pages in a browser, so it works whether or not franprix.fr offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns id, sku, url, brand, price, title, badges, images, labels, offers, origin, contact, capacity, currency, end_date, validity, warnings, allergens, image_url, nutrition, breadcrumb, department, legal_name, list_price, nutriscore, product_id, start_date, unit_price, batch_price, description, ingredients, cooking_advice, origin_country, storage_advice, loyalty_cashback.

### Do I need to be logged in to franprix.fr?

No. It only uses pages of franprix.fr that are reachable without signing in.

### Does it change anything on franprix.fr, or only read data?

It only reads. It looks things up on franprix.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/franprix.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/franprix.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/franprix.fr/get-product
