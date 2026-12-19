# Get Bloomingdale's product

Automatically get Bloomingdale's product on bloomingdales.com. Read one Bloomingdales.com product by id or link: name, brand, description, bullet points, price and regular price in US dollars, the prices as Bloomingdale's writes them, percent off, when the sale ends, badges, rating, review count and rating distribution, the first reviews the page shows, the stock line and the shipping line of the color and size the page opens on, its standard shipping fee, shipping notes, the most per order, every picture of its gallery, and every variant (UPC id and number, color, size, in stock, stock line, ship message, seller, price). Bloomingdale's serves browsers in the United States: callers must run it there. An id that Bloomingdale's does not know fails with a message that says so. When Bloomingdale's refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: bloomingdales.com
- Address: `reduck/bloomingdales.com/get-product`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bloomingdales.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bloomingdales.com/get-product
```

## Input

- `product` (string, required): A Bloomingdale's product id (e.g. "631292") or a product link with ?ID=, as returned by Search Bloomingdale's products.

## Output

- `id` (string, required)
- `url` (string, required): The product's page on bloomingdales.com.
- `name` (string | null, required)
- `price` (number | null, required): The price to pay in US dollars: the lowest current price the page shows first (the sale price when on sale, the low end of a range across variants). Null when the page shows no price.
- `images` (array, required): Every picture of the product's gallery, main one first.
- `rating` (number | null, required): Average rating out of 5. Null when no one rated it.
- `currency` (string | null, required): ISO 4217 code of the currency of price (USD).
- `delivery` (string | null, required): The shipping line of the color and size the page opens on, e.g. "Usually leaves the facility within 2 business days.".
- `variants` (array, required)
- `condition` (string | null, required): Null: Bloomingdale's states no condition on its products.
- `availability` (string | null, required): The stock line of the color and size the page opens on, e.g. "In Stock". Null when it states none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The standard shipping fee of the color and size the page opens on, in US dollars (0 when standard shipping is free). Null when it states none.
- `brand` (string | null, optional)
- `badges` (array, optional)
- `bullets` (array, optional)
- `reviews` (array, optional): The reviews the page shows first, newest first.
- `discount` (string | null, optional): e.g. "(40% off)".
- `sale_ends` (string | null, optional): e.g. "Sale ends 12/24/26".
- `list_price` (number | null, optional): The lowest regular or original price, when it is above price.
- `price_text` (string | null, optional): The prices as Bloomingdale's writes them, e.g. "Orig. $23.00 - $128.00 Sale $13.80 - $76.80".
- `description` (string | null, optional)
- `max_quantity` (integer | null, optional)
- `selected_size` (string | null, optional)
- `review_summary` (string | null, optional): The summary of the reviews the page shows.
- `selected_color` (string | null, optional)
- `shipping_notes` (array, optional): e.g. "These items qualify for Free Shipping with minimum purchase!".
- `rating_distribution` (array, optional)
- `recommended_percent` (number | null, optional)

## FAQ

### What does "Get Bloomingdale's product" do?

Read one Bloomingdales.com product by id or link: name, brand, description, bullet points, price and regular price in US dollars, the prices as Bloomingdale's writes them, percent off, when the sale ends, badges, rating, review count and rating distribution, the first reviews the page shows, the stock line and the shipping line of the color and size the page opens on, its standard shipping fee, shipping notes, the most per order, every picture of its gallery, and every variant (UPC id and number, color, size, in stock, stock line, ship message, seller, price). Bloomingdale's serves browsers in the United States: callers must run it there. An id that Bloomingdale's does not know fails with a message that says so. When Bloomingdale's refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically get Bloomingdale's product on bloomingdales.com?

Ask an AI agent connected to Reduck to run reduck/bloomingdales.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bloomingdales.com/get-product

### Is there a bloomingdales.com API to get Bloomingdale's product?

You do not need one. "Get Bloomingdale's product" drives the real bloomingdales.com pages in a browser, so it works whether or not bloomingdales.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, price, badges, images, rating, bullets, reviews, currency, delivery, discount, variants, condition, sale_ends, list_price, price_text, description, availability, max_quantity, review_count, selected_size, review_summary, selected_color, shipping_notes, shipping_price, rating_distribution, recommended_percent.

### Do I need to be logged in to bloomingdales.com?

No. It only uses pages of bloomingdales.com that are reachable without signing in.

### Does it change anything on bloomingdales.com, or only read data?

It only reads. It looks things up on bloomingdales.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bloomingdales.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bloomingdales.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bloomingdales.com/get-product
