# Get eBay UK product

Automatically get eBay UK product on ebay.co.uk. Reads one ebay.co.uk listing from its item id or link, as search-products returns them, for the place to deliver to (a postcode, a country) as eBay's delivery picker takes it. It returns the title, eBay's program mark (for example Refurbished on eBay), the price in pounds, the struck-through price and the coupon price, Buy It Now, best offer and auction details, the condition as eBay writes it, the stock line or delivery estimate as availability, the postage price and delivery line, the place they are for in ships_to (without a place, the one eBay picks), the item's location, returns, the seller with feedback score and positive percentage, the item specifics with brand, MPN and EAN, the variations with the price and stock of each variant, the catalog product's rating and review count when eBay shows them, and every picture. An id with no listing fails with an error that says so. When eBay refuses the browser, the run fails with cause blocked.

- Site: ebay.co.uk
- Address: `reduck/ebay.co.uk/get-product`
- Updated: 2026-12-20 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.co.uk/get-product
```

## Input

- `product` (string, required): eBay item id (for example 407051948935) or listing link (https://www.ebay.co.uk/itm/...), as search-products and list_deals return it.
- `country` (string, optional): The ISO code of the country to deliver to (for example NL), among the countries of eBay's delivery picker. Omit for the United Kingdom, or the place eBay picks.
- `zipCode` (string, optional): The postcode to price delivery to, for example SW1A 1AA (a UK postcode, or one of the country given in country). Omit for the place eBay picks.

## Output

- `url` (string, required): https://www.ebay.co.uk/itm/<item id>.
- `name` (string | null, required)
- `price` (number | null, required): The price to pay as shown: the Buy It Now price, else the current bid of an auction; on a listing with variations, the variant eBay selects first.
- `images` (array, required)
- `rating` (number | null, required): The catalog product's average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required): The code of the price's currency, from the listing's data (GBP).
- `delivery` (string | null, required): The postage line and the delivery estimate as shown, for example Free Royal Mail Tracked 48. Estimated between Mon, 21 Dec and Sat, 26 Dec.
- `ships_to` (string | null, required): The place the postage line names, as written: the postcode the estimate is for (M1 1AE), or the country it may not post to (Netherlands). Null when it names none.
- `variants` (array, required)
- `condition` (string | null, required)
- `productId` (string, required): eBay item id.
- `specifics` (array, required)
- `availability` (string | null, required): The quantity line (3 available, Last one), else the status message, else the delivery estimate. Never a button's words.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Postage in pounds as the postage line shows it, 0 when free. Null when the line shows no price, as when eBay may not post to the place.
- `mpn` (string | null, optional)
- `epid` (string | null, optional)
- `gtin` (string | null, optional)
- `badge` (string | null, optional): The eBay program mark above the title, as written, for example Refurbished on eBay.
- `brand` (string | null, optional)
- `seller` (object, optional)
- `auction` (object | null, optional)
- `returns` (string | null, optional)
- `signals` (array, optional)
- `location` (string | null, optional)
- `shipping` (object, optional)
- `bestOffer` (boolean, optional)
- `listPrice` (number | null, optional): The struck-through price when the page shows one.
- `couponText` (string | null, optional): The coupon line as written, for example £350.99 with coupon code.
- `variations` (array, optional)
- `couponPrice` (number | null, optional): The price with the seller's coupon code, when the page shows one.
- `description` (string | null, optional)
- `quantitySold` (integer | null, optional)
- `offer_condition` (string | null, optional)
- `quantityAvailable` (integer | null, optional)
- `offer_availability` (string | null, optional)

## FAQ

### What does "Get eBay UK product" do?

Reads one ebay.co.uk listing from its item id or link, as search-products returns them, for the place to deliver to (a postcode, a country) as eBay's delivery picker takes it. It returns the title, eBay's program mark (for example Refurbished on eBay), the price in pounds, the struck-through price and the coupon price, Buy It Now, best offer and auction details, the condition as eBay writes it, the stock line or delivery estimate as availability, the postage price and delivery line, the place they are for in ships_to (without a place, the one eBay picks), the item's location, returns, the seller with feedback score and positive percentage, the item specifics with brand, MPN and EAN, the variations with the price and stock of each variant, the catalog product's rating and review count when eBay shows them, and every picture. An id with no listing fails with an error that says so. When eBay refuses the browser, the run fails with cause blocked.

### How do I automatically get eBay UK product on ebay.co.uk?

Ask an AI agent connected to Reduck to run reduck/ebay.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.co.uk/get-product

### Is there a ebay.co.uk API to get eBay UK product?

You do not need one. "Get eBay UK product" drives the real ebay.co.uk pages in a browser, so it works whether or not ebay.co.uk offers an API for this.

### What information do I need to provide?

Required: product. Optional: country, zipCode.

### What does it return?

It returns mpn, url, epid, gtin, name, badge, brand, price, images, rating, seller, auction, returns, signals, currency, delivery, location, shipping, ships_to, variants, bestOffer, condition, listPrice, productId, specifics, couponText, variations, couponPrice, description, availability, quantitySold, review_count, shipping_price, offer_condition, quantityAvailable, offer_availability.

### Do I need to be logged in to ebay.co.uk?

No. It only uses pages of ebay.co.uk that are reachable without signing in.

### Does it change anything on ebay.co.uk, or only read data?

It only reads. It looks things up on ebay.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.co.uk/get-product
