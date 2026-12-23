# Get GameStop product

Automatically get GameStop product on gamestop.com. Read a GameStop product: price, availability, condition, platform, rating and images.

- Site: gamestop.com
- Address: `reduck/gamestop.com/get-product`
- Updated: 2026-12-18 (v11)
- Author: Reduck AI (reduck)

## About

Give it a product id or link. Use it to check a game or console price and stock before you buy. It also gives the ids of the same product in its other conditions. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gamestop.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gamestop.com/get-product
```

## Input

- `product` (string, required): GameStop product id (variant id such as 425555, product id such as 20021896, or the id of a graded trading card such as PSA64087359) or product link.

## Output

- `id` (string, required): The variant (one condition and edition) the product page shows, whose name, price and buy box are returned. A product id input shows the variant the site selects first.
- `url` (string | null, required): The product page read, with the requested variant selected.
- `name` (string | null, required): The name the page shows for the variant shown.
- `brand` (string | null, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): The average rating out of 5 that the page shows beside the name, with one decimal as the page writes it (4.5). Null when no one rated the product, or when the page did not load its ratings.
- `seller` (string | null, required)
- `edition` (string | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The line of the delivery option the page selects, in its words, with its cost and its date ("Ship to Home - $7.99 · FREE for Pros on $54+. Exclusions apply · 2-3 business days"). For a graded trading card, its delivery line and its shipping terms. Null when the page selects none, or a pickup in store.
- `platform` (string | null, required)
- `preorder` (boolean | null, required)
- `variants` (array, required): The other variants of the product (conditions, editions), with the store's own flags. These flags are not what a shopper sees: they can say available for a variant whose page shows Not Available. Call get-product with a variant id to read its page.
- `available` (boolean | null, required): True only when the page shows the requested variant and its buy button can be pressed (Add to Cart, Pre-Order). False when the button shows Not Available or the page shows another variant.
- `condition` (string | null, required): The condition of the variant shown (New, Pre-Owned, Refurbished), or the grade of a graded trading card (PSA GEM MT 10).
- `publisher` (string | null, required)
- `buy_button` (string | null, required): The words of the buy button of the page ("Add to Cart", "Not Available", "Pre-Order").
- `list_price` (number | null, required)
- `product_id` (string | null, required)
- `availability` (string | null, required): The delivery line the page shows for the variant shown, in its words: the selected delivery option, else the first one, with its status ("Ship to Home: 2-3 business days", "Ship to Home: Not Available"). For a graded trading card, "Ships to home (2-3 business days)". Null when the page shows no delivery options.
- `max_quantity` (integer | null, required)
- `requested_id` (string | null, required): The variant asked for: the variant id given, or the variant the site selects first for a product id.
- `review_count` (integer | null, required): The number of reviews the page shows beside the rating ("(6044)" is 6044), counted over all conditions and editions of the product. Null when no one rated it, or when the page did not load its ratings.
- `shipping_price` (number | null, required): What Ship to Home adds to price, in currency, for a shopper who is not a Pro member. Null when the page shows no amount (a graded trading card: GameStop gives it in the cart), when the product cannot be shipped, or when the page selects another delivery option.
- `delivery_options` (array, required): Each delivery option of the page (Ship to Home, Pick up in-store, Same Day Delivery), with its status in the page's words, whether the page offers it, and whether it is selected. Empty when the page lets the shopper choose none.
- `requested_variant_shown` (boolean, required): False when the page, opened on the requested variant, shows another one: a shopper cannot select the requested variant, so available is false.

## FAQ

### What does "Get GameStop product" do?

Read a GameStop product by id or link as its page shows it, with the requested variant (condition, edition) selected: name, price, the buy button's words (Add to Cart, Not Available), whether it can be bought (available), the delivery options with their status (Ship to Home, Pick up in-store, Same Day Delivery), condition, edition, platform, rating, images and the variant ids of its other conditions and editions. A product id reads the variant the site shows first. When the page shows another variant than the one asked for, requested_variant_shown is false and available is false. The variants list carries the store's own flags, which can say available for a variant whose page shows Not Available: read a variant with its own id to know.

### How do I automatically get GameStop product on gamestop.com?

Ask an AI agent connected to Reduck to run reduck/gamestop.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gamestop.com/get-product

### Is there a gamestop.com API to get GameStop product?

You do not need one. "Get GameStop product" drives the real gamestop.com pages in a browser, so it works whether or not gamestop.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, price, images, rating, seller, edition, currency, delivery, platform, preorder, variants, available, condition, publisher, buy_button, list_price, product_id, availability, max_quantity, requested_id, review_count, shipping_price, delivery_options, requested_variant_shown.

### Do I need to be logged in to gamestop.com?

No. It only uses pages of gamestop.com that are reachable without signing in.

### Does it change anything on gamestop.com, or only read data?

It only reads. It looks things up on gamestop.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gamestop.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gamestop.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gamestop.com/get-product
