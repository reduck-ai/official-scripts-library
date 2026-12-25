# Get a Flying Tiger product

Automatically get a Flying Tiger product on flyingtiger.com. Get a Flying Tiger Copenhagen product with price, stock, images and variants.

- Site: flyingtiger.com
- Address: `reduck/flyingtiger.com/get-product`
- Updated: 2026-12-24 (v4)
- Author: Reduck AI (reduck)

## About

Give it the product's handle or page link. Each variant has its id for add_to_cart, SKU, price and stock. Flying Tiger sells every product itself. An unknown product gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/flyingtiger.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/get-product
```

## Input

- `product` (string, required): The product handle (from search-products) or the link of its page on flyingtiger.com. A link of a country's store (flyingtiger.com/it-it/products/…) is read in that store.
- `country` (string, optional): The country to deliver to, as a two-letter code (IT, DE, GB): the name, price, currency and delivery are those of its store. One of AT, BE, CZ, DE, DK, EE, ES, FI, FR, GB, GR, HU, IE, IT, LT, LV, NL, NO, PL, PT, SE, SK. Omit for the store the link names, else the site's default store, in English and in euros for Ireland.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `handle` (string, required)
- `in_stock` (boolean, required): Whether at least one variant is in stock online.
- `variants` (array, required): The variants the site sells the product in.
- `tags` (array, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The current price, in the currency below.
- `images` (array, optional)
- `rating` (number | null, optional): Null: the site shows no ratings.
- `seller` (string | null, optional): The seller the site names: Flying Tiger itself.
- `details` (array, optional): The product information the page lists, in its words, such as the item number, the size, or whether it is dishwasher safe.
- `category` (string | null, optional): The product type the site gives.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The delivery details of the page, in its words: the cost, the basket that makes it free, and the time.
- `ships_to` (string | null, optional): The country the store delivers to, as the site's country picker names it.
- `condition` (string | null, optional): Null: the page states no condition.
- `list_price` (number | null, optional): The regular price, in the currency above. The same as price when the product is not reduced.
- `description` (string | null, optional): The description as the site writes it, in HTML.
- `availability` (string | null, optional): The page's sold-out label when the product is sold out online, else its delivery time, in the page's words.
- `review_count` (integer | null, optional): Null: the site shows no reviews.
- `shipping_price` (number | null, optional): The delivery price the page gives ("Delivery from €6"), in the currency above. The basket that makes it free is in delivery.

## FAQ

### What does "Get a Flying Tiger product" do?

Get one Flying Tiger Copenhagen (flyingtiger.com) product from its handle or its page link: name, link, brand, category, description, product details, price and regular price, currency, availability, delivery price and delivery details, the country it ships to, the seller, tags, images, and its variants with their ids for add_to_cart, SKU, price and stock. Optional: the country to deliver to, for the language, prices and delivery of its store; without it, the store the link names, else the site's default store, in English and in euros for Ireland. Flying Tiger sells every product itself and shows no ratings. An unknown handle, or a link that is not a product page, gives an error that says so.

### How do I automatically get a Flying Tiger product on flyingtiger.com?

Ask an AI agent connected to Reduck to run reduck/flyingtiger.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/get-product

### Is there a flyingtiger.com API to get a Flying Tiger product?

You do not need one. "Get a Flying Tiger product" drives the real flyingtiger.com pages in a browser, so it works whether or not flyingtiger.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country.

### What does it return?

It returns id, url, name, tags, brand, price, handle, images, rating, seller, details, category, currency, delivery, in_stock, ships_to, variants, condition, list_price, description, availability, review_count, shipping_price.

### Do I need to be logged in to flyingtiger.com?

No. It only uses pages of flyingtiger.com that are reachable without signing in.

### Does it change anything on flyingtiger.com, or only read data?

It only reads. It looks things up on flyingtiger.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/flyingtiger.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flyingtiger.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/flyingtiger.com/get-product
