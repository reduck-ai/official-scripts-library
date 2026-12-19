# Get DSW product

Automatically get DSW product on dsw.com. Read one DSW (dsw.com, US) product page from its URL or its product id (from Search DSW products): name, brand, price as shown, regular price and saving badge, promotion line, average rating and review count, the shipping line and the store pickup line, the pictures of the selected color, every color with its link, every size and width with whether it can be shipped or picked up, description and details. Prices are in US dollars. An unknown product fails with cause "not_found". When DSW refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: dsw.com
- Address: `reduck/dsw.com/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dsw.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dsw.com/get-product
```

## Input

- `id` (string, optional): A DSW product id, e.g. 582008. Used when url is not given.
- `url` (string, optional): A DSW product URL, e.g. https://www.dsw.com/product/nike-court-vision-low-sneaker---mens/582008?activeColor=097
- `color` (string, optional): Color code to select, e.g. 097 (from colors). Default: the color of the URL, else the page's default.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `condition` (string | null, required): Null: DSW states no condition.
- `availability` (string | null, required): The page's first delivery line, e.g. "Standard Shipping Arrives in 4 to 7 Business Days".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the shipping line of a DSW product page shows no price.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `pickup` (string | null, optional)
- `saving` (string | null, optional): The saving badge, e.g. "Save 11%".
- `details` (array, optional)
- `promotion` (string | null, optional)
- `color_code` (string | null, optional)
- `list_price` (number | null, optional): The struck regular price, null when none is shown.
- `price_text` (string | null, optional): The price as written, e.g. "Now $74.96".
- `description` (string | null, optional)

## FAQ

### What does "Get DSW product" do?

Read one DSW (dsw.com, US) product page from its URL or its product id (from Search DSW products): name, brand, price as shown, regular price and saving badge, promotion line, average rating and review count, the shipping line and the store pickup line, the pictures of the selected color, every color with its link, every size and width with whether it can be shipped or picked up, description and details. Prices are in US dollars. An unknown product fails with cause "not_found". When DSW refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get DSW product on dsw.com?

Ask an AI agent connected to Reduck to run reduck/dsw.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dsw.com/get-product

### Is there a dsw.com API to get DSW product?

You do not need one. "Get DSW product" drives the real dsw.com pages in a browser, so it works whether or not dsw.com offers an API for this.

### What information do I need to provide?

Optional: id, url, color.

### What does it return?

It returns id, url, name, brand, color, price, sizes, badges, colors, images, pickup, rating, saving, details, currency, delivery, condition, promotion, color_code, list_price, price_text, description, availability, review_count, shipping_price.

### Do I need to be logged in to dsw.com?

No. It only uses pages of dsw.com that are reachable without signing in.

### Does it change anything on dsw.com, or only read data?

It only reads. It looks things up on dsw.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dsw.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dsw.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dsw.com/get-product
