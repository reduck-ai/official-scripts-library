# Get Element Electronics product

Automatically get Element Electronics product on elementelectronics.com. Read one product of the Element Electronics US catalogue (a TV, projector, monitor, sound bar or appliance) from its page URL or its product id (as search-products returns it). Returns its id, name, model number, URL, gallery pictures, color or size variants with their pages, every spec grouped as the Specifications tab shows it, the downloads (spec sheet, manual, energy guide), the average rating and review count, and the reviews the page carries (title, text, stars, reviewer, date, photos). Element sells through retailers and shows no price, so price is always null; where_to_buy_url is the page that lists the retailers. An unknown product is refused.

- Site: elementelectronics.com
- Address: `reduck/elementelectronics.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elementelectronics.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elementelectronics.com/get-product
```

## Input

- `product` (string, required): The product page URL on elementelectronics.com (/product/...), or the product id that search-products returns.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Always null: Element shows no price.
- `specs` (array, required)
- `images` (array, required)
- `reviews` (array, required): The reviews the page carries.
- `model` (string | null, optional)
- `rating` (number | null, optional): Average stars out of 5. Null when the product has no review.
- `currency` (string | null, optional): Always null.
- `variants` (array, optional): The color or size choices the page links, each with its own page.
- `downloads` (array, optional)
- `image_url` (string | null, optional)
- `review_count` (integer | null, optional)
- `where_to_buy_url` (string | null, optional): The page listing the retailers that sell Element products.

## FAQ

### What does "Get Element Electronics product" do?

Read one product of the Element Electronics US catalogue (a TV, projector, monitor, sound bar or appliance) from its page URL or its product id (as search-products returns it). Returns its id, name, model number, URL, gallery pictures, color or size variants with their pages, every spec grouped as the Specifications tab shows it, the downloads (spec sheet, manual, energy guide), the average rating and review count, and the reviews the page carries (title, text, stars, reviewer, date, photos). Element sells through retailers and shows no price, so price is always null; where_to_buy_url is the page that lists the retailers. An unknown product is refused.

### How do I automatically get Element Electronics product on elementelectronics.com?

Ask an AI agent connected to Reduck to run reduck/elementelectronics.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elementelectronics.com/get-product

### Is there a elementelectronics.com API to get Element Electronics product?

You do not need one. "Get Element Electronics product" drives the real elementelectronics.com pages in a browser, so it works whether or not elementelectronics.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, model, price, specs, images, rating, reviews, currency, variants, downloads, image_url, review_count, where_to_buy_url.

### Do I need to be logged in to elementelectronics.com?

No. It only uses pages of elementelectronics.com that are reachable without signing in.

### Does it change anything on elementelectronics.com, or only read data?

It only reads. It looks things up on elementelectronics.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elementelectronics.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elementelectronics.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elementelectronics.com/get-product
