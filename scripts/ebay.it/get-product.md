# Get eBay.it product

Automatically get eBay.it product on ebay.it. Reads one ebay.it listing from its item id or link, as search-products returns them. It returns the title, the price in euros, the struck-through price and the coupon price, Buy It Now, best offer and auction details, the condition as eBay writes it with its definition, the seller (name, private or professional, feedback, detailed ratings, legal information), the item specifics with brand, MPN and EAN, the stock or delivery line as availability, the shipping price and delivery line to Italy, import charges, returns, the variations with the price of each variant, eBay's status message (for example when the listing ended), the rating with its review count, and every picture. When the seller lists in another currency, price is eBay's approximate euro amount, priceApproximate is true, and sellerPrice gives the seller's own price and currency. An id with no listing fails with an error that says so. Texts are in Italian.

- Site: ebay.it
- Address: `reduck/ebay.it/get-product`
- Updated: 2026-12-21 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.it/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.it/get-product
```

## Input

- `product` (string, required): eBay item id (for example 235224558293) or listing link (https://www.ebay.it/itm/...), as search-products returns it.
- `country` (string, optional): A country code (DE) to deliver to, for delivery to another country than Italy, among the countries of eBay's ship-to picker. Omit for the place eBay picks for the browser.
- `zipCode` (string, optional): A postcode to deliver to, in Italy unless country names another country (20121), set as eBay's ship-to picker sets it. Omit for the place eBay picks for the browser.

## Output

- `url` (string, required): The listing's page, https://www.ebay.it/itm/<item id>.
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
- `buyItNow` (boolean, optional): True when the listing can be bought at once (Compralo Subito).
- `currency` (string | null, optional): The code of the price's currency, EUR on ebay.it.
- `delivery` (string | null, optional): The shipping line and the delivery estimate as written. Null when the page shows none.
- `location` (string | null, optional): Where the item is, as written, for example Rimini, Italia.
- `shipping` (object, optional): Delivery to the place of ships_to as the page shows it.
- `ships_to` (string | null, optional): The place eBay's header names for delivery, as written: a postcode in Italy (20121), or the country and postcode (Germania, 10115). Every field is as the page shows it for that place. Null when the header names none.
- `variants` (array, optional)
- `bestOffer` (boolean, optional): True when the seller accepts price offers (Proposta d'acquisto).
- `condition` (string | null, optional): The condition as eBay writes it, for example Nuovo, Usato, Ricondizionato - Ottimo.
- `listPrice` (number | null, optional): The struck-through price when eBay shows one.
- `priceText` (string | null, optional): The price as written, for example EUR 689,99.
- `specifics` (array, optional): The item specifics in page order (Marca, Modello, EAN...).
- `breadcrumb` (array, optional): eBay's category path of the listing, top category first.
- `variations` (array, optional)
- `sellerPrice` (object | null, optional)
- `availability` (string | null, optional): What the page says about stock, as written: its quantity line (2 disponibili, Ultimo disponibile), else its status message (for example that the listing has ended), else its delivery estimate.
- `quantitySold` (integer | null, optional)
- `quantityText` (string | null, optional): The stock line as written, with the count sold when shown.
- `review_count` (integer | null, optional): How many ratings the rating averages. Null when nobody rated the product.
- `statusMessage` (string | null, optional): eBay's notice on the listing, as written, for example that the listing has ended.
- `descriptionUrl` (string | null, optional)
- `shipping_price` (number | null, optional): What delivery to the place of ships_to adds to the price, in euros, 0 when it is free. Null when the page shows no delivery or no price for it.
- `priceApproximate` (boolean, optional)
- `quantityAvailable` (integer | null, optional): The number available when the page gives an exact number.
- `offer_availability` (string | null, optional): The availability code of the listing's offer data (schema.org), for example InStock.
- `requestedProductId` (string, optional): The item id that was asked for. It differs from productId only when eBay sent the link to another listing.
- `conditionDescription` (string | null, optional): The condition entry of the item specifics in full, with the seller's notes when given.

## FAQ

### What does "Get eBay.it product" do?

Reads one ebay.it listing from its item id or link, as search-products returns them. It returns the title, the price in euros, the struck-through price and the coupon price, Buy It Now, best offer and auction details, the condition as eBay writes it with its definition, the seller (name, private or professional, feedback, detailed ratings, legal information), the item specifics with brand, MPN and EAN, the stock or delivery line as availability, the shipping price and delivery line to Italy, import charges, returns, the variations with the price of each variant, eBay's status message (for example when the listing ended), the rating with its review count, and every picture. When the seller lists in another currency, price is eBay's approximate euro amount, priceApproximate is true, and sellerPrice gives the seller's own price and currency. An id with no listing fails with an error that says so. Texts are in Italian.

### How do I automatically get eBay.it product on ebay.it?

Ask an AI agent connected to Reduck to run reduck/ebay.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.it/get-product

### Is there a ebay.it API to get eBay.it product?

You do not need one. "Get eBay.it product" drives the real ebay.it pages in a browser, so it works whether or not ebay.it offers an API for this.

### What information do I need to provide?

Required: product. Optional: country, zipCode.

### What does it return?

It returns mpn, url, epid, gtin, name, brand, price, badges, coupon, images, rating, seller, auction, returns, signals, vatNote, buyItNow, currency, delivery, location, shipping, ships_to, variants, bestOffer, condition, listPrice, priceText, productId, specifics, breadcrumb, variations, sellerPrice, availability, quantitySold, quantityText, review_count, statusMessage, descriptionUrl, shipping_price, priceApproximate, quantityAvailable, offer_availability, requestedProductId, conditionDescription.

### Do I need to be logged in to ebay.it?

No. It only uses pages of ebay.it that are reachable without signing in.

### Does it change anything on ebay.it, or only read data?

It only reads. It looks things up on ebay.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.it/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.it/get-product
