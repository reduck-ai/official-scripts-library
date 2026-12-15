# Get Nordstrom product

Automatically get Nordstrom product on nordstrom.com. Read one Nordstrom.com (US store) product from its URL or id: brand and title, price (the low end of a range across colours and sizes) and its high end, the struck-through previous price, the largest percent off, the colour the page selects and its pictures, every colour and size with whether it is sold, sale status and final sale, description, features and fit notes, breadcrumb, rating, review count, the count per star and the reviews the page shows first. Prices are in US dollars. The page shows no stock or delivery line until a size is chosen, so those fields are null. A URL that is not a product page is refused.

- Site: nordstrom.com
- Address: `reduck/nordstrom.com/get-product`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/nordstrom.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/nordstrom.com/get-product
```

## Input

- `id` (string, optional): Nordstrom's product id, the number at the end of its URL. Give url or id.
- `url` (string, optional): The product's page, as search-products gives it (https://www.nordstrom.com/s/<name>/<id>).

## Output

- `id` (string, required)
- `url` (string, required): The page read; its id can differ from the one asked when Nordstrom redirects.
- `name` (string, required): Brand and title, for example "New Balance 327 Sneaker".
- `price` (number | null, required): The current price, the low end when the page shows a range across colours and sizes.
- `images` (array, required): The pictures of the selected colour, main one first.
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (null, required): Null: the page shows no delivery line before a size is chosen.
- `condition` (null, required): Null: Nordstrom sells new items and states no condition.
- `availability` (string | null, required): Null: until a size is chosen the page shows no stock or delivery line. sellable gives Nordstrom's sale status.
- `review_count` (integer | null, required)
- `shipping_price` (null, required): Null: the page shows no delivery price before a size is chosen.
- `fit` (array, optional)
- `brand` (string | null, optional)
- `sizes` (array, optional)
- `title` (string, optional)
- `colors` (array, optional)
- `reviews` (array, optional): The reviews the page shows first.
- `audience` (string | null, optional): The line under the brand, for example "Women".
- `features` (array, optional)
- `sellable` (string | null, optional): Nordstrom's sale status, for example SELLABLE or SOLD_OUT.
- `price_max` (number | null, optional)
- `breadcrumb` (array, optional)
- `final_sale` (boolean, optional)
- `list_price` (number | null, optional): The struck-through price, when the page shows one.
- `description` (string | null, optional)
- `enticements` (array, optional): Nordstrom's codes for the badges, for example NEW_MARKDOWN.
- `selected_color` (string | null, optional)
- `percent_off_max` (number | null, optional)
- `rating_breakdown` (object, optional): Review count per star, for example {"5": 5988}.

## FAQ

### What does "Get Nordstrom product" do?

Read one Nordstrom.com (US store) product from its URL or id: brand and title, price (the low end of a range across colours and sizes) and its high end, the struck-through previous price, the largest percent off, the colour the page selects and its pictures, every colour and size with whether it is sold, sale status and final sale, description, features and fit notes, breadcrumb, rating, review count, the count per star and the reviews the page shows first. Prices are in US dollars. The page shows no stock or delivery line until a size is chosen, so those fields are null. A URL that is not a product page is refused.

### How do I automatically get Nordstrom product on nordstrom.com?

Ask an AI agent connected to Reduck to run reduck/nordstrom.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nordstrom.com/get-product

### Is there a nordstrom.com API to get Nordstrom product?

You do not need one. "Get Nordstrom product" drives the real nordstrom.com pages in a browser, so it works whether or not nordstrom.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, fit, url, name, brand, price, sizes, title, colors, images, rating, reviews, audience, currency, delivery, features, sellable, condition, price_max, breadcrumb, final_sale, list_price, description, enticements, availability, review_count, selected_color, shipping_price, percent_off_max, rating_breakdown.

### Do I need to be logged in to nordstrom.com?

No. It only uses pages of nordstrom.com that are reachable without signing in.

### Does it change anything on nordstrom.com, or only read data?

It only reads. It looks things up on nordstrom.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/nordstrom.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nordstrom.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/nordstrom.com/get-product
