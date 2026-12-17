# Get eBay product

Automatically get eBay product on ebay.com. Get one eBay listing: title, price, condition, brand, images, seller feedback and variations.

- Site: ebay.com
- Address: `reduck/ebay.com/get-product`
- Updated: 2026-12-16 (v11)
- Author: Reduck AI (reduck)

## About

Give it the item id or link. When the listing is tied to a catalog product, you also get its rating and its id, for the get-product-offers script. An id that does not exist gives a clear error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.com/get-product
```

## Input

- `product` (string, required): eBay item id (e.g. 366835648867) or listing link (https://www.ebay.com/itm/...), as search-products returns it.

## Output

- `url` (string, required): The listing's page, https://www.ebay.com/itm/<item id>.
- `name` (string | null, required): The listing's title as the page writes it.
- `price` (number | null, required): The Buy It Now price as shown. On a listing with variations, the price of the variant eBay selects first: each variant's own price is in variants.
- `images` (array, required): Every picture of the listing's gallery, full size, main picture first.
- `rating` (number | null, required): The catalog product's average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required): The code of the price's currency (USD on ebay.com), from the listing's data.
- `shipping` (object, required)
- `variants` (array, required): Every variant of a multi-variation listing, one value per menu, with its own price and stock; empty otherwise.
- `condition` (string | null, required): The condition the page shows, for example New, Open box, Pre-Owned. Null when it shows none.
- `productId` (string, required): eBay item id.
- `specifics` (array, required): The item specifics in page order, for example Brand, MPN, UPC, Model, Seller Notes.
- `availability` (string | null, required): What the page shows about stock, in its words: the quantity line (3 available, Last one, Out of Stock), else the listing's status message (This listing sold on ...), else its delivery estimate (as in shipping.delivery). Null when it shows none of these. Never a buy button's words.
- `review_count` (integer | null, required): The count of ratings that rating averages. Null when nobody rated the product.
- `mpn` (string | null, optional): The MPN of the item specifics, as the seller wrote it (it can name several).
- `epid` (string | null, optional): eBay catalog product id when the listing is tied to one; pass it to get-product-offers.
- `gtin` (string | null, optional): The UPC, EAN or ISBN of the item specifics.
- `brand` (string | null, optional)
- `coupon` (object | null, optional): The seller's coupon shown with the price. Null when there is none.
- `seller` (object, optional)
- `auction` (object | null, optional): The auction of a listing sold by bids. Null for a listing with only Buy It Now; price is then the Buy It Now price, when the auction has one.
- `returns` (string | null, optional): The return policy as shown, for example 30 days returns. Seller pays for return shipping.
- `signals` (array, optional): The notes eBay shows under the buy buttons, as shown, for example 476 people are watching this.
- `location` (string | null, optional): Where the item ships from, for example Rogers, Arkansas, United States.
- `bestOffer` (boolean, optional): True when the seller accepts offers (or Best Offer).
- `listPrice` (number | null, optional): Struck-through price when eBay shows one.
- `variations` (array, optional): Option menus of a multi-variation listing (size, color...), each with its values; empty otherwise.
- `description` (string | null, optional): Short description from the listing's data, when present.
- `quantitySold` (integer | null, optional)
- `offer_condition` (string | null, optional): The condition code of the listing's offer data (schema.org), for example UsedCondition.
- `quantityAvailable` (integer | null, optional): Quantity available as shown. Null when eBay does not show a number, for example More than 10 available.
- `offer_availability` (string | null, optional): The availability code of the listing's offer data (schema.org), for example InStock, OutOfStock.

## FAQ

### What does "Get eBay product" do?

Fetch one eBay (ebay.com) listing from its item id or link: name, price, currency, availability in the page's words (its quantity line, its status message, or its delivery estimate), condition as the page shows it, brand, images, rating and review count of the catalog product when eBay shows them, the seller with feedback score and positive percentage, the variations of a multi-variation listing, and the catalog product id (epid) to pass to get-product-offers when the listing is tied to one. An id that does not exist or a link that is not a listing fails with an error that says so. No sign-in needed.

### How do I automatically get eBay product on ebay.com?

Ask an AI agent connected to Reduck to run reduck/ebay.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.com/get-product

### Is there a ebay.com API to get eBay product?

You do not need one. "Get eBay product" drives the real ebay.com pages in a browser, so it works whether or not ebay.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns mpn, url, epid, gtin, name, brand, price, coupon, images, rating, seller, auction, returns, signals, currency, location, shipping, variants, bestOffer, condition, listPrice, productId, specifics, variations, description, availability, quantitySold, review_count, offer_condition, quantityAvailable, offer_availability.

### Do I need to be logged in to ebay.com?

No. It only uses pages of ebay.com that are reachable without signing in.

### Does it change anything on ebay.com, or only read data?

It only reads. It looks things up on ebay.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.com/get-product
