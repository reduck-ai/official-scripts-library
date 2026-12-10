# Get Consumer Cellular product

Automatically get Consumer Cellular product on consumercellular.com. Read one phone or device of Consumer Cellular (consumercellular.com) from its URL or its product id (as search-products returns them). Returns its name, brand, category, tagline, description, key features and specs, the price of the variant the page selects first (sale price, regular price, monthly payment, stock), every variant (colour, size, new or certified refurbished) with its own price and stock, the colours and sizes, the pictures, manuals, protection plans, and the rating and customer reviews the page holds (often none). A product id the shop does not sell (the site sends it back to its listing) fails with a clear error.

- Site: consumercellular.com
- Address: `reduck/consumercellular.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/consumercellular.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/get-product
```

## Input

- `product` (string, required): The product URL (https://www.consumercellular.com/shopping/details/<id>) or its product id, e.g. iris_easy_flip_2, as search-products returns them.

## Output

- `url` (string, required)
- `title` (string | null, required)
- `variants` (array, required): Every variant in the site's order; the first is the one the page selects.
- `requested` (string, required): The product the caller passed.
- `product_id` (string, required)
- `brand` (string | null, optional)
- `price` (number | null, optional): Full price of the variant the page selects first, in USD.
- `sizes` (array, optional)
- `specs` (array, optional): The spec lines of the page, e.g. size, weight, battery life.
- `colors` (array, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `manuals` (array, optional)
- `on_sale` (boolean | null, optional)
- `reviews` (array, optional): The customer reviews the page holds, as the site gives them. Empty when it holds none.
- `tagline` (string | null, optional)
- `category` (string | null, optional): The category of the breadcrumb, e.g. Flip Phone.
- `currency` (string, optional)
- `features` (array, optional): The site's feature flags, e.g. Is5GCapable.
- `image_url` (string | null, optional)
- `conditions` (array, optional)
- `full_title` (string | null, optional): Brand and name, as the page title writes them.
- `list_price` (number | null, optional): Price before the discount, in USD; null when that variant is not reduced.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `disclaimers` (array, optional)
- `availability` (string | null, optional): The site's stock state of that variant, e.g. InStock, OutOfStock.
- `can_purchase` (boolean | null, optional)
- `installments` (integer | null, optional)
- `key_features` (array, optional)
- `due_today_text` (string | null, optional)
- `list_price_text` (string | null, optional)
- `protection_plans` (array, optional)
- `monthly_price_text` (string | null, optional)

## FAQ

### What does "Get Consumer Cellular product" do?

Read one phone or device of Consumer Cellular (consumercellular.com) from its URL or its product id (as search-products returns them). Returns its name, brand, category, tagline, description, key features and specs, the price of the variant the page selects first (sale price, regular price, monthly payment, stock), every variant (colour, size, new or certified refurbished) with its own price and stock, the colours and sizes, the pictures, manuals, protection plans, and the rating and customer reviews the page holds (often none). A product id the shop does not sell (the site sends it back to its listing) fails with a clear error.

### How do I automatically get Consumer Cellular product on consumercellular.com?

Ask an AI agent connected to Reduck to run reduck/consumercellular.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/get-product

### Is there a consumercellular.com API to get Consumer Cellular product?

You do not need one. "Get Consumer Cellular product" drives the real consumercellular.com pages in a browser, so it works whether or not consumercellular.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, brand, price, sizes, specs, title, colors, images, rating, manuals, on_sale, reviews, tagline, category, currency, features, variants, image_url, requested, conditions, full_title, list_price, price_text, product_id, description, disclaimers, availability, can_purchase, installments, key_features, due_today_text, list_price_text, protection_plans, monthly_price_text.

### Do I need to be logged in to consumercellular.com?

No. It only uses pages of consumercellular.com that are reachable without signing in.

### Does it change anything on consumercellular.com, or only read data?

It only reads. It looks things up on consumercellular.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/consumercellular.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/consumercellular.com/get-product
