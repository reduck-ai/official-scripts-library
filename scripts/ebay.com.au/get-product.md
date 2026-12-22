# Get eBay Australia product

Automatically get eBay Australia product on ebay.com.au. Reads one ebay.com.au listing from its item id or link, as list_deals and search-products return them. It returns the title, eBay's program mark, the price in Australian dollars, the struck-through list price and the coupon price, Buy It Now, best offer and auction details, the condition as eBay writes it, the stock line or delivery estimate as availability, the postage price and delivery line to the Australian address eBay picks, the item's location, returns, the seller with feedback score and positive percentage, the item specifics with brand, MPN and GTIN, the variations with the price and stock of each variant, the catalog product's rating and review count when eBay shows them, and every picture. An id with no listing fails with an error that says so. When eBay refuses the browser, the run fails with cause blocked.

- Site: ebay.com.au
- Address: `reduck/ebay.com.au/get-product`
- Updated: 2026-12-19 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.com.au/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.com.au/get-product
```

## Input

- `product` (string, required): eBay item id (for example 366858504261) or listing link (https://www.ebay.com.au/itm/...), as search-products and list_deals return it.

## Output

- `url` (string, required): https://www.ebay.com.au/itm/<item id>.
- `name` (string | null, required)
- `price` (number | null, required): The price to pay as shown: the Buy It Now price, else the current bid of an auction; on a listing with variations, the variant eBay selects first.
- `images` (array, required)
- `rating` (number | null, required): The catalog product's average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required): The code of the price's currency, from the listing's data (AUD).
- `delivery` (string | null, required): The postage line and the delivery estimate as shown, for example Free Australia Post Flat Rate Box/Satchel (Small). Estimated between Wed, 30 Dec and Wed, 6 Jan.
- `variants` (array, required)
- `condition` (string | null, required)
- `productId` (string, required): eBay item id.
- `specifics` (array, required)
- `availability` (string | null, required): The quantity line (3 available, Last one), else the status message, else the delivery estimate. Never a button's words.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Postage in Australian dollars, 0 when free. Null when the page shows none.
- `mpn` (string | null, optional)
- `epid` (string | null, optional)
- `gtin` (string | null, optional)
- `badge` (string | null, optional): The eBay program mark above the title, as written.
- `brand` (string | null, optional)
- `seller` (object, optional)
- `auction` (object | null, optional)
- `returns` (string | null, optional)
- `signals` (array, optional)
- `location` (string | null, optional)
- `shipping` (object, optional)
- `bestOffer` (boolean, optional)
- `listPrice` (number | null, optional): The struck-through price when the page shows one.
- `couponText` (string | null, optional)
- `variations` (array, optional)
- `couponPrice` (number | null, optional): The price with the seller's coupon code, when the page shows one.
- `description` (string | null, optional)
- `quantitySold` (integer | null, optional)
- `offer_condition` (string | null, optional)
- `quantityAvailable` (integer | null, optional)
- `offer_availability` (string | null, optional)

## FAQ

### What does "Get eBay Australia product" do?

Reads one ebay.com.au listing from its item id or link, as list_deals and search-products return them. It returns the title, eBay's program mark, the price in Australian dollars, the struck-through list price and the coupon price, Buy It Now, best offer and auction details, the condition as eBay writes it, the stock line or delivery estimate as availability, the postage price and delivery line to the Australian address eBay picks, the item's location, returns, the seller with feedback score and positive percentage, the item specifics with brand, MPN and GTIN, the variations with the price and stock of each variant, the catalog product's rating and review count when eBay shows them, and every picture. An id with no listing fails with an error that says so. When eBay refuses the browser, the run fails with cause blocked.

### How do I automatically get eBay Australia product on ebay.com.au?

Ask an AI agent connected to Reduck to run reduck/ebay.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.com.au/get-product

### Is there a ebay.com.au API to get eBay Australia product?

You do not need one. "Get eBay Australia product" drives the real ebay.com.au pages in a browser, so it works whether or not ebay.com.au offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns mpn, url, epid, gtin, name, badge, brand, price, images, rating, seller, auction, returns, signals, currency, delivery, location, shipping, variants, bestOffer, condition, listPrice, productId, specifics, couponText, variations, couponPrice, description, availability, quantitySold, review_count, shipping_price, offer_condition, quantityAvailable, offer_availability.

### Do I need to be logged in to ebay.com.au?

No. It only uses pages of ebay.com.au that are reachable without signing in.

### Does it change anything on ebay.com.au, or only read data?

It only reads. It looks things up on ebay.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.com.au/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.com.au/get-product
