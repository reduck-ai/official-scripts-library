# Get Abercrombie & Fitch product

Automatically get Abercrombie & Fitch product on abercrombie.com. Read one product of abercrombie.com (US store) from its page URL: name, price and price before a discount in US dollars, the site's price line, rating and review count, rating distribution, the stock line the page shows ("Almost Gone!"), badges, description, fabric, care, the colours of the collection with their product ids and links, the sizes of the shown colour with their stock status, and the gallery pictures. A product the site no longer has fails with a clear error.

- Site: abercrombie.com
- Address: `reduck/abercrombie.com/get-product`
- Updated: 2026-12-20 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abercrombie.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abercrombie.com/get-product
```

## Input

- `url` (string, required): The product page URL, as search-products returns it (https://www.abercrombie.com/shop/us/p/<name>-<id>).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the product page shows no delivery line.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The stock line the page shows, for example "Almost Gone!". Null when it shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows only a free-shipping threshold, a condition.
- `care` (array, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `fabric` (string | null, optional)
- `in_stock` (boolean | null, optional): The page's own data: whether the product is offered as in stock.
- `final_sale` (boolean | null, optional)
- `list_price` (number | null, optional)
- `price_flag` (string | null, optional)
- `price_text` (string | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `short_description` (string | null, optional)
- `rating_distribution` (array, optional)

## FAQ

### What does "Get Abercrombie & Fitch product" do?

Read one product of abercrombie.com (US store) from its page URL: name, price and price before a discount in US dollars, the site's price line, rating and review count, rating distribution, the stock line the page shows ("Almost Gone!"), badges, description, fabric, care, the colours of the collection with their product ids and links, the sizes of the shown colour with their stock status, and the gallery pictures. A product the site no longer has fails with a clear error.

### How do I automatically get Abercrombie & Fitch product on abercrombie.com?

Ask an AI agent connected to Reduck to run reduck/abercrombie.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abercrombie.com/get-product

### Is there a abercrombie.com API to get Abercrombie & Fitch product?

You do not need one. "Get Abercrombie & Fitch product" drives the real abercrombie.com pages in a browser, so it works whether or not abercrombie.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, care, name, color, price, sizes, badges, colors, fabric, images, rating, currency, delivery, in_stock, condition, final_sale, list_price, price_flag, price_text, breadcrumbs, description, availability, review_count, shipping_price, short_description, rating_distribution.

### Do I need to be logged in to abercrombie.com?

No. It only uses pages of abercrombie.com that are reachable without signing in.

### Does it change anything on abercrombie.com, or only read data?

It only reads. It looks things up on abercrombie.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abercrombie.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abercrombie.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abercrombie.com/get-product
