# Get Kiabi product

Automatically get Kiabi product on kiabi.com. Fetch one Kiabi France (kiabi.com) product page from its link, as returned by Search Kiabi products. Returns the product id of the color shown, its model reference, title, brand, color, price and list price in euros, discount, rating and review count, description, composition, breadcrumb, images, the seller (Kiabi or a partner seller), and its sizes, each with the sku to pass to Add Kiabi product to cart, its price, stock and whether it can be bought online. Also lists the other colors with their product id. A link that is not a Kiabi product page fails with an error that says so.

- Site: kiabi.com
- Address: `reduck/kiabi.com/get-product`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kiabi.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kiabi.com/get-product
```

## Input

- `url` (string, required): Link of the product page on kiabi.com (it ends with _P<model>C<color>), as returned by Search Kiabi products.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required)
- `sizes` (array, required)
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line with its price, condition and delay, in the page's words (for example "Livraison à domicile : 4,50€, gratuit dès 50€* - Sous 3 à 4 jours ouvrés").
- `condition` (string | null, required): Null: Kiabi sells new items and the page states no condition.
- `product_id` (string, required): Kiabi's id of the product in the color shown.
- `availability` (string | null, required): The first line of the page's delivery panel with its delay, in French (for example "Livraison en magasin : gratuite - Sous 1 à 3 jours ouvrés"). Null when the product cannot be bought online or the panel is missing.
- `other_colors` (array, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The home delivery price the page shows, in euros, when the product costs less than the free-delivery threshold it states. Null at or above that threshold (free then depends on the basket) or when the page shows none.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `title` (string | null, optional): The same as name.
- `seller` (string | null, optional): Kiabi or the partner seller.
- `model_ref` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The price before a discount; the same as price when there is none.
- `composition` (string | null, optional)
- `description` (string | null, optional)
- `available_online` (boolean | null, optional)
- `discount_percent` (number | null, optional)

## FAQ

### What does "Get Kiabi product" do?

Fetch one Kiabi France (kiabi.com) product page from its link, as returned by Search Kiabi products. Returns the product id of the color shown, its model reference, title, brand, color, price and list price in euros, discount, rating and review count, description, composition, breadcrumb, images, the seller (Kiabi or a partner seller), and its sizes, each with the sku to pass to Add Kiabi product to cart, its price, stock and whether it can be bought online. Also lists the other colors with their product id. A link that is not a Kiabi product page fails with an error that says so.

### How do I automatically get Kiabi product on kiabi.com?

Ask an AI agent connected to Reduck to run reduck/kiabi.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kiabi.com/get-product

### Is there a kiabi.com API to get Kiabi product?

You do not need one. "Get Kiabi product" drives the real kiabi.com pages in a browser, so it works whether or not kiabi.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, name, brand, color, price, sizes, title, images, rating, seller, currency, delivery, condition, model_ref, breadcrumb, list_price, product_id, composition, description, availability, other_colors, review_count, shipping_price, available_online, discount_percent.

### Do I need to be logged in to kiabi.com?

No. It only uses pages of kiabi.com that are reachable without signing in.

### Does it change anything on kiabi.com, or only read data?

It only reads. It looks things up on kiabi.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kiabi.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kiabi.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kiabi.com/get-product
