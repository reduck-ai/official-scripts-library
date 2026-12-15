# Get eBay.de product

Automatically get eBay.de product on ebay.de. Reads one ebay.de listing from its item id or link, as search-products returns them. It returns the title, the price in euros with the VAT note, the struck-through price and the coupon price, Buy It Now, best offer and auction details, the condition as eBay writes it with eBay's definition, the seller (name, private or commercial, feedback, detailed ratings, legal information), the item specifics with brand, MPN and EAN, the stock or delivery line as availability, the shipping price and delivery line to Germany, import charges, returns, the variations with the price of each variant, eBay's status message (for example when the listing ended), the rating with its review count, and every picture. When the seller lists in another currency, price is eBay's approximate euro amount, priceApproximate is true, and sellerPrice gives the seller's own price and currency. An id with no listing fails with an error that says so. Run it on a cloud browser with country DE, or on a paired device. eBay refuses many cloud browsers: when a run fails because eBay refused the browser, run it again on a new browser.

- Site: ebay.de
- Address: `reduck/ebay.de/get-product`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.de/get-product
```

## Input

- `product` (string, required): eBay item id (for example 366863492407) or listing link (https://www.ebay.de/itm/...), as search-products returns it.

## Output

- `url` (string, required): The listing's page, https://www.ebay.de/itm/<item id>.
- `name` (string | null, required): The listing's title as the page writes it.
- `productId` (string, required): eBay item id of the listing the page shows, the id search-products returns.
- `mpn` (string | null, optional): The manufacturer part number of the item specifics, as written.
- `epid` (string | null, optional): eBay catalog product id when the listing is tied to one.
- `gtin` (string | null, optional): The EAN, UPC or ISBN of the listing.
- `brand` (string | null, optional)
- `price` (number | null, optional): The price to pay in currency: the Buy It Now price, or the current bid of an auction. On a listing with variations, the price of the variant eBay shows first (each variant's own price is in variants). For a seller who lists in another currency, the euro amount eBay shows next to it (priceApproximate is then true).
- `badges` (array, optional): Badges shown above the title, as written, for example eBay Top-Service.
- `coupon` (object | null, optional): The price with the seller's coupon, when the page shows it. Null otherwise.
- `images` (array, optional): Every picture of the listing's gallery, full size, main picture first.
- `rating` (number | null, optional): Product rating out of 5 when eBay shows one.
- `seller` (object, optional)
- `auction` (object | null, optional): The auction of a listing sold by bids. Null for a listing with no bidding.
- `returns` (string | null, optional): The return policy as written, for example 30 Tage Rückgabe. Käufer zahlt Rückversand.
- `signals` (array, optional): The notes under the buy buttons, as written, for example how many people watch the item or that returns are accepted.
- `vatNote` (string | null, optional): The VAT note under the price, as written (inkl. MwSt.). Null when the page shows none, as for most private sellers.
- `buyItNow` (boolean, optional): True when the listing can be bought at once (Sofort-Kaufen).
- `currency` (string | null, optional): The code of the price's currency, EUR on ebay.de.
- `delivery` (string | null, optional): The shipping line and the delivery estimate as written, for example EUR 6,90 · 1-2 Tage Lieferung · Lieferung zwischen Thu, 10. Dec und Fri, 11. Dec nach 12051. Null when the page shows none.
- `location` (string | null, optional): Where the item is, as written, for example Nordhorn, Deutschland.
- `shipping` (object, optional): Delivery to Germany as the page shows it, to the postcode eBay picks for the browser from its address.
- `variants` (array, optional): Every variant of a listing with variations, with its own price in euros and whether it is sold out; empty otherwise.
- `bestOffer` (boolean, optional): True when the seller accepts price offers (Preisvorschlag).
- `condition` (string | null, optional): The condition as eBay writes it, for example Neu, Neu: Sonstige, Gebraucht, Sehr gut - Refurbished.
- `listPrice` (number | null, optional): The struck-through price when eBay shows one.
- `priceText` (string | null, optional): The price as written, for example EUR 74,99 or Ca. EUR 83,26.
- `specifics` (array, optional): The item specifics in page order, with names and values as the seller wrote them (Marke, Modell, Herstellernummer, EAN...).
- `breadcrumb` (array, optional): eBay's category path of the listing, top category first.
- `variations` (array, optional): Option menus of a listing with variations (Farbe, Größe...), each with its values; empty otherwise.
- `reviewCount` (integer | null, optional)
- `sellerPrice` (object | null, optional): The price in the seller's own currency, when it is not euros. Null otherwise.
- `availability` (string | null, optional): What the page says about stock, as written: its quantity line (3 verfügbar, Letzter Artikel), else its status message (for example that the listing has ended), else its delivery estimate. Null when it shows none.
- `quantitySold` (integer | null, optional)
- `quantityText` (string | null, optional): The stock line as written, for example Mehr als 10 verfügbar or Letzter Artikel, with the count sold when shown.
- `review_count` (integer | null, optional): How many ratings the rating averages. Null when nobody rated the product.
- `statusMessage` (string | null, optional): eBay's notice on the listing, as written, for example that the listing has ended. Null when there is none.
- `descriptionUrl` (string | null, optional): The page of the seller's own description of the item.
- `shipping_price` (number | null, optional): What delivery to Germany adds to the price, in euros, 0 when it is free. Null when the page shows no delivery or no price for it.
- `priceApproximate` (boolean, optional): True when the seller lists in another currency and price is eBay's approximate euro amount.
- `quantityAvailable` (integer | null, optional): The number available, when the page gives an exact number. Null for Mehr als 10 verfügbar or when no number is shown.
- `offer_availability` (string | null, optional): The availability code of the listing's offer data (schema.org), for example InStock or OutOfStock.
- `requestedProductId` (string, optional): The item id that was asked for. It differs from productId only when eBay sent the link to another listing.
- `conditionDescription` (string | null, optional): The condition entry of the item specifics in full: eBay's definition, and the seller's own notes when the seller gives them.

## FAQ

### What does "Get eBay.de product" do?

Reads one ebay.de listing from its item id or link, as search-products returns them. It returns the title, the price in euros with the VAT note, the struck-through price and the coupon price, Buy It Now, best offer and auction details, the condition as eBay writes it with eBay's definition, the seller (name, private or commercial, feedback, detailed ratings, legal information), the item specifics with brand, MPN and EAN, the stock or delivery line as availability, the shipping price and delivery line to Germany, import charges, returns, the variations with the price of each variant, eBay's status message (for example when the listing ended), the rating with its review count, and every picture. When the seller lists in another currency, price is eBay's approximate euro amount, priceApproximate is true, and sellerPrice gives the seller's own price and currency. An id with no listing fails with an error that says so. Run it on a cloud browser with country DE, or on a paired device. eBay refuses many cloud browsers: when a run fails because eBay refused the browser, run it again on a new browser.

### How do I automatically get eBay.de product on ebay.de?

Ask an AI agent connected to Reduck to run reduck/ebay.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.de/get-product

### Is there a ebay.de API to get eBay.de product?

You do not need one. "Get eBay.de product" drives the real ebay.de pages in a browser, so it works whether or not ebay.de offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns mpn, url, epid, gtin, name, brand, price, badges, coupon, images, rating, seller, auction, returns, signals, vatNote, buyItNow, currency, delivery, location, shipping, variants, bestOffer, condition, listPrice, priceText, productId, specifics, breadcrumb, variations, reviewCount, sellerPrice, availability, quantitySold, quantityText, review_count, statusMessage, descriptionUrl, shipping_price, priceApproximate, quantityAvailable, offer_availability, requestedProductId, conditionDescription.

### Do I need to be logged in to ebay.de?

No. It only uses pages of ebay.de that are reachable without signing in.

### Does it change anything on ebay.de, or only read data?

It only reads. It looks things up on ebay.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.de/get-product
