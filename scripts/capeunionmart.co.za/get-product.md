# Get a Cape Union Mart product

Automatically get a Cape Union Mart product on capeunionmart.co.za. Read one capeunionmart.co.za (South Africa) product page from its URL or its id (the number in the URL, which search-products returns). Returns id, style_id, url, name, brand, color, colors, price, list_price (the struck-through price when reduced), coupon (what the shopper must do to pay less than price, with its condition, e.g. buy two and save R200 at checkout; null when the page shows none), currency (ZAR), badges, images, description, sizes (each with its own id, price and whether it is in stock), attributes, category, availability (the stock line of the selected size when the page shows one, such as Only 2 Left or Sold Out Online, else the delivery line), delivery (the page's delivery line, with its condition), rating and review_count (null when no one reviewed it), the reviews the page shows, and condition, shipping_price and ships_to. shipping_price is null because the page gives delivery free only above a basket amount; ships_to is null because the site delivers in South Africa only and has no place picker, so the script takes no zipCode or country.

- Site: capeunionmart.co.za
- Address: `reduck/capeunionmart.co.za/get-product`
- Updated: 2026-12-27 (v7)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/capeunionmart.co.za/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/capeunionmart.co.za/get-product
```

## Input

- `id` (string, optional): The product id, the number at the end of its URL (id of search-products). Used when url is not given.
- `url` (string, optional): The product's page, e.g. https://www.capeunionmart.co.za/products/kway-camper-4-person-tent/109099514.html

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows for the selected size, in rand, without the coupon.
- `coupon` (string | null, required): What the shopper must do to pay less than price and what it saves, in the page's words, with its condition, e.g. "Buy 2 selected Old Khaki men's work shirts and save R200. Discount applies at checkout." Several are separated by "; ". Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required): The stock line of the selected size when the page shows one ("Only 2 Left", "Sold Out Online"), else the delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `reviews` (array, optional)
- `category` (string | null, optional)
- `style_id` (string, optional)
- `attributes` (array, optional)
- `list_price` (number | null, optional): The struck-through price before the discount, null when not reduced.
- `description` (string | null, optional)

## FAQ

### What does "Get a Cape Union Mart product" do?

Read one capeunionmart.co.za (South Africa) product page from its URL or its id (the number in the URL, which search-products returns). Returns id, style_id, url, name, brand, color, colors, price, list_price (the struck-through price when reduced), coupon (what the shopper must do to pay less than price, with its condition, e.g. buy two and save R200 at checkout; null when the page shows none), currency (ZAR), badges, images, description, sizes (each with its own id, price and whether it is in stock), attributes, category, availability (the stock line of the selected size when the page shows one, such as Only 2 Left or Sold Out Online, else the delivery line), delivery (the page's delivery line, with its condition), rating and review_count (null when no one reviewed it), the reviews the page shows, and condition, shipping_price and ships_to. shipping_price is null because the page gives delivery free only above a basket amount; ships_to is null because the site delivers in South Africa only and has no place picker, so the script takes no zipCode or country.

### How do I automatically get a Cape Union Mart product on capeunionmart.co.za?

Ask an AI agent connected to Reduck to run reduck/capeunionmart.co.za/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/capeunionmart.co.za/get-product

### Is there a capeunionmart.co.za API to get a Cape Union Mart product?

You do not need one. "Get a Cape Union Mart product" drives the real capeunionmart.co.za pages in a browser, so it works whether or not capeunionmart.co.za offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, color, price, sizes, badges, coupon, images, rating, reviews, category, currency, delivery, ships_to, style_id, condition, attributes, list_price, description, availability, review_count, shipping_price.

### Do I need to be logged in to capeunionmart.co.za?

No. It only uses pages of capeunionmart.co.za that are reachable without signing in.

### Does it change anything on capeunionmart.co.za, or only read data?

It only reads. It looks things up on capeunionmart.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/capeunionmart.co.za/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/capeunionmart.co.za/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/capeunionmart.co.za/get-product
