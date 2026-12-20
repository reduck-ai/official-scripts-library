# Get Academy product

Automatically get Academy product on academy.com. Get an Academy Sports + Outdoors product: price, rating, description, specifications and the stock of each variant.

- Site: academy.com
- Address: `reduck/academy.com/get-product`
- Updated: 2026-12-19 (v10)
- Author: Reduck AI (reduck)

## About

Use it to check the price or stock of a product. Give it the product link or the product name in its link. Each variant (color, size) comes with its price, regular price and online stock. An unknown product fails with an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/academy.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/academy.com/get-product
```

## Input

- `product` (string, required): An academy.com product link (/p/...) or the product name in it (for example yeti-duracoat-rambler-20-oz-tumbler, the id Search Academy products returns).

## Output

- `id` (string, required): The product's name in its link.
- `url` (string, required)
- `name` (string, required)
- `images` (array, required): The pictures of the colour the page opens on, main one first.
- `currency` (string, required): The currency of price, as a code: USD.
- `variants` (array, required)
- `part_number` (string, required): The site's product number, as Get Academy product reviews takes it.
- `brand` (string | null, optional)
- `price` (number | null, optional): The price of the variant the page opens on, in US dollars.
- `rating` (number | null, optional): Average stars out of 5.
- `delivery` (string | null, optional): The shipping estimate of the page's shipping option (Shipping Dec. 28-Dec. 29). Null when the item cannot ship or the site gave no estimate.
- `features` (array, optional)
- `condition` (string | null, optional): Null: Academy sells new items and shows no condition.
- `price_max` (number | null, optional)
- `price_min` (number | null, optional): Lowest price of the variants.
- `breadcrumb` (array, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The online stock line of the variant the page opens on, in the site's words (In Stock Online, Out Of Stock), else its store pickup line.
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): In US dollars: 0 when the site marks the item free to ship. Null when it shows no price.
- `specifications` (array, optional)

## FAQ

### What does "Get Academy product" do?

Read one Academy Sports + Outdoors product page from its link or the product name in its link: part number, name, brand, breadcrumb, price range in US dollars, rating and review count, description, features, specifications, and every variant (color, size, volume) with its sku, price, regular price, savings, image, badge and online stock (status and quantity, as the site states them). A product the site does not know fails with an error that says so.

### How do I automatically get Academy product on academy.com?

Ask an AI agent connected to Reduck to run reduck/academy.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/academy.com/get-product

### Is there a academy.com API to get Academy product?

You do not need one. "Get Academy product" drives the real academy.com pages in a browser, so it works whether or not academy.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, price, images, rating, currency, delivery, features, variants, condition, price_max, price_min, breadcrumb, description, part_number, availability, review_count, shipping_price, specifications.

### Do I need to be logged in to academy.com?

No. It only uses pages of academy.com that are reachable without signing in.

### Does it change anything on academy.com, or only read data?

It only reads. It looks things up on academy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/academy.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/academy.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/academy.com/get-product
