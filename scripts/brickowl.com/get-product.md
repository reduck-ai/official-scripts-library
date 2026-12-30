# Get Brick Owl product

Automatically get Brick Owl product on brickowl.com. Read one item of the Brick Owl LEGO marketplace catalog (a set, part, minifigure, gear or instructions) from its catalog page URL, as Search Brick Owl catalog returns it. Returns its name, Brick Owl id, pictures, the catalog facts the page lists (set number, year, pieces, minifigures, wishlists), the "Available from" headline (how many are for sale and the lowest price), and the store offers listed on the page, each with its condition, description, quantity, price, price with shipping when the store states it, shipping, store name, store country and link. Prices are in the currency the site shows for the shopper's country. price is null when no store sells the item. A URL of an item that does not exist fails with a not_found error.

- Site: brickowl.com
- Address: `reduck/brickowl.com/get-product`
- Updated: 2026-12-28 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brickowl.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brickowl.com/get-product
```

## Input

- `url` (string, required): The item's catalog page URL, e.g. https://www.brickowl.com/catalog/lego-millennium-falcon-set-75257, or its path /catalog/....
- `country` (string, optional): The shopper's country, as an ISO code (GB), set as Brick Owl's Regional Settings picker does: the offers, their prices and their shipping are then those for that country. Without it, the site picks the country from the browser's address.

## Output

- `url` (string, required)
- `boid` (string | null, required)
- `name` (string, required)
- `price` (number | null, required): The lowest price of the "Available from" headline, as the page shows it. It can differ by some cents from the same offer in offers, and leaves out incomplete sets. Null when the page shows none.
- `coupon` (string | null, required): Always null: the page shows no coupon.
- `images` (array, required)
- `offers` (array, required): The store offers the page lists, in its order (price, lowest first): its first 40.
- `rating` (number | null, required): Always null: Brick Owl does not rate catalog items.
- `details` (array, required): The catalog facts of the page, as it lists them.
- `currency` (string | null, required)
- `delivery` (string | null, required): That offer's shipping line as the page writes it, null when none.
- `ships_to` (string | null, required): The country set with the country arg, as Brick Owl's Regional Settings picker names it ("United Kingdom"): offers, prices and shipping are for that country. Null without the arg: the site then picks the country from the browser's address.
- `condition` (string | null, required): The condition of the offer that the headline price matches, when one offer of the list has that price.
- `list_price` (number | null, required): Always null: the page shows no price before a discount, also for an offer that its store has on sale. List Brick Owl deals reads the stores' sales.
- `availability` (string | null, required): The headline's stock line, e.g. "23 Available". Null when the page shows none.
- `review_count` (integer | null, required): Always null.
- `shipping_price` (number | null, required): The shipping that offer's store states, null when it asks for a quote.

## FAQ

### What does "Get Brick Owl product" do?

Read one item of the Brick Owl LEGO marketplace catalog (a set, part, minifigure, gear or instructions) from its catalog page URL, as Search Brick Owl catalog returns it. Returns its name, Brick Owl id, pictures, the catalog facts the page lists (set number, year, pieces, minifigures, wishlists), the "Available from" headline (how many are for sale and the lowest price), and the store offers listed on the page, each with its condition, description, quantity, price, price with shipping when the store states it, shipping, store name, store country and link. Prices are in the currency the site shows for the shopper's country. price is null when no store sells the item. A URL of an item that does not exist fails with a not_found error.

### How do I automatically get Brick Owl product on brickowl.com?

Ask an AI agent connected to Reduck to run reduck/brickowl.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brickowl.com/get-product

### Is there a brickowl.com API to get Brick Owl product?

You do not need one. "Get Brick Owl product" drives the real brickowl.com pages in a browser, so it works whether or not brickowl.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country.

### What does it return?

It returns url, boid, name, price, coupon, images, offers, rating, details, currency, delivery, ships_to, condition, list_price, availability, review_count, shipping_price.

### Do I need to be logged in to brickowl.com?

No. It only uses pages of brickowl.com that are reachable without signing in.

### Does it change anything on brickowl.com, or only read data?

It only reads. It looks things up on brickowl.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brickowl.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brickowl.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brickowl.com/get-product
