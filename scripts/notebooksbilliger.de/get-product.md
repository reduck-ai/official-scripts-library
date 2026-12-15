# Get notebooksbilliger.de product

Automatically get notebooksbilliger.de product on notebooksbilliger.de. Get a notebooksbilliger.de product's price, availability, rating and part numbers from its link.

- Site: notebooksbilliger.de
- Address: `reduck/notebooksbilliger.de/get-product`
- Updated: 2026-12-14 (v10)
- Author: Reduck AI (reduck)

## About

Use it to check a price or compare products. You get the name, brand, article number, barcode, manufacturer part number, price and list price in euros, availability, rating, review count, description and image. It takes the link that the Search notebooksbilliger.de products script returns. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/notebooksbilliger.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/notebooksbilliger.de/get-product
```

## Input

- `url` (string, required): The product's link as Search notebooksbilliger.de products returns it, ending in +<id>.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `mpn` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): Price in euros.
- `images` (array, optional)
- `rating` (number | null, optional): Average rating, out of 5. Null when nobody rated the product.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The delivery line of the page, in German: Kostenloser Versand (free delivery), or zzgl. Versand (delivery costs extra). Null when it shows none.
- `condition` (string | null, optional): The state of the item the page shows, in German, for example Neu (new), or Wie neu and Sehr gut on a B-Ware product. Null when it shows none.
- `list_price` (number | null, optional): List price the page states in euros, when higher than the price.
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the page, for example Sofort ab Lager / Express. Null when it shows none.
- `review_count` (integer | null, optional): Null when nobody rated the product.
- `article_number` (string | null, optional)
- `shipping_price` (number | null, optional): Delivery cost in euros: 0 when delivery is free. Null when it costs extra, as the page does not show the amount.
- `offer_availability` (string | null, optional): The schema.org availability of the page's product data, for example InStock.

## FAQ

### What does "Get notebooksbilliger.de product" do?

Read one notebooksbilliger.de product by its link: name, brand, article number, barcode (gtin), manufacturer part number, price and list price in euros, availability, rating, review count, description and image. Takes the link Search notebooksbilliger.de products returns.

### How do I automatically get notebooksbilliger.de product on notebooksbilliger.de?

Ask an AI agent connected to Reduck to run reduck/notebooksbilliger.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/notebooksbilliger.de/get-product

### Is there a notebooksbilliger.de API to get notebooksbilliger.de product?

You do not need one. "Get notebooksbilliger.de product" drives the real notebooksbilliger.de pages in a browser, so it works whether or not notebooksbilliger.de offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, mpn, url, gtin, name, brand, price, images, rating, currency, delivery, condition, list_price, description, availability, review_count, article_number, shipping_price, offer_availability.

### Do I need to be logged in to notebooksbilliger.de?

No. It only uses pages of notebooksbilliger.de that are reachable without signing in.

### Does it change anything on notebooksbilliger.de, or only read data?

It only reads. It looks things up on notebooksbilliger.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/notebooksbilliger.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/notebooksbilliger.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/notebooksbilliger.de/get-product
