# Get a Typology product

Automatically get a Typology product on typology.com. Read one product of Typology's French store (www.typology.com, EUR) from its URL or its id (from typology.com/search-products): name, reference, subtitle, category, description, labels and claims, price now and before a reduction (of the selected variant, or of the bundle), stock, every variant (size or shade, with its price, stock and picture), the products of a bundle, pictures, rating with its count and distribution, the first reviews the page shows (6) with the number of review pages, and the questions and answers of the page. A ?variant=GTIN in the URL selects that variant. A URL or an id that is not a Typology product is refused with a message.

- Site: typology.com
- Address: `reduck/typology.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/typology.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/typology.com/get-product
```

## Input

- `url` (string, optional): Page of a product of www.typology.com, for example https://www.typology.com/products/serum-teinte. A ?variant=<GTIN> in it selects that variant. Give url or product_id.
- `product_id` (string, optional): Typology's id of the product, as typology.com/search-products returns it. Give url or product_id.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number, required): Price now, in EUR: of the selected variant for a product, of the bundle for a bundle.
- `currency` (string, required): EUR.
- `product_id` (string, required)
- `sku` (string | null, optional): Of the selected variant, or of the bundle.
- `code` (string | null, optional): The product's reference, for example L62.
- `gtin` (string | null, optional): Of the selected variant, or of the bundle.
- `kind` (string, optional): product, or bundle for a set of products sold as one item.
- `type` (string, optional): The site's category of the product, or bundle.
- `claims` (array, optional): What the page says the product is (for example Fabriqué en France, Végan).
- `images` (array, optional): The pictures of the page.
- `is_new` (boolean, optional)
- `labels` (array, optional): The stickers of the page, in the site's words (for example Best-seller, 2 produits).
- `rating` (number | null, optional): Average rating out of 5, or null when nobody rated it.
- `reviews` (array, optional): The reviews the page shows first (6 at most). typology.com/get-product-reviews reads the others.
- `savings` (number | null, optional): What the buyer saves, in EUR, or null.
- `category` (string | null, optional): The collection of the product in the breadcrumb of the page.
- `for_sale` (boolean, optional)
- `in_stock` (boolean, optional)
- `subtitle` (string | null, optional): What the product is, often its active ingredients.
- `variants` (array, optional): The sizes and shades of a product. Empty for a bundle.
- `image_url` (string | null, optional): Main picture.
- `pre_order` (boolean, optional)
- `questions` (array, optional): The questions and answers of the page.
- `list_price` (number | null, optional): For a product, the selected variant's price before its reduction; for a bundle, the price of its items bought one by one. Null when there is no reduction.
- `description` (string | null, optional): The text of the page under the name.
- `bundle_items` (array, optional): The products a bundle holds, each with the variants the buyer can choose. Empty for a product.
- `discontinued` (boolean, optional): True when the product leaves the range.
- `low_quantity` (boolean, optional): True when the page says only a few are left.
- `price_varies` (boolean, optional): True when the variants have different prices.
- `review_count` (integer | null, optional)
- `review_pages` (integer, optional): Number of pages of reviews on the site, 6 a page.
- `rating_distribution` (array, optional): Number of reviews for each number of stars, from 5 down to 1. Empty when the page gives none.
- `selected_variant_gtin` (string | null, optional): GTIN of the variant the page selects (the one of the URL, else the first). Null for a bundle.

## FAQ

### What does "Get a Typology product" do?

Read one product of Typology's French store (www.typology.com, EUR) from its URL or its id (from typology.com/search-products): name, reference, subtitle, category, description, labels and claims, price now and before a reduction (of the selected variant, or of the bundle), stock, every variant (size or shade, with its price, stock and picture), the products of a bundle, pictures, rating with its count and distribution, the first reviews the page shows (6) with the number of review pages, and the questions and answers of the page. A ?variant=GTIN in the URL selects that variant. A URL or an id that is not a Typology product is refused with a message.

### How do I automatically get a Typology product on typology.com?

Ask an AI agent connected to Reduck to run reduck/typology.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/typology.com/get-product

### Is there a typology.com API to get a Typology product?

You do not need one. "Get a Typology product" drives the real typology.com pages in a browser, so it works whether or not typology.com offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns sku, url, code, gtin, kind, name, type, price, claims, images, is_new, labels, rating, reviews, savings, category, currency, for_sale, in_stock, subtitle, variants, image_url, pre_order, questions, list_price, product_id, description, bundle_items, discontinued, low_quantity, price_varies, review_count, review_pages, rating_distribution, selected_variant_gtin.

### Do I need to be logged in to typology.com?

No. It only uses pages of typology.com that are reachable without signing in.

### Does it change anything on typology.com, or only read data?

It only reads. It looks things up on typology.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/typology.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/typology.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/typology.com/get-product
