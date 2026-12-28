# Get ASOS product

Automatically get ASOS product on asos.com. Get the details of one ASOS UK product: prices, every size with its stock, materials and other colours.

- Site: asos.com
- Address: `reduck/asos.com/get-product`
- Updated: 2026-12-27 (v8)
- Author: Reduck AI (reduck)

## About

Use it to check a product on asos.com from its id or link. You get the price, the price before a reduction, the lowest price in the last 30 days, stock, rating, description, size and fit, care and materials text, and each size with its stock and price. An unknown id or link fails with a message. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asos.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asos.com/get-product
```

## Input

- `product` (string, required): ASOS product id (for example 210529423, the productId of Search ASOS products) or an asos.com product page link.
- `country` (string, optional): Country to shop in and ship to, as a two-letter code (DE, FR, US), as the site's Shop in picker sets it: the store, language and currency of that country. Without it, the UK store.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `productId` (string, required)
- `fit` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): Price now, in the currency of the store (GBP on the UK store). When sizes have different prices, the lowest, which the page shows first; variants gives the price of each size. Never a price with a promo code.
- `colour` (string | null, optional)
- `coupon` (string | null, optional): The promo code offers the page shows beside the price, in its words (for example Hol dir 15% Rabatt! Mit dem Code: FIRSTSHOP), several separated by |. Null when the page shows none.
- `gender` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional): Average rating out of 5.
- `aboutMe` (string | null, optional): Material text of the page.
- `inStock` (boolean, optional): True when at least one size is in stock.
- `oneSize` (boolean, optional)
- `careInfo` (string | null, optional)
- `currency` (string | null, optional): Null when price is null.
- `delivery` (string | null, optional): The delivery line of the page, as ASOS writes it, with its cost and conditions. Null for a product out of stock, and when a partner brand sells some sizes: the page then gives the line only for a selected size.
- `ships_to` (string | null, optional): The country the page is for, as the flag of the site's country picker names it (United Kingdom, Germany). Null when the page shows no flag.
- `variants` (array, optional): Every size of the product.
- `condition` (string | null, optional): Null: the page states no condition.
- `categories` (array, optional): Category path of the page, from the top.
- `sizeAndFit` (string | null, optional)
- `description` (string | null, optional)
- `productCode` (string | null, optional): ASOS product code, as shown on the page.
- `productType` (string | null, optional)
- `reviewCount` (integer | null, optional)
- `sellingFast` (boolean, optional)
- `availability` (string | null, optional): The stock line of the page, as ASOS writes it, for example Out of stock; else its delivery line. Null when the page shows neither. variants gives the stock of each size.
- `discontinued` (boolean, optional)
- `otherColours` (array, optional): The same product in other colours.
- `review_count` (integer | null, optional): The number of reviews that rating is the average of. Null when there are none.
- `previousPrice` (number | null, optional): Price before the reduction, when the product is reduced.
- `shipping_price` (number | null, optional): The standard delivery fee for this product alone, when it costs no more than the minimum order for free delivery. Null when the product passes that minimum by itself (delivery gives the condition), and when the page shows no fee.
- `brandDescription` (string | null, optional)
- `discountPercentage` (number | null, optional)
- `countryOfManufacture` (string | null, optional): Country code.
- `percentageRecommended` (number | null, optional)
- `recommendedRetailPrice` (number | null, optional)
- `lowestPriceInLast30Days` (number | null, optional)

## FAQ

### What does "Get ASOS product" do?

Read one product of the ASOS UK store (asos.com) from its product id or product page link: name, brand, product type, fit, colour, price, price before a reduction, recommended retail price, lowest price in the last 30 days and discount in pounds, stock, rating and review count, description, size and fit, care and material text, category path, images, every size with its variant id, SKU, barcode number, stock, seller and price, and the other colours of the product with their product ids. An id or link that ASOS does not know fails with a message that says so.

### How do I automatically get ASOS product on asos.com?

Ask an AI agent connected to Reduck to run reduck/asos.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asos.com/get-product

### Is there a asos.com API to get ASOS product?

You do not need one. "Get ASOS product" drives the real asos.com pages in a browser, so it works whether or not asos.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country.

### What does it return?

It returns fit, url, name, brand, price, colour, coupon, gender, images, rating, aboutMe, inStock, oneSize, careInfo, currency, delivery, ships_to, variants, condition, productId, categories, sizeAndFit, description, productCode, productType, reviewCount, sellingFast, availability, discontinued, otherColours, review_count, previousPrice, shipping_price, brandDescription, discountPercentage, countryOfManufacture, percentageRecommended, recommendedRetailPrice, lowestPriceInLast30Days.

### Do I need to be logged in to asos.com?

No. It only uses pages of asos.com that are reachable without signing in.

### Does it change anything on asos.com, or only read data?

It only reads. It looks things up on asos.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asos.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asos.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asos.com/get-product
