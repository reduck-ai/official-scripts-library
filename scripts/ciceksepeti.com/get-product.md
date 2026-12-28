# Get a Çiçeksepeti product

Automatically get a Çiçeksepeti product on ciceksepeti.com. Read one Çiçeksepeti (ciceksepeti.com, Türkiye) product from its page URL, as search-products returns it: name, product code, price in Turkish lira, price before a discount and the discount label, gallery pictures, rating and review count, the reviews the page shows, the delivery line, the seller, and breadcrumb. A link that leads to no product page fails with an error that names the page.

- Site: ciceksepeti.com
- Address: `reduck/ciceksepeti.com/get-product`
- Updated: 2026-12-27 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ciceksepeti.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ciceksepeti.com/get-product
```

## Input

- `url` (string, required): The product page, e.g. https://www.ciceksepeti.com/prd-yesil-cizgili-polimer-vazoda-kokina-ve-beyaz-gul-at6754, or its path.
- `zipCode` (string, optional): A postcode of Türkiye to deliver to, e.g. "34710": the site picks the first neighbourhood of it. Omit for the site's default, which names no place.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, optional)
- `coupon` (string | null, optional): What the shopper must do to pay less than the price, in the page's words: its campaigns with a condition ("2 Adet ve Üzeri %50 İndirim") and its vouchers with their dates and minimum basket. Several are separated by " | ". Null when the page shows none.
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `reviews` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `ships_to` (string | null, optional): The delivery place the page names, e.g. "Caferağa, 34710 Kadıköy/İstanbul, Türkiye". Null when no place is chosen.
- `variants` (array, optional): The options the page lists for this product, each its own product code and price; selected is the one the page shows.
- `condition` (string | null, optional)
- `breadcrumb` (array, optional)
- `deal_label` (string | null, optional): The deal text beside the price, e.g. "Sepette %38 İndirim". The price already holds this discount.
- `list_price` (number | null, optional)
- `availability` (string | null, optional)
- `product_code` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): 0 when the delivery line says delivery is free. Null otherwise: the page gives no other delivery price.

## FAQ

### What does "Get a Çiçeksepeti product" do?

Read one Çiçeksepeti (ciceksepeti.com, Türkiye) product from its page URL, as search-products returns it: name, product code, price in Turkish lira, price before a discount and the discount label, gallery pictures, rating and review count, the reviews the page shows, the delivery line, the seller, and breadcrumb. A link that leads to no product page fails with an error that names the page.

### How do I automatically get a Çiçeksepeti product on ciceksepeti.com?

Ask an AI agent connected to Reduck to run reduck/ciceksepeti.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ciceksepeti.com/get-product

### Is there a ciceksepeti.com API to get a Çiçeksepeti product?

You do not need one. "Get a Çiçeksepeti product" drives the real ciceksepeti.com pages in a browser, so it works whether or not ciceksepeti.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, name, price, coupon, images, rating, seller, reviews, currency, delivery, discount, ships_to, variants, condition, breadcrumb, deal_label, list_price, availability, product_code, review_count, shipping_price.

### Do I need to be logged in to ciceksepeti.com?

No. It only uses pages of ciceksepeti.com that are reachable without signing in.

### Does it change anything on ciceksepeti.com, or only read data?

It only reads. It looks things up on ciceksepeti.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ciceksepeti.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ciceksepeti.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ciceksepeti.com/get-product
