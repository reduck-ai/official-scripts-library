# Get a Shure USA product

Automatically get a Shure USA product on shure.com. Read one product page of the Shure US store (https://www.shure.com/en-US/products/...): title, subheading, SKU, store item id, UPC, badges (for example "Save $120"), rating, number of ratings and recommend percentage, price, price before discount and the discount message, availability and whether it can go in the cart, the options of the page (colour, switch, cable) with the selected one, description, features, what is in the box, life cycle status and the gallery pictures. The page can send to a variant URL (?variant=...): url is the page read.

- Site: shure.com
- Address: `reduck/shure.com/get-product`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shure.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shure.com/get-product
```

## Input

- `url` (string, required): A product page of the Shure US store, for example https://www.shure.com/en-US/products/microphones/sm58. A ?variant= link reads that variant.

## Output

- `url` (string, required): The page read, with the variant the page selected.
- `title` (string, required): The product name.
- `images` (array, required): The gallery pictures, once each.
- `options` (array, required): The option groups of the page.
- `reviews` (array, required): The reviews the page embeds in its product data. Empty when it embeds none.
- `currency` (string, required): ISO code, USD.
- `sku` (string | null, optional): The SKU the page shows (for example SM58-LC).
- `upc` (string | null, optional): The UPC of the variant.
- `price` (number | null, optional): The price now. Null when the store shows no price.
- `badges` (array, optional): The badges above the name (for example "Save $20", "Best Sellers").
- `rating` (number | null, optional): Average stars out of 5. Null when the page shows none.
- `item_id` (string | null, optional): The id of the item in the store (for example SHU SM58LC), as list_deals returns it.
- `features` (array, optional): The feature list of the product.
- `in_the_box` (array, optional): What the box holds.
- `list_price` (number | null, optional): The struck-through price. Null when the page shows none.
- `subheading` (string | null, optional): The line under the name.
- `description` (string | null, optional): The product description, as text.
- `availability` (string | null, optional): The stock message of the price block, as the page writes it (for example "More On The Way", "Preorder Today"). Null when it shows none.
- `review_count` (integer | null, optional): The number of ratings. Null when the page shows none.
- `discount_label` (string | null, optional): The discount message of the price block, as the page writes it (for example "18% Off!"). Null when there is none.
- `can_add_to_cart` (boolean, optional): True when the page shows the quantity and Add to Cart form.
- `life_cycle_status` (string | null, optional): Shure's status of the product (for example new, available).
- `recommend_percent` (number | null, optional): The percentage of reviewers who would recommend the product. Null when the page shows none.

## FAQ

### What does "Get a Shure USA product" do?

Read one product page of the Shure US store (https://www.shure.com/en-US/products/...): title, subheading, SKU, store item id, UPC, badges (for example "Save $120"), rating, number of ratings and recommend percentage, price, price before discount and the discount message, availability and whether it can go in the cart, the options of the page (colour, switch, cable) with the selected one, description, features, what is in the box, life cycle status and the gallery pictures. The page can send to a variant URL (?variant=...): url is the page read.

### How do I automatically get a Shure USA product on shure.com?

Ask an AI agent connected to Reduck to run reduck/shure.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shure.com/get-product

### Is there a shure.com API to get a Shure USA product?

You do not need one. "Get a Shure USA product" drives the real shure.com pages in a browser, so it works whether or not shure.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, upc, url, price, title, badges, images, rating, item_id, options, reviews, currency, features, in_the_box, list_price, subheading, description, availability, review_count, discount_label, can_add_to_cart, life_cycle_status, recommend_percent.

### Do I need to be logged in to shure.com?

No. It only uses pages of shure.com that are reachable without signing in.

### Does it change anything on shure.com, or only read data?

It only reads. It looks things up on shure.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shure.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shure.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shure.com/get-product
