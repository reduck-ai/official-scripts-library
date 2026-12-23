# Get a Gumtree ad

Automatically get a Gumtree ad on gumtree.com. Read one ad of Gumtree UK from its link or its ad id: title, price in pounds, all pictures, the full description, the details Gumtree lists (condition, model, colour...), delivery line ("Delivery from £2.89") or collection, location, time since posting, the buyer protection fee, and the seller with their rating and count of reviews, how long they have posted and when they were last active. rating and review_count describe the seller, as an ad has no product reviews; they are null when no one rated the seller. An ad that no longer exists fails with cause "not_found".

- Site: gumtree.com
- Address: `reduck/gumtree.com/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gumtree.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gumtree.com/get-product
```

## Input

- `id` (string, optional): The ad id (the id of a search-products item), when the link is not known.
- `url` (string, optional): The ad's link, e.g. https://www.gumtree.com/p/iphone/iphone-14-pro-256gb/1805880065 (the url of a search-products item).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Price in pounds; null when the ad shows none.
- `images` (array, required)
- `rating` (number | null, required): The seller's average rating out of 5. Null when no one rated the seller.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line as Gumtree writes it ("Delivery from £2.89"). Null on a collection-only ad.
- `condition` (string | null, required)
- `availability` (string | null, required): The delivery line of the ad ("Delivery from £2.89"), else the tag of a collection-only ad ("Collection only").
- `review_count` (integer | null, required): The number of ratings of the seller. Null when there are none.
- `shipping_price` (number | null, required): Always null: Gumtree shows only a starting delivery price ("Delivery from"), which depends on the option the buyer picks; the line is in delivery.
- `posted` (string | null, optional)
- `seller` (object, optional)
- `category` (string | null, optional)
- `location` (string | null, optional)
- `attributes` (array, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `seller_type` (string | null, optional)
- `favourite_count` (integer | null, optional)
- `buyer_protection_fee` (string | null, optional)

## FAQ

### What does "Get a Gumtree ad" do?

Read one ad of Gumtree UK from its link or its ad id: title, price in pounds, all pictures, the full description, the details Gumtree lists (condition, model, colour...), delivery line ("Delivery from £2.89") or collection, location, time since posting, the buyer protection fee, and the seller with their rating and count of reviews, how long they have posted and when they were last active. rating and review_count describe the seller, as an ad has no product reviews; they are null when no one rated the seller. An ad that no longer exists fails with cause "not_found".

### How do I automatically get a Gumtree ad on gumtree.com?

Ask an AI agent connected to Reduck to run reduck/gumtree.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gumtree.com/get-product

### Is there a gumtree.com API to get a Gumtree ad?

You do not need one. "Get a Gumtree ad" drives the real gumtree.com pages in a browser, so it works whether or not gumtree.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, price, images, posted, rating, seller, category, currency, delivery, location, condition, attributes, price_text, description, seller_type, availability, review_count, shipping_price, favourite_count, buyer_protection_fee.

### Do I need to be logged in to gumtree.com?

No. It only uses pages of gumtree.com that are reachable without signing in.

### Does it change anything on gumtree.com, or only read data?

It only reads. It looks things up on gumtree.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gumtree.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gumtree.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gumtree.com/get-product
