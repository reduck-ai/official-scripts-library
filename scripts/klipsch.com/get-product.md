# Get Klipsch product

Automatically get Klipsch product on klipsch.com. Read one product of Klipsch.com's US store from its URL or its id (the part after /products/ in its URL, as list_deals returns it). Returns its name and subtitle, SKU, price and price before the discount as numbers in USD with the page's text, the unit the price is for (Each, Per Pair), the discount text (for example "(51% OFF)"), the stock line (for example "Temporarily Out of Stock. Available for Backorder."), whether the page offers Add to Cart, the selected finish and every finish, the gallery pictures, rating and review count, description, key features, store perks, documents and breadcrumb. The rating is the one the page's review widget draws, or the page's structured data when the widget does not draw it. A product that does not exist fails with a user error. Run it on a managed browser with a US proxy (browser cloud, country US): Klipsch sends other countries to a local site without a shop.

- Site: klipsch.com
- Address: `reduck/klipsch.com/get-product`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/klipsch.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/klipsch.com/get-product
```

## Input

- `id` (string, optional): The part of the product URL after /products/, for example r-51m-bookshelf-speaker. Give url or id.
- `url` (string, optional): The product's page, for example https://www.klipsch.com/products/r-51m-bookshelf-speaker (the url of list_deals). Give url or id.

## Output

- `id` (string, required): The part of the product URL after /products/.
- `url` (string, required)
- `name` (string, required): The product name as the page writes it, for example R-51M.
- `sku` (string | null, optional): Klipsch's part number of the selected finish.
- `brand` (string | null, optional)
- `perks` (array, optional): The perks under the buy box, for example Free Ground Shipping or Extended 90-day Returns.
- `price` (number | null, optional): The price the page shows, in currency. Null when the page shows no price.
- `finish` (string | null, optional): The finish the page selects, when it offers finishes.
- `images` (array, optional): The pictures of the gallery, in its order.
- `rating` (number | null, optional): Average stars out of 5. Null when the page shows no rating.
- `currency` (string | null, optional): USD, or null when the page shows no price.
- `features` (array, optional): The headings of the Key Product Features section. Empty when the page has none.
- `finishes` (array, optional): Every finish the page offers. Empty when it offers none.
- `subtitle` (string | null, optional): The line under the name, for example Bookshelf Speakers.
- `documents` (array, optional): The links of the Documents section (spec sheet, manual).
- `image_url` (string | null, optional)
- `item_name` (string | null, optional): The full name of the item sold, from the buy box, for example R-51M Bookshelf Speaker (Pair).
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price; null when the page shows none.
- `price_text` (string | null, optional): The price as the page writes it.
- `description` (string | null, optional): The text under the name.
- `price_label` (string | null, optional): What the price is for, in the site's words (Each, Per Pair).
- `purchasable` (boolean, optional): True when the buy box has an Add to Cart button.
- `availability` (string | null, optional): The stock line of the buy box, for example Temporarily Out of Stock. Available for Backorder.; null when it shows none.
- `review_count` (integer | null, optional): The number of reviews the rating averages; null when rating is null.
- `discount_label` (string | null, optional): The discount next to the price, as the page writes it, for example (51% OFF); null when none.
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Klipsch product" do?

Read one product of Klipsch.com's US store from its URL or its id (the part after /products/ in its URL, as list_deals returns it). Returns its name and subtitle, SKU, price and price before the discount as numbers in USD with the page's text, the unit the price is for (Each, Per Pair), the discount text (for example "(51% OFF)"), the stock line (for example "Temporarily Out of Stock. Available for Backorder."), whether the page offers Add to Cart, the selected finish and every finish, the gallery pictures, rating and review count, description, key features, store perks, documents and breadcrumb. The rating is the one the page's review widget draws, or the page's structured data when the widget does not draw it. A product that does not exist fails with a user error. Run it on a managed browser with a US proxy (browser cloud, country US): Klipsch sends other countries to a local site without a shop.

### How do I automatically get Klipsch product on klipsch.com?

Ask an AI agent connected to Reduck to run reduck/klipsch.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/klipsch.com/get-product

### Is there a klipsch.com API to get Klipsch product?

You do not need one. "Get Klipsch product" drives the real klipsch.com pages in a browser, so it works whether or not klipsch.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, sku, url, name, brand, perks, price, finish, images, rating, currency, features, finishes, subtitle, documents, image_url, item_name, breadcrumb, list_price, price_text, description, price_label, purchasable, availability, review_count, discount_label, list_price_text.

### Do I need to be logged in to klipsch.com?

No. It only uses pages of klipsch.com that are reachable without signing in.

### Does it change anything on klipsch.com, or only read data?

It only reads. It looks things up on klipsch.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/klipsch.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/klipsch.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/klipsch.com/get-product
