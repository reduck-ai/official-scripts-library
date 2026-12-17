# Get eBay.fr product

Automatically get eBay.fr product on ebay.fr. Reads one ebay.fr listing from its item id or link, as search-products returns them. It returns the title, the price in euros, the struck-through price and the coupon price, Buy It Now, best offer and auction details, the condition as eBay writes it with its definition, the seller (name, private or professional, feedback, detailed ratings, legal information), the item specifics with brand, MPN and EAN, the stock or delivery line as availability, the shipping price and delivery line to France, import charges, returns, the variations with the price of each variant, eBay's status message (for example when the listing ended), the rating with its review count, and every picture. When the seller lists in another currency, price is eBay's approximate euro amount, priceApproximate is true, and sellerPrice gives the seller's own price and currency. An id with no listing fails with an error that says so. Texts are in French. Run it on a cloud browser with country FR, or on a paired device.

- Site: ebay.fr
- Address: `reduck/ebay.fr/get-product`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.fr/get-product
```

## Input

- `product` (string, required): eBay item id (for example 336944880199) or listing link (https://www.ebay.fr/itm/...), as search-products returns it.

## Output

- `url` (string, required): The listing's page, https://www.ebay.fr/itm/<item id>.
- `name` (string | null, required): The listing's title as the page writes it.
- `productId` (string, required): eBay item id of the listing the page shows, the id search-products returns.
- `mpn` (string | null, optional)
- `epid` (string | null, optional): eBay catalog product id when the listing is tied to one.
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price to pay: the Buy It Now price, or the current bid of an auction. On a listing with variations, the price of the variant eBay shows first. For a seller who lists in another currency, the euro amount eBay shows next to it (priceApproximate is then true).
- `badges` (array, optional)
- `coupon` (object | null, optional)
- `images` (array, optional): Every picture of the listing's gallery, full size, main picture first.
- `rating` (number | null, optional): Product rating out of 5 when eBay shows one.
- `seller` (object, optional)
- `auction` (object | null, optional)
- `returns` (string | null, optional): The return policy as written.
- `signals` (array, optional): The notes under the buy buttons, as written.
- `vatNote` (string | null, optional): The note under the price, as written. Null when the page shows none.
- `buyItNow` (boolean, optional): True when the listing can be bought at once (Achat immédiat).
- `currency` (string | null, optional): The code of the price's currency, EUR on ebay.fr.
- `delivery` (string | null, optional): The shipping line and the delivery estimate as written. Null when the page shows none.
- `location` (string | null, optional): Where the item is, as written.
- `shipping` (object, optional): Delivery to France as the page shows it, to the postcode eBay picks for the browser.
- `variants` (array, optional)
- `bestOffer` (boolean, optional): True when the seller accepts price offers (Faire une offre).
- `condition` (string | null, optional): The condition as eBay writes it, for example Neuf, Occasion.
- `listPrice` (number | null, optional): The struck-through price when eBay shows one.
- `priceText` (string | null, optional): The price as written, for example 16,15 EUR.
- `specifics` (array, optional): The item specifics in page order (Marque, Modèle, EAN...).
- `breadcrumb` (array, optional): eBay's category path of the listing, top category first.
- `variations` (array, optional)
- `sellerPrice` (object | null, optional)
- `availability` (string | null, optional): What the page says about stock, as written: its quantity line, else its status message (for example that the listing has ended), else its delivery estimate.
- `quantitySold` (integer | null, optional)
- `quantityText` (string | null, optional): The stock line as written, with the count sold when shown.
- `review_count` (integer | null, optional): How many ratings the rating averages. Null when nobody rated the product.
- `statusMessage` (string | null, optional): eBay's notice on the listing, as written, for example that the listing has ended.
- `descriptionUrl` (string | null, optional)
- `shipping_price` (number | null, optional): What delivery to France adds to the price, in euros, 0 when it is free. Null when the page shows no delivery or no price for it.
- `priceApproximate` (boolean, optional)
- `quantityAvailable` (integer | null, optional): The number available when the page gives an exact number.
- `offer_availability` (string | null, optional): The availability code of the listing's offer data (schema.org), for example InStock.
- `requestedProductId` (string, optional): The item id that was asked for. It differs from productId only when eBay sent the link to another listing.
- `conditionDescription` (string | null, optional): The condition entry of the item specifics in full, with the seller's notes when given.

## FAQ

### What does "Get eBay.fr product" do?

Reads one ebay.fr listing from its item id or link, as search-products returns them. It returns the title, the price in euros, the struck-through price and the coupon price, Buy It Now, best offer and auction details, the condition as eBay writes it with its definition, the seller (name, private or professional, feedback, detailed ratings, legal information), the item specifics with brand, MPN and EAN, the stock or delivery line as availability, the shipping price and delivery line to France, import charges, returns, the variations with the price of each variant, eBay's status message (for example when the listing ended), the rating with its review count, and every picture. When the seller lists in another currency, price is eBay's approximate euro amount, priceApproximate is true, and sellerPrice gives the seller's own price and currency. An id with no listing fails with an error that says so. Texts are in French. Run it on a cloud browser with country FR, or on a paired device.

### How do I automatically get eBay.fr product on ebay.fr?

Ask an AI agent connected to Reduck to run reduck/ebay.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.fr/get-product

### Is there a ebay.fr API to get eBay.fr product?

You do not need one. "Get eBay.fr product" drives the real ebay.fr pages in a browser, so it works whether or not ebay.fr offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns mpn, url, epid, gtin, name, brand, price, badges, coupon, images, rating, seller, auction, returns, signals, vatNote, buyItNow, currency, delivery, location, shipping, variants, bestOffer, condition, listPrice, priceText, productId, specifics, breadcrumb, variations, sellerPrice, availability, quantitySold, quantityText, review_count, statusMessage, descriptionUrl, shipping_price, priceApproximate, quantityAvailable, offer_availability, requestedProductId, conditionDescription.

### Do I need to be logged in to ebay.fr?

No. It only uses pages of ebay.fr that are reachable without signing in.

### Does it change anything on ebay.fr, or only read data?

It only reads. It looks things up on ebay.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.fr/get-product
