# Get Home Depot product

Automatically get Home Depot product on homedepot.com. Get the details of one Home Depot product: name, brand, model, price, rating, images and availability.

- Site: homedepot.com
- Address: `reduck/homedepot.com/get-product`
- Updated: 2026-12-15 (v9)
- Author: Reduck AI (reduck)

## About

Give it the product's Internet number or link. You also get the description and the limit of items per order. An unknown id, or a link that is not a product page, is refused with a clear message. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/homedepot.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/homedepot.com/get-product
```

## Input

- `product` (string, required): The itemId (e.g. "342705642") or a product link from Search Home Depot products.

## Output

- `images` (array, required)
- `itemId` (string, required)
- `currency` (string | null, required): ISO 4217 code of the prices: USD.
- `upc` (string | null, optional)
- `url` (string | null, optional)
- `name` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price at the store Home Depot chose for this browser.
- `rating` (number | null, optional)
- `buyable` (boolean | null, optional)
- `inStock` (boolean | null, optional)
- `condition` (null, optional): Always null: Home Depot sells new items and shows no condition.
- `returnable` (string | null, optional)
- `backordered` (boolean | null, optional)
- `description` (string | null, optional)
- `modelNumber` (string | null, optional)
- `discontinued` (boolean | null, optional)
- `review_count` (number | null, optional)
- `originalPrice` (number | null, optional)
- `pickupInStock` (boolean | null, optional)
- `pickupService` (string | null, optional)
- `quantityLimit` (number | null, optional)
- `stockQuantity` (number | null, optional)
- `shipping_price` (number | null, optional): What ship-to-home delivery adds to the price: 0 when Home Depot says it is free. Null when the item does not ship.
- `storeSkuNumber` (string | null, optional)
- `deliveryEndDate` (string | null, optional)
- `deliveryService` (string | null, optional)
- `pickupStartDate` (string | null, optional)
- `availabilityType` (string | null, optional)
- `deliveryStartDate` (string | null, optional)

## FAQ

### What does "Get Home Depot product" do?

Reads one homedepot.com product from its itemId (Internet number) or product link: name, brand, model, price, rating, review count, description, images, ship-to-home price, delivery and pickup dates and stock, and the per-order quantity limit. An unknown id is refused with a clear message. Run it on a managed browser in us-west-2 with no proxy, or through a US phone: Home Depot refuses a US residential proxy (cause "blocked").

### How do I automatically get Home Depot product on homedepot.com?

Ask an AI agent connected to Reduck to run reduck/homedepot.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.com/get-product

### Is there a homedepot.com API to get Home Depot product?

You do not need one. "Get Home Depot product" drives the real homedepot.com pages in a browser, so it works whether or not homedepot.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns upc, url, name, brand, price, images, itemId, rating, buyable, inStock, currency, condition, returnable, backordered, description, modelNumber, discontinued, review_count, originalPrice, pickupInStock, pickupService, quantityLimit, stockQuantity, shipping_price, storeSkuNumber, deliveryEndDate, deliveryService, pickupStartDate, availabilityType, deliveryStartDate.

### Do I need to be logged in to homedepot.com?

No. It only uses pages of homedepot.com that are reachable without signing in.

### Does it change anything on homedepot.com, or only read data?

It only reads. It looks things up on homedepot.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/homedepot.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/homedepot.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/homedepot.com/get-product
