# Get Nintendo store product

Automatically get Nintendo store product on nintendo.com. Read one product of the US Nintendo store (nintendo.com/us) from its link or its URL key, as Search Nintendo store products and List Nintendo store deals return them: name, price in US dollars, regular price, percent off and end of the sale while it is on sale, pictures, availability label, whether it can be bought now or is sold out for good, pre-order, category, platform, edition and the other editions, release date, publisher and developer, description, ESRB rating and descriptors, genres, features, play modes, players, languages, Nintendo Switch Online features and Nintendo Switch 2 compatibility. Nintendo shows no ratings or reviews, and its delivery prices depend on the order total: those fields are null. A link to a product that does not exist fails. When Nintendo refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: nintendo.com
- Address: `reduck/nintendo.com/get-product`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/nintendo.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/nintendo.com/get-product
```

## Input

- `url` (string, required): The product's link (https://www.nintendo.com/us/store/products/mario-kart-8-deluxe-switch/) or its URL key (mario-kart-8-deluxe-switch), from Search Nintendo store products.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay, in US dollars; 0 for a free download.
- `images` (array, required)
- `rating` (number | null, required): Always null: Nintendo shows no customer ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line for the product.
- `condition` (string | null, required): Always null: Nintendo sells new products only and states no condition.
- `availability` (string | null, required): Nintendo's availability label, for example "Available now", "Pre-order", "Coming soon". Null when the product has none (most hardware and merchandise).
- `review_count` (integer | null, required): Always null: Nintendo shows no reviews.
- `shipping_price` (number | null, required): Null: Nintendo's shipping depends on the order total (free from $50).
- `sku` (string | null, optional)
- `nsuid` (string | null, optional)
- `genres` (array, optional)
- `edition` (string | null, optional)
- `players` (string | null, optional)
- `url_key` (string | null, optional)
- `category` (string | null, optional)
- `editions` (array, optional)
- `features` (array, optional)
- `headline` (string | null, optional)
- `platform` (string | null, optional)
- `preorder` (boolean | null, optional)
- `developer` (string | null, optional)
- `exclusive` (boolean | null, optional)
- `publisher` (string | null, optional)
- `list_price` (number | null, optional): The struck-through price while the product is on sale.
- `play_modes` (array, optional)
- `description` (string | null, optional)
- `percent_off` (number | null, optional)
- `purchasable` (boolean | null, optional): Whether the store sells it now.
- `nso_features` (array, optional)
- `release_date` (string | null, optional)
- `sale_ends_at` (string | null, optional)
- `compatibility` (string | null, optional)
- `content_rating` (object | null, optional)
- `content_descriptors` (array, optional)
- `supported_languages` (array, optional)
- `release_date_display` (string | null, optional)
- `sold_out_permanently` (boolean | null, optional)

## FAQ

### What does "Get Nintendo store product" do?

Read one product of the US Nintendo store (nintendo.com/us) from its link or its URL key, as Search Nintendo store products and List Nintendo store deals return them: name, price in US dollars, regular price, percent off and end of the sale while it is on sale, pictures, availability label, whether it can be bought now or is sold out for good, pre-order, category, platform, edition and the other editions, release date, publisher and developer, description, ESRB rating and descriptors, genres, features, play modes, players, languages, Nintendo Switch Online features and Nintendo Switch 2 compatibility. Nintendo shows no ratings or reviews, and its delivery prices depend on the order total: those fields are null. A link to a product that does not exist fails. When Nintendo refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically get Nintendo store product on nintendo.com?

Ask an AI agent connected to Reduck to run reduck/nintendo.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nintendo.com/get-product

### Is there a nintendo.com API to get Nintendo store product?

You do not need one. "Get Nintendo store product" drives the real nintendo.com pages in a browser, so it works whether or not nintendo.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, nsuid, price, genres, images, rating, edition, players, url_key, category, currency, delivery, editions, features, headline, platform, preorder, condition, developer, exclusive, publisher, list_price, play_modes, description, percent_off, purchasable, availability, nso_features, release_date, review_count, sale_ends_at, compatibility, content_rating, shipping_price, content_descriptors, supported_languages, release_date_display, sold_out_permanently.

### Do I need to be logged in to nintendo.com?

No. It only uses pages of nintendo.com that are reachable without signing in.

### Does it change anything on nintendo.com, or only read data?

It only reads. It looks things up on nintendo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/nintendo.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nintendo.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/nintendo.com/get-product
