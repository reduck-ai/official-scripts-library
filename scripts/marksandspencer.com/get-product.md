# Get Marks & Spencer product

Automatically get Marks & Spencer product on marksandspencer.com. Read one product of Marks & Spencer's UK store (marksandspencer.com) from its URL or its product code (for example P60761154): name, brand, price in pounds and the price before a reduction, pictures, description, composition, colours, sizes with whether each is in stock, delivery line, offers, rating, review count, rating breakdown and the reviews the page shows. The colour in the URL is the one read; without one, the page's first colour. A product that does not exist fails with cause "not_found". When the site refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: marksandspencer.com
- Address: `reduck/marksandspencer.com/get-product`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/marksandspencer.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/marksandspencer.com/get-product
```

## Input

- `url` (string, required): The product page's URL (from search-products or list_deals, its colour included), or the product code, e.g. P60761154.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of the selected colour, in pounds; its lowest when sizes differ in price.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line the page shows, e.g. "Free standard delivery over £75, otherwise from £3.99".
- `condition` (string | null, required): Null: M&S sells new items only.
- `availability` (string | null, required): Null: the page shows a stock line only once a size is chosen; see sizes.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: M&S's delivery price depends on the basket (free over a minimum).
- `brand` (string | null, optional)
- `sizes` (array, optional)
- `colour` (string | null, optional)
- `offers` (array, optional)
- `colours` (array, optional)
- `reviews` (array, optional)
- `off_sale` (boolean, optional)
- `price_max` (number | null, optional): The highest price among the sizes of the selected colour. Null when all sizes cost the same.
- `list_price` (number | null, optional)
- `unit_price` (string | null, optional)
- `composition` (string | null, optional)
- `description` (string | null, optional)
- `product_type` (string | null, optional)
- `recommended_count` (integer | null, optional)
- `rating_distribution` (array, optional)

## FAQ

### What does "Get Marks & Spencer product" do?

Read one product of Marks & Spencer's UK store (marksandspencer.com) from its URL or its product code (for example P60761154): name, brand, price in pounds and the price before a reduction, pictures, description, composition, colours, sizes with whether each is in stock, delivery line, offers, rating, review count, rating breakdown and the reviews the page shows. The colour in the URL is the one read; without one, the page's first colour. A product that does not exist fails with cause "not_found". When the site refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get Marks & Spencer product on marksandspencer.com?

Ask an AI agent connected to Reduck to run reduck/marksandspencer.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/marksandspencer.com/get-product

### Is there a marksandspencer.com API to get Marks & Spencer product?

You do not need one. "Get Marks & Spencer product" drives the real marksandspencer.com pages in a browser, so it works whether or not marksandspencer.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, price, sizes, colour, images, offers, rating, colours, reviews, currency, delivery, off_sale, condition, price_max, list_price, unit_price, composition, description, availability, product_type, review_count, shipping_price, recommended_count, rating_distribution.

### Do I need to be logged in to marksandspencer.com?

No. It only uses pages of marksandspencer.com that are reachable without signing in.

### Does it change anything on marksandspencer.com, or only read data?

It only reads. It looks things up on marksandspencer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/marksandspencer.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/marksandspencer.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/marksandspencer.com/get-product
