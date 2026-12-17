# Get Sweetwater product

Automatically get Sweetwater product on sweetwater.com. Read one product of Sweetwater (sweetwater.com, US) from its link or its item id (as search-products gives it): name, brand, price in US dollars, price before a discount, deal, stock line, pictures, rating, review count, the reviews the page shows, shipping price, condition and category. When Sweetwater's link leads to another product, the run fails and names it.

- Site: sweetwater.com
- Address: `reduck/sweetwater.com/get-product`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sweetwater.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sweetwater.com/get-product
```

## Input

- `url` (string, optional): The product's link, https://www.sweetwater.com/store/detail/<item id>--<slug>.
- `item_id` (string, optional): Sweetwater's item id, e.g. EWD835-Q16 (search-products gives it). Give url or item_id.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `item_id` (string, required)
- `mpn` (string | null, optional)
- `deal` (string | null, optional)
- `brand` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `reviews` (array, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `subtitle` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)

## FAQ

### What does "Get Sweetwater product" do?

Read one product of Sweetwater (sweetwater.com, US) from its link or its item id (as search-products gives it): name, brand, price in US dollars, price before a discount, deal, stock line, pictures, rating, review count, the reviews the page shows, shipping price, condition and category. When Sweetwater's link leads to another product, the run fails and names it.

### How do I automatically get Sweetwater product on sweetwater.com?

Ask an AI agent connected to Reduck to run reduck/sweetwater.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sweetwater.com/get-product

### Is there a sweetwater.com API to get Sweetwater product?

You do not need one. "Get Sweetwater product" drives the real sweetwater.com pages in a browser, so it works whether or not sweetwater.com offers an API for this.

### What information do I need to provide?

Optional: url, item_id.

### What does it return?

It returns mpn, url, deal, name, brand, price, images, rating, item_id, reviews, category, currency, delivery, subtitle, condition, list_price, availability, review_count, shipping_price.

### Do I need to be logged in to sweetwater.com?

No. It only uses pages of sweetwater.com that are reachable without signing in.

### Does it change anything on sweetwater.com, or only read data?

It only reads. It looks things up on sweetwater.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sweetwater.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sweetwater.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sweetwater.com/get-product
