# Get Gap product

Automatically get Gap product on gap.com. Get a Gap US product's colors, fits and sizes, each with its price and stock.

- Site: gap.com
- Address: `reduck/gap.com/get-product`
- Updated: 2026-12-24 (v8)
- Author: Reduck AI (reduck)

## About

Give it a product id or a product page link. You get the name, description, rating, fits, size labels, every color with its price, regular price, stock and image, and every size variant with its price in US dollars and stock. Pass a variant's ids to the Add a product to the Gap cart script. An unknown product fails with a message that says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gap.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gap.com/get-product
```

## Input

- `url` (string, optional): Link of a Gap product page, for example https://www.gap.com/browse/product.do?pid=403540002. Give productId or url.
- `zipCode` (string, optional): US zip code of the shopper, 5 digits, for example "10001". It sets the pickup store, as the store picker of the page does: pickup gives the nearest Gap store, and pickupStatus of each variant its stock there. Shipping, prices and online stock are the same for the whole US.
- `productId` (string, optional): Gap product id (for example "403540"), color id (for example "403540002") or sku (offerId), as returned by Search Gap products or Get Gap product. Give productId or url.

## Output

- `url` (string, required): The product page of the selected color, in the form that productId or url takes.
- `name` (string | null, required)
- `price` (number | null, required): The price in US dollars of the selected color (selectedColorId), the lowest of its sizes, as the page shows it. Each color has its own price in colors. Null when the page shows no price for that color.
- `colors` (array, required)
- `images` (array, required): Every picture of the selected color, main picture first, over https.
- `currency` (string, required): The currency of price, as a code: USD.
- `variants` (array, required)
- `productId` (string, required)
- `selectedColorId` (string | null, required)
- `fits` (array, optional)
- `brand` (string | null, optional)
- `pickup` (object | null, optional): The Gap store nearest to zipCode that offers pickup. Null without zipCode, or when Gap gave no store.
- `rating` (number | null, optional)
- `details` (array, optional)
- `delivery` (string | null, optional): The shipping line of the page, in its words, such as "Free shipping on $50+ for Encore Members".
- `ships_to` (string | null, optional): Null: Gap's shipping line names no place, it is the same for the whole US. zipCode changes the pickup store only, given in pickup.
- `condition` (string | null, optional): Null: Gap shows no condition, it sells new items.
- `sizeLabels` (array, optional)
- `description` (string | null, optional)
- `reviewCount` (integer | null, optional)
- `availability` (string | null, optional): The stock line of the shipping option as the page shows it, else its delivery line, else the pickup line.
- `review_count` (integer | null, optional): The count of ratings shown beside the rating. Null when the page shows none.
- `shipping_price` (number | null, optional): Null: Gap's product page shows free shipping only under a condition (a minimum basket for members) and no shipping fee.

## FAQ

### What does "Get Gap product" do?

Get one product of the Gap US store (gap.com) from its id or its product page link: the product id, name, brand, description and detail lines, rating and rating count, the fits (for example Regular, Tall, Petite) and size labels, every color with its id, name, price, regular price, stock status and image, and every size variant with its offerId (the sku), color, fit, size, price, regular price in US dollars and stock. With a US zipCode, it also returns the nearest Gap store that offers pickup and the stock of each size there; shipping is the same for the whole US and names no place. Pass offerId and productId to Add a product to the Gap cart. A product page can hold several colors that Gap names differently: name is the name of the color the page shows (selectedColorId), and each color has its own title. An id or link that Gap does not know fails with a message that says so.

### How do I automatically get Gap product on gap.com?

Ask an AI agent connected to Reduck to run reduck/gap.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gap.com/get-product

### Is there a gap.com API to get Gap product?

You do not need one. "Get Gap product" drives the real gap.com pages in a browser, so it works whether or not gap.com offers an API for this.

### What information do I need to provide?

Optional: url, zipCode, productId.

### What does it return?

It returns url, fits, name, brand, price, colors, images, pickup, rating, details, currency, delivery, ships_to, variants, condition, productId, sizeLabels, description, reviewCount, availability, review_count, shipping_price, selectedColorId.

### Do I need to be logged in to gap.com?

No. It only uses pages of gap.com that are reachable without signing in.

### Does it change anything on gap.com, or only read data?

It only reads. It looks things up on gap.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gap.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gap.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gap.com/get-product
