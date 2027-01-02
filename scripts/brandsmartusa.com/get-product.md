# Get a BrandsMart USA product

Automatically get a BrandsMart USA product on brandsmartusa.com. Read one product page of BrandsMart USA (brandsmartusa.com) from its URL or its handle (the id in the URL, as search-products gives it). Returns url, handle, name, brand, codes (the model and SKU line), price, list_price (the struck-through price), savings (the "Save $…" label), currency (USD), images (the gallery), availability (the stock mark, e.g. "In stock"), delivery and shipping_price (when the page says Free Shipping), rating and review_count (null when the page says No Reviews), review_text, description and variant_id. A product that no longer exists fails with a not_found error.

- Site: brandsmartusa.com
- Address: `reduck/brandsmartusa.com/get-product`
- Updated: 2027-01-01 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brandsmartusa.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brandsmartusa.com/get-product
```

## Input

- `url` (string, optional): The product page URL, e.g. https://www.brandsmartusa.com/products/appliances-refrigerators-top-freezer-refrigerators-mrt21d3bst. Give url or handle.
- `handle` (string, optional): The product's handle, the part of its URL after /products/, as search-products returns it. Give url or handle.
- `zipCode` (string, optional): A US ZIP code for the site's Free Local Delivery check (served in parts of Florida and Georgia): delivery then gives the local-delivery line when that ZIP is served.

## Output

- `url` (string, required)
- `name` (string, required)
- `handle` (string, required)
- `brand` (string | null, optional)
- `codes` (string | null, optional): The codes line of the page, e.g. "Model: MRT21D3BST | SKU: MRT21D3BST |".
- `price` (number | null, optional)
- `coupon` (string | null, optional): Null: the page shows no coupon.
- `images` (array, optional)
- `rating` (number | null, optional): Average stars out of 5. Null when no one reviewed it.
- `savings` (string | null, optional): The savings label, e.g. "Save $420.11". Null when none.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The delivery line of Ship to me, e.g. "Free Shipping". Null when none.
- `ships_to` (string | null, optional): Null: the page names no delivery place.
- `condition` (string | null, optional): Null: the page states no condition.
- `list_price` (number | null, optional): The struck-through price beside price. Null when none.
- `price_text` (string | null, optional)
- `variant_id` (string | null, optional)
- `description` (string | null, optional)
- `review_text` (string | null, optional): The review count line as shown, e.g. "No Reviews".
- `availability` (string | null, optional): The stock mark of the page, e.g. "In stock".
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): 0 when the page says Free Shipping, else null.

## FAQ

### What does "Get a BrandsMart USA product" do?

Read one product page of BrandsMart USA (brandsmartusa.com) from its URL or its handle (the id in the URL, as search-products gives it). Returns url, handle, name, brand, codes (the model and SKU line), price, list_price (the struck-through price), savings (the "Save $…" label), currency (USD), images (the gallery), availability (the stock mark, e.g. "In stock"), delivery and shipping_price (when the page says Free Shipping), rating and review_count (null when the page says No Reviews), review_text, description and variant_id. A product that no longer exists fails with a not_found error.

### How do I automatically get a BrandsMart USA product on brandsmartusa.com?

Ask an AI agent connected to Reduck to run reduck/brandsmartusa.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brandsmartusa.com/get-product

### Is there a brandsmartusa.com API to get a BrandsMart USA product?

You do not need one. "Get a BrandsMart USA product" drives the real brandsmartusa.com pages in a browser, so it works whether or not brandsmartusa.com offers an API for this.

### What information do I need to provide?

Optional: url, handle, zipCode.

### What does it return?

It returns url, name, brand, codes, price, coupon, handle, images, rating, savings, currency, delivery, ships_to, condition, list_price, price_text, variant_id, description, review_text, availability, review_count, shipping_price.

### Do I need to be logged in to brandsmartusa.com?

No. It only uses pages of brandsmartusa.com that are reachable without signing in.

### Does it change anything on brandsmartusa.com, or only read data?

It only reads. It looks things up on brandsmartusa.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brandsmartusa.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brandsmartusa.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brandsmartusa.com/get-product
