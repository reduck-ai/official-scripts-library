# Get Acoustic Sounds product

Automatically get Acoustic Sounds product on acousticsounds.com. Read one product of the Acoustic Sounds store (a record, SACD, CD or piece of audio equipment) from its URL or id: its name, artist, edition, label, genre, catalogue number, UPC, availability, category (format), price in US dollars, original price and notes when it is reduced, picture, customer rating and rating count, description and track list. A product that does not exist fails with cause "not_found". When the store refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: acousticsounds.com
- Address: `reduck/acousticsounds.com/get-product`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/acousticsounds.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/acousticsounds.com/get-product
```

## Input

- `id` (string, optional): The product's id, the number after /d/ in its URL. Give url or id.
- `url` (string, optional): The product's page, for example https://store.acousticsounds.com/d/184768/Steely_Dan-Aja-Vinyl_LP_with_Damaged_Cover, as Search Acoustic Sounds products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required): Artist and title as the page's heading writes them, without the edition.
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Customers' average stars out of 5. Null when no one rated it.
- `currency` (string | null, required): USD when a price is shown.
- `delivery` (string | null, required): Null: the page shows no delivery line.
- `condition` (string | null, required): The category when it states a condition (a preowned record, a damaged cover or case). Null for new items.
- `availability` (string | null, required): The page's availability line, for example In Stock or Limited Stock.
- `review_count` (integer | null, required): How many people rated it.
- `shipping_price` (number | null, required): Null: the page shows no delivery price (the store ships free only above an order total).
- `upc` (string | null, optional)
- `genre` (string | null, optional)
- `label` (string | null, optional)
- `artist` (string | null, optional)
- `tracks` (array, optional)
- `edition` (string | null, optional): The edition the heading adds, for example Numbered Limited Edition.
- `category` (string | null, optional): The format or category, for example 180 Gram Vinyl Record.
- `sale_note` (string | null, optional): The note in the price box, for example that all sales are final on this item.
- `list_price` (number | null, optional): The original price shown above a reduced price. Null when none is shown.
- `price_text` (string | null, optional)
- `product_no` (string | null, optional)
- `description` (string | null, optional)
- `discount_note` (string | null, optional)
- `list_price_label` (string | null, optional)

## FAQ

### What does "Get Acoustic Sounds product" do?

Read one product of the Acoustic Sounds store (a record, SACD, CD or piece of audio equipment) from its URL or id: its name, artist, edition, label, genre, catalogue number, UPC, availability, category (format), price in US dollars, original price and notes when it is reduced, picture, customer rating and rating count, description and track list. A product that does not exist fails with cause "not_found". When the store refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get Acoustic Sounds product on acousticsounds.com?

Ask an AI agent connected to Reduck to run reduck/acousticsounds.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acousticsounds.com/get-product

### Is there a acousticsounds.com API to get Acoustic Sounds product?

You do not need one. "Get Acoustic Sounds product" drives the real acousticsounds.com pages in a browser, so it works whether or not acousticsounds.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, upc, url, name, genre, label, price, artist, images, rating, tracks, edition, category, currency, delivery, condition, sale_note, list_price, price_text, product_no, description, availability, review_count, discount_note, shipping_price, list_price_label.

### Do I need to be logged in to acousticsounds.com?

No. It only uses pages of acousticsounds.com that are reachable without signing in.

### Does it change anything on acousticsounds.com, or only read data?

It only reads. It looks things up on acousticsounds.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/acousticsounds.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acousticsounds.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/acousticsounds.com/get-product
