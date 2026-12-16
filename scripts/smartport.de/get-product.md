# Get a smartport.de product

Automatically get a smartport.de product on smartport.de. Reads one product of the German smartport store (smartport.de opens it at smartport.com/en-de) from its link: name, heading, brand, description, pictures, SKU and EAN, and the selected offer (the ?variant= of the link, else the offer the page shows) with its price, price before a discount (RRP), availability, condition, seller and delivery time, plus every offer of the product (storage, colour, condition, seller, price, RRP, can be bought). Prices are in EUR. The page shows the rating of the shop, not of the product, so rating is null and reviews is empty.

- Site: smartport.de
- Address: `reduck/smartport.de/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/smartport.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/smartport.de/get-product
```

## Input

- `url` (string, required): The link of a product of the German smartport store, as search-products and list_deals return it (https://smartport.com/en-de/products/...); a link with ?variant= selects that offer. A smartport.de link or a link of another smartport store is read in the German store.

## Output

- `url` (string, required)
- `name` (string, required)
- `offers` (array, required): Every offer of the product the store lists: each storage, colour, condition and seller, with its price and whether it can be bought now.
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price of the selected offer.
- `title` (string | null, optional): The heading of the page, with the options and the condition of the selected offer.
- `gtin13` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional): The product's own rating. Null: the page shows only the rating of the shop, not of the product.
- `seller` (string | null, optional)
- `reviews` (array, optional): The product reviews the page shows: none on this site.
- `currency` (string, optional)
- `condition` (string | null, optional)
- `product_id` (string | null, optional)
- `description` (string | null, optional): The description of the product, as plain text.
- `availability` (string | null, optional): The schema.org availability of the selected offer, such as InStock.
- `review_count` (integer | null, optional)
- `delivery_time` (string | null, optional)
- `selected_variant_id` (string | null, optional)
- `price_before_discount` (number | null, optional): The struck-through price (RRP) of the selected offer, null when none.

## FAQ

### What does "Get a smartport.de product" do?

Reads one product of the German smartport store (smartport.de opens it at smartport.com/en-de) from its link: name, heading, brand, description, pictures, SKU and EAN, and the selected offer (the ?variant= of the link, else the offer the page shows) with its price, price before a discount (RRP), availability, condition, seller and delivery time, plus every offer of the product (storage, colour, condition, seller, price, RRP, can be bought). Prices are in EUR. The page shows the rating of the shop, not of the product, so rating is null and reviews is empty.

### How do I automatically get a smartport.de product on smartport.de?

Ask an AI agent connected to Reduck to run reduck/smartport.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smartport.de/get-product

### Is there a smartport.de API to get a smartport.de product?

You do not need one. "Get a smartport.de product" drives the real smartport.de pages in a browser, so it works whether or not smartport.de offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, brand, price, title, gtin13, images, offers, rating, seller, reviews, currency, condition, product_id, description, availability, review_count, delivery_time, selected_variant_id, price_before_discount.

### Do I need to be logged in to smartport.de?

No. It only uses pages of smartport.de that are reachable without signing in.

### Does it change anything on smartport.de, or only read data?

It only reads. It looks things up on smartport.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/smartport.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smartport.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/smartport.de/get-product
