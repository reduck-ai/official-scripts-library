# Get Adlibris product

Automatically get Adlibris product on adlibris.com. Get one product of Adlibris Sweden from its page URL (as Search Adlibris products returns it): name, authors or brand, format, price in SEK and the price before a discount when shown, stock and dispatch line, pictures, description, ISBN or EAN, publisher, publication date, language, number of pages, rating, rating count and review count, and the reviews the page shows. A product that is gone fails with a clear error.

- Site: adlibris.com
- Address: `reduck/adlibris.com/get-product`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adlibris.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adlibris.com/get-product
```

## Input

- `url` (string, required): The product's page on adlibris.com/sv, as Search Adlibris products returns it.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `currency` (string | null, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `pages` (integer | null, optional)
- `format` (string | null, optional)
- `rating` (number | null, optional)
- `authors` (array, optional)
- `reviews` (array, optional)
- `delivery` (string | null, optional)
- `language` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `published` (string | null, optional)
- `publisher` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `written_review_count` (integer | null, optional)

## FAQ

### What does "Get Adlibris product" do?

Get one product of Adlibris Sweden from its page URL (as Search Adlibris products returns it): name, authors or brand, format, price in SEK and the price before a discount when shown, stock and dispatch line, pictures, description, ISBN or EAN, publisher, publication date, language, number of pages, rating, rating count and review count, and the reviews the page shows. A product that is gone fails with a clear error.

### How do I automatically get Adlibris product on adlibris.com?

Ask an AI agent connected to Reduck to run reduck/adlibris.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adlibris.com/get-product

### Is there a adlibris.com API to get Adlibris product?

You do not need one. "Get Adlibris product" drives the real adlibris.com pages in a browser, so it works whether or not adlibris.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns ean, url, name, brand, pages, price, format, images, rating, authors, reviews, currency, delivery, language, ships_to, condition, published, publisher, list_price, price_text, description, availability, review_count, shipping_price, written_review_count.

### Do I need to be logged in to adlibris.com?

No. It only uses pages of adlibris.com that are reachable without signing in.

### Does it change anything on adlibris.com, or only read data?

It only reads. It looks things up on adlibris.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adlibris.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adlibris.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adlibris.com/get-product
