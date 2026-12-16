# Get Samsung product

Automatically get Samsung product on samsung.com. Get a Samsung store product of the US, France or Germany: price, stock, features and every configuration.

- Site: samsung.com
- Address: `reduck/samsung.com/get-product`
- Updated: 2026-12-15 (v5)
- Author: Reduck AI (reduck)

## About

Use it to check the price and stock of one model. Give the model code or the product link. Each configuration (color, storage, size) has its own model code, price and stock. The European stores also give the energy label and the repairability and durability indexes. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/samsung.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/samsung.com/get-product
```

## Input

- `url` (string, optional): Samsung product link that ends with the model code, for example https://www.samsung.com/fr/audio-sound/galaxy-buds/galaxy-buds4-pro-black-sm-r640nzkaxef/. Used when no product_id is given; it is read in the store it belongs to.
- `country` (string, optional): The Samsung store to read a product_id in: us (US dollars), fr or de (euros). A url is read in its own store.
- `product_id` (string, optional): Samsung model code (SKU), for example SM-S948UZVAXAA, as productId of Search Samsung products.

## Output

- `url` (string | null, required)
- `name` (string, required)
- `country` (string, required): The store read: us, fr or de.
- `variants` (array, required)
- `productId` (string, required): Model code (SKU) of the product.
- `badge` (string | null, optional)
- `price` (number | null, optional): Sale price in currency.
- `images` (array, optional)
- `rating` (number | null, optional)
- `saving` (number | null, optional): Amount saved on the regular price, as the store shows it, in currency; null when there is no saving.
- `offerId` (string | null, optional): Shop SKU that the cart takes for this model.
- `options` (array, optional): Option types of the family and their values.
- `category` (string | null, optional)
- `currency` (string | null, optional): ISO 4217 code, for example USD or EUR.
- `delivery` (string | null, optional): The delivery line of the US page, in its words. Null when the page shows none.
- `familyId` (string | null, optional)
- `selected` (array, optional)
- `buyButton` (string | null, optional): The action the product page offers, as the site names it (for example inStock or learnMore).
- `condition` (string | null, optional): Always null: the store sells its own new products and shows no condition.
- `modelName` (string | null, optional)
- `familyName` (string | null, optional)
- `energyLabel` (object | null, optional): The EU energy label the store shows; null when it shows none.
- `keyFeatures` (array, optional): The product's key features as the store lists them.
- `reviewCount` (integer | null, optional): Number of customer reviews; Get Samsung product reviews reads them. Same as review_count.
- `stockStatus` (string | null, optional)
- `availability` (string | null, optional): The delivery line the US page shows, for example Get it by Dec. 21. Null when the page shows none (France, Germany, a TV page before a zip code).
- `regularPrice` (number | null, optional): Price before discount in currency.
- `review_count` (integer | null, optional): The count shown beside the rating.
- `shipping_price` (number | null, optional): Always null: the product page shows no delivery price.
- `durabilityIndex` (number | null, optional): The French durability index out of 10; null when the store shows none.
- `repairabilityIndex` (object | null, optional): The French repairability index; null when the store shows none.

## FAQ

### What does "Get Samsung product" do?

Get a product of the Samsung store of the US, France or Germany by its model code (SKU) or its product link (read in the store it belongs to). Returns the model asked for (name, family, category, link, sale and regular price, saving and currency, stock status, badge, rating, review count, key features, images), the delivery line the US page shows (for example Get it by Dec. 21) as availability and delivery, with the energy label and its product fiche, and the repairability and durability indexes the European stores show, and every configuration of its product family (color, storage, size, carrier...), each with its own model code to pass to Add a product to the Samsung cart, its options, price, stock status and link. The delivery line is null in France and Germany and on a TV page, which asks for a zip code first; the store shows no condition and no delivery price, so both are null. A link to a product family page with no model code in it, a link to another store, and a model code the store does not sell fail with an error that says so. When Samsung refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get Samsung product on samsung.com?

Ask an AI agent connected to Reduck to run reduck/samsung.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/samsung.com/get-product

### Is there a samsung.com API to get Samsung product?

You do not need one. "Get Samsung product" drives the real samsung.com pages in a browser, so it works whether or not samsung.com offers an API for this.

### What information do I need to provide?

Optional: url, country, product_id.

### What does it return?

It returns url, name, badge, price, images, rating, saving, country, offerId, options, category, currency, delivery, familyId, selected, variants, buyButton, condition, modelName, productId, familyName, energyLabel, keyFeatures, reviewCount, stockStatus, availability, regularPrice, review_count, shipping_price, durabilityIndex, repairabilityIndex.

### Do I need to be logged in to samsung.com?

No. It only uses pages of samsung.com that are reachable without signing in.

### Does it change anything on samsung.com, or only read data?

It only reads. It looks things up on samsung.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/samsung.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/samsung.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/samsung.com/get-product
