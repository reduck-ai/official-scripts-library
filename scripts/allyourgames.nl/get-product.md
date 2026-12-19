# Get AllYourGames.nl product

Automatically get AllYourGames.nl product on allyourgames.nl. Read one product of the AllYourGames.nl games shop from its URL: name, brand, EAN, price in euros, pictures, labels as the shop writes them (for example "KERST DEAL" or a release date), stock line ("Op voorraad", "Niet op voorraad", "Pre-order"), delivery line, free-shipping badge, its rating out of 10, the count of reviews per star and the reviews the page lists, and the categories it is shown in. A URL that is not a product of the shop fails with cause "not_found". When the shop refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: allyourgames.nl
- Address: `reduck/allyourgames.nl/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allyourgames.nl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allyourgames.nl/get-product
```

## Input

- `url` (string, required): The product's URL on allyourgames.nl (from search-products or list_deals), or its path such as nintendo-switch-mario-kart-8-deluxe.html.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average rating on the page's scale of 10. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `condition` (string | null, required): Null: the page states no condition per offer.
- `availability` (string | null, required)
- `review_count` (integer | null, required): Null: the page shows no single count beside the rating; see rating_breakdown.
- `shipping_price` (number | null, required): 0 when the page shows its free-shipping badge, else null.
- `id` (string | null, optional)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `labels` (array, optional)
- `reviews` (array, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `rating_max` (number, optional)
- `rating_breakdown` (array, optional)
- `free_shipping_label` (string | null, optional)

## FAQ

### What does "Get AllYourGames.nl product" do?

Read one product of the AllYourGames.nl games shop from its URL: name, brand, EAN, price in euros, pictures, labels as the shop writes them (for example "KERST DEAL" or a release date), stock line ("Op voorraad", "Niet op voorraad", "Pre-order"), delivery line, free-shipping badge, its rating out of 10, the count of reviews per star and the reviews the page lists, and the categories it is shown in. A URL that is not a product of the shop fails with cause "not_found". When the shop refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get AllYourGames.nl product on allyourgames.nl?

Ask an AI agent connected to Reduck to run reduck/allyourgames.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allyourgames.nl/get-product

### Is there a allyourgames.nl API to get AllYourGames.nl product?

You do not need one. "Get AllYourGames.nl product" drives the real allyourgames.nl pages in a browser, so it works whether or not allyourgames.nl offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, ean, url, name, brand, price, images, labels, rating, reviews, currency, delivery, condition, categories, list_price, price_text, rating_max, availability, review_count, shipping_price, rating_breakdown, free_shipping_label.

### Do I need to be logged in to allyourgames.nl?

No. It only uses pages of allyourgames.nl that are reachable without signing in.

### Does it change anything on allyourgames.nl, or only read data?

It only reads. It looks things up on allyourgames.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allyourgames.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allyourgames.nl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allyourgames.nl/get-product
