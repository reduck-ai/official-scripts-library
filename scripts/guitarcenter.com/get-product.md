# Get Guitar Center product

Automatically get Guitar Center product on guitarcenter.com. Read one guitarcenter.com product page from its URL: item number, POS number, name, brand, price, list price and the savings line, currency, pictures, badges (On Sale, Guitar Center Exclusive), the shipping stock line ("In Stock") and delivery line ("Free Delivery") with the shipping price, rating and review count, condition for used gear, category path, description, features, the rating histogram and the first reviews the page shows. When the link opens another product, the run returns the product of the page it ends on, with that page's URL and item number.

- Site: guitarcenter.com
- Address: `reduck/guitarcenter.com/get-product`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/guitarcenter.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/guitarcenter.com/get-product
```

## Input

- `url` (string, required): The product page, for example https://www.guitarcenter.com/BOSS/DS-1-Distortion-Pedal-1274034492388.gc (the url of a Search Guitar Center products result).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5, as the stars show it. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the shipping box, for example "Free Delivery".
- `condition` (string | null, required): Used, Vintage and the like; null for a new product.
- `availability` (string | null, required): The stock line of the shipping box, for example "In Stock".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The shipping rate the page gives for that delivery: 0 for free delivery. Null when the page shows no delivery line.
- `brand` (string | null, optional)
- `badges` (array, optional)
- `reviews` (array, optional): The first reviews the page shows (6, newest first).
- `savings` (string | null, optional): The savings line as the page writes it, for example "Save $100.00 (11.76%)".
- `features` (array, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional): The struck-through price, null when none.
- `pos_number` (string | null, optional)
- `description` (string | null, optional)
- `rating_histogram` (array | null, optional): Count of reviews with 1, 2, 3, 4 and 5 stars.

## FAQ

### What does "Get Guitar Center product" do?

Read one guitarcenter.com product page from its URL: item number, POS number, name, brand, price, list price and the savings line, currency, pictures, badges (On Sale, Guitar Center Exclusive), the shipping stock line ("In Stock") and delivery line ("Free Delivery") with the shipping price, rating and review count, condition for used gear, category path, description, features, the rating histogram and the first reviews the page shows. When the link opens another product, the run returns the product of the page it ends on, with that page's URL and item number.

### How do I automatically get Guitar Center product on guitarcenter.com?

Ask an AI agent connected to Reduck to run reduck/guitarcenter.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/guitarcenter.com/get-product

### Is there a guitarcenter.com API to get Guitar Center product?

You do not need one. "Get Guitar Center product" drives the real guitarcenter.com pages in a browser, so it works whether or not guitarcenter.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, price, badges, images, rating, reviews, savings, currency, delivery, features, condition, categories, list_price, pos_number, description, availability, review_count, shipping_price, rating_histogram.

### Do I need to be logged in to guitarcenter.com?

No. It only uses pages of guitarcenter.com that are reachable without signing in.

### Does it change anything on guitarcenter.com, or only read data?

It only reads. It looks things up on guitarcenter.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/guitarcenter.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/guitarcenter.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/guitarcenter.com/get-product
