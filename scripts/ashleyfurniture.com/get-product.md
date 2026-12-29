# Get Ashley Furniture product

Automatically get Ashley Furniture product on ashleyfurniture.com. Read one Ashley Furniture (ashleyfurniture.com) product from its link or its item number: name, brand, price, regular price, pictures, badges, stock and delivery lines, rating, first reviews with the count per star, description, features, dimensions, materials, and its options (colour, size), each with the item number it opens and whether it is available. Price, stock and delivery depend on the delivery ZIP code: zipCode sets it, and ships_to gives the one the store used. shipping_price is 0 when the page says ground shipping is free; the page gives no price for home delivery, so it is null then. review_count counts the reviews of the same model in its other colours and sizes too, as the page does. A product that does not exist, or a link that opens another product, ends in an error that says so.

- Site: ashleyfurniture.com
- Address: `reduck/ashleyfurniture.com/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ashleyfurniture.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ashleyfurniture.com/get-product
```

## Input

- `product` (string, required): The URL of the product page, or its item number, for example 3100438 (url or id of a search result).
- `zipCode` (string, optional): US ZIP code to deliver to: price, stock and delivery depend on it. Default: the one the store gives the browser, else 10001.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay without the coupon.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery service, its ZIP code and its time, as the page writes them. Null when the product cannot be delivered.
- `ships_to` (string | null, required)
- `condition` (string | null, required): Null: the page states no condition.
- `list_price` (number | null, required): The regular price, when the page shows one beside the price.
- `availability` (string | null, required): The page's stock words ("Out of Stock"), else its delivery time ("Delivers in 2 to 3 weeks").
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says "Free Ground Shipping". Null when the page gives no delivery price.
- `brand` (string | null, optional)
- `badges` (array, optional)
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words: the special offers of the product, then the store's sign-up offer, each with its terms (minimum purchase, excluded products), separated by " | ". price never includes it. Null when the page shows none.
- `options` (array, optional)
- `reviews` (array | null, optional): The first reviews of the page, those of the product itself, then those of the same model in other colours or sizes. Null when they could not be read.
- `materials` (array, optional)
- `weight_lb` (number | null, optional)
- `breadcrumb` (array, optional)
- `dimensions` (array, optional)
- `promotions` (array, optional)
- `description` (string | null, optional)
- `included_items` (array, optional): The parts of a set. Empty for a single product.
- `review_summary` (string | null, optional)
- `feature_bullets` (array, optional)
- `rating_breakdown` (object | null, optional): Number of ratings per star. Null when it could not be read.
- `min_order_quantity` (number | null, optional)
- `assembly_instructions` (array, optional)

## FAQ

### What does "Get Ashley Furniture product" do?

Read one Ashley Furniture (ashleyfurniture.com) product from its link or its item number: name, brand, price, regular price, pictures, badges, stock and delivery lines, rating, first reviews with the count per star, description, features, dimensions, materials, and its options (colour, size), each with the item number it opens and whether it is available. Price, stock and delivery depend on the delivery ZIP code: zipCode sets it, and ships_to gives the one the store used. shipping_price is 0 when the page says ground shipping is free; the page gives no price for home delivery, so it is null then. review_count counts the reviews of the same model in its other colours and sizes too, as the page does. A product that does not exist, or a link that opens another product, ends in an error that says so.

### How do I automatically get Ashley Furniture product on ashleyfurniture.com?

Ask an AI agent connected to Reduck to run reduck/ashleyfurniture.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ashleyfurniture.com/get-product

### Is there a ashleyfurniture.com API to get Ashley Furniture product?

You do not need one. "Get Ashley Furniture product" drives the real ashleyfurniture.com pages in a browser, so it works whether or not ashleyfurniture.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, url, name, brand, price, badges, coupon, images, rating, options, reviews, currency, delivery, ships_to, condition, materials, weight_lb, breadcrumb, dimensions, list_price, promotions, description, availability, review_count, included_items, review_summary, shipping_price, feature_bullets, rating_breakdown, min_order_quantity, assembly_instructions.

### Do I need to be logged in to ashleyfurniture.com?

No. It only uses pages of ashleyfurniture.com that are reachable without signing in.

### Does it change anything on ashleyfurniture.com, or only read data?

It only reads. It looks things up on ashleyfurniture.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ashleyfurniture.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ashleyfurniture.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ashleyfurniture.com/get-product
