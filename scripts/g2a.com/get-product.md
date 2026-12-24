# Get G2A product

Automatically get G2A product on g2a.com. Read one product of the G2A.COM marketplace (a game key, an account, a gift card, software) from its URL, in G2A's Polish store, in PLN. Returns its id, name, the price of the featured offer and its price with Plus Premium, the featured seller with its positive-feedback share and order count, the other offers of the page (seller and prices), the platform, region, type and edition lines, the pictures of its gallery, the availability line, the rating and review count with the reviews the page carries, the offer count and lowest and highest offer prices, the breadcrumb and the description. price is null when no seller offers it. A digital product has no delivery price: shipping_price and delivery are null.

- Site: g2a.com
- Address: `reduck/g2a.com/get-product`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/g2a.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/g2a.com/get-product
```

## Input

- `url` (string, required): The product's g2a.com URL, as search-products returns it, e.g. https://www.g2a.com/pl/minecraft-java-bedrock-edition-pc-microsoft-store-account-global-i10000326476008.

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `offers` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `details` (array, optional)
- `reviews` (array, optional)
- `currency` (string | null, optional)
- `delivery` (null, optional)
- `ships_to` (string | null, optional)
- `condition` (null, optional)
- `low_price` (number | null, optional)
- `recommend` (string | null, optional)
- `breadcrumb` (array, optional)
- `high_price` (number | null, optional)
- `plus_label` (string | null, optional)
- `plus_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `offer_count` (integer | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `seller_orders` (integer | null, optional)
- `shipping_price` (null, optional)
- `seller_positive_feedback` (string | null, optional)

## FAQ

### What does "Get G2A product" do?

Read one product of the G2A.COM marketplace (a game key, an account, a gift card, software) from its URL, in G2A's Polish store, in PLN. Returns its id, name, the price of the featured offer and its price with Plus Premium, the featured seller with its positive-feedback share and order count, the other offers of the page (seller and prices), the platform, region, type and edition lines, the pictures of its gallery, the availability line, the rating and review count with the reviews the page carries, the offer count and lowest and highest offer prices, the breadcrumb and the description. price is null when no seller offers it. A digital product has no delivery price: shipping_price and delivery are null.

### How do I automatically get G2A product on g2a.com?

Ask an AI agent connected to Reduck to run reduck/g2a.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/g2a.com/get-product

### Is there a g2a.com API to get G2A product?

You do not need one. "Get G2A product" drives the real g2a.com pages in a browser, so it works whether or not g2a.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, price, images, offers, rating, seller, details, reviews, currency, delivery, ships_to, condition, low_price, recommend, breadcrumb, high_price, plus_label, plus_price, price_text, description, offer_count, availability, review_count, seller_orders, shipping_price, seller_positive_feedback.

### Do I need to be logged in to g2a.com?

No. It only uses pages of g2a.com that are reachable without signing in.

### Does it change anything on g2a.com, or only read data?

It only reads. It looks things up on g2a.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/g2a.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/g2a.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/g2a.com/get-product
