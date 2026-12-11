# Get Epson US product

Automatically get Epson US product on epson.com. Read one product of the Epson US store (epson.com) from its URL or its SKU (as search-products and list_deals return them). Returns the SKU, name, brand, description, price and price before a discount with their labels as the page writes them, the promotion and its dated details, stock, condition (new or refurbished), cart button label, rating, review count and the reviews the page carries, every picture, breadcrumb, product highlights, the product's listed attributes, the link to its specifications sheet, and the family picker (for example Max. Paper Size) with the SKU each value opens. An unknown SKU is refused.

- Site: epson.com
- Address: `reduck/epson.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/epson.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/epson.com/get-product
```

## Input

- `sku` (string, optional): The Epson product code, as sku in search-products or list_deals (for example C11CL73201). Used when url is not given.
- `url` (string, optional): The product page on epson.com, as url in search-products or list_deals.

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string | null, required): The full product name.
- `price` (number | null, required): The price to pay now, in currency.
- `images` (array, required)
- `options` (array, required): The family picker of the page: each dimension with its values; each value opens another product.
- `reviews` (array, required): The reviews the page carries (a few; get-product-reviews has them all).
- `currency` (string | null, required)
- `attributes` (object, required): The attributes the page lists for the product (for example Max. Paper Size).
- `breadcrumb` (array, required)
- `highlights` (array, required)
- `brand` (string | null, optional)
- `perks` (array, optional): The other labels next to the price (free shipping, return policy, warranty).
- `stock` (string | null, optional): The availability the page declares for the offer (InStock, OutOfStock, PreOrder...).
- `title` (string | null, optional): The heading of the page.
- `rating` (number | null, optional): Average stars out of 5; null when nobody rated it.
- `condition` (string | null, optional): The condition the page declares for the offer: NewCondition, RefurbishedCondition...
- `image_url` (string | null, optional)
- `requested` (string, optional): The url or sku passed in.
- `deal_label` (string | null, optional): The promotion the page names (for example Save $100 Today); null when none.
- `list_price` (number | null, optional): The struck-through price; null when the page shows none.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `price_label` (string | null, optional): The label of the price, as the page writes it (Our Price, After 30% savings, Certified ReNew Price).
- `availability` (string | null, optional): The label of the page's cart button (Add to Cart), or its out-of-stock text; null when it shows neither.
- `deal_details` (string | null, optional): The text of the promotion, with its dates.
- `review_count` (integer | null, optional)
- `spec_sheet_url` (string | null, optional): The PDF of the product's specifications, when the page links one.
- `list_price_label` (string | null, optional)

## FAQ

### What does "Get Epson US product" do?

Read one product of the Epson US store (epson.com) from its URL or its SKU (as search-products and list_deals return them). Returns the SKU, name, brand, description, price and price before a discount with their labels as the page writes them, the promotion and its dated details, stock, condition (new or refurbished), cart button label, rating, review count and the reviews the page carries, every picture, breadcrumb, product highlights, the product's listed attributes, the link to its specifications sheet, and the family picker (for example Max. Paper Size) with the SKU each value opens. An unknown SKU is refused.

### How do I automatically get Epson US product on epson.com?

Ask an AI agent connected to Reduck to run reduck/epson.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epson.com/get-product

### Is there a epson.com API to get Epson US product?

You do not need one. "Get Epson US product" drives the real epson.com pages in a browser, so it works whether or not epson.com offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, url, name, brand, perks, price, stock, title, images, rating, options, reviews, currency, condition, image_url, requested, attributes, breadcrumb, deal_label, highlights, list_price, price_text, description, price_label, availability, deal_details, review_count, spec_sheet_url, list_price_label.

### Do I need to be logged in to epson.com?

No. It only uses pages of epson.com that are reachable without signing in.

### Does it change anything on epson.com, or only read data?

It only reads. It looks things up on epson.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/epson.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epson.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/epson.com/get-product
