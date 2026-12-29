# Get Banana Republic product

Automatically get Banana Republic product on bananarepublic.gap.com. Get one Banana Republic US product with every color and size, its price in US dollars and stock.

- Site: bananarepublic.gap.com
- Address: `reduck/bananarepublic.gap.com/get-product`
- Updated: 2026-12-28 (v7)
- Author: Reduck AI (reduck)

## About

Use it to check if a size or color is available and at what price. Give a product id or link. You get the description, rating, fits, and each size variant with its price and stock. Use the result with the Add a product to the Banana Republic cart script. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bananarepublic.gap.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bananarepublic.gap.com/get-product
```

## Input

- `url` (string, optional): Link of a Banana Republic product page, for example https://bananarepublic.gap.com/browse/product.do?pid=709387002. Give productId or url.
- `zipCode` (string, optional): US zip code of the shopper, 5 digits, for example "10001". It sets the pickup store, as the store picker of the page does: pickup gives the nearest Banana Republic store, and pickupStatus of each variant its stock there. Shipping, prices and online stock are the same for the whole US.
- `productId` (string, optional): Banana Republic product id (for example "709387"), color id (for example "709387002") or sku (offerId), as returned by Search Banana Republic products or Get Banana Republic product. Give productId or url.

## Output

- `url` (string, required): The product page of the selected color, in the form that productId or url takes.
- `name` (string | null, required)
- `price` (number | null, required): The price in US dollars of the selected color (selectedColorId), the lowest of its sizes, as the page shows it, without the coupon. Each color has its own price in colors. Null when the page shows no price for that color.
- `colors` (array, required)
- `images` (array, required): Every picture of the selected color, main picture first, over https.
- `currency` (string, required): The currency of price, as a code: USD.
- `variants` (array, required)
- `productId` (string, required)
- `selectedColorId` (string | null, required)
- `fits` (array, optional)
- `brand` (string | null, optional)
- `badges` (array, optional): The badges of the selected color, for example "Best Seller".
- `coupon` (string | null, optional): What the shopper must do to pay less than price for the selected color, and what it saves, in the page's words, for example "Extra 20% off applied at checkout" or "Buy 2 or More, Save 30%". price never includes it. Several are separated by "; ". Null when the page shows none under the price, or when price already counts it. Offers for the whole store, such as a discount for a new store card or for signing up to texts, are not in it.
- `pickup` (object | null, optional): The Banana Republic store nearest to zipCode that offers pickup. Null without zipCode, or when the site gave no store.
- `rating` (number | null, optional)
- `details` (array, optional)
- `delivery` (string | null, optional): The shipping line of the page, in its words, such as "Free shipping on $50+ for Encore Members".
- `ships_to` (string | null, optional): Null: the site's shipping line names no place, it is the same for the whole US. zipCode changes the pickup store only, given in pickup.
- `condition` (string | null, optional): Null: the site shows no condition, it sells new items.
- `list_price` (number | null, optional): The price before a discount that the page strikes through beside price. Null when it strikes none.
- `sizeLabels` (array, optional)
- `description` (string | null, optional)
- `reviewCount` (integer | null, optional)
- `availability` (string | null, optional): The stock line of the shipping option as the page shows it, else its delivery line, else the pickup line. The stock of each size is in variants.
- `review_count` (integer | null, optional): The count of ratings shown beside the rating. Null when the page shows none.
- `marketingFlags` (array, optional): Every line the page shows under the price of the selected color, for example "Limited Time Offer". Those that price does not count yet are in coupon.
- `shipping_price` (number | null, optional): Null: the product page shows free shipping only under a condition (a minimum basket for members) and no shipping fee.

## FAQ

### What does "Get Banana Republic product" do?

Get one product of the Banana Republic US store (bananarepublic.gap.com) from its id or its product page link: the product id, name, brand, description and detail lines, rating and rating count, the price and list_price (the crossed-out price before a discount) in US dollars, the coupon (what to do to pay less than price, such as "Extra 20% off applied at checkout"), the offer lines and badges, the shipping line, the fits (for example Regular, Tall, Petite) and size labels, every color with its id, name, price, regular price, coupon, stock status and image, and every size variant with its offerId (the sku), color, fit, size, price, regular price and stock. price never includes the coupon. With a US zipCode, it also returns the nearest Banana Republic store that offers pickup and the stock of each size there; shipping is the same for the whole US and names no place. Pass offerId and productId to Add a product to the Banana Republic cart. A product page can hold several colors that Banana Republic names differently: name is the name of the color the page shows (selectedColorId), and each color has its own title. When the color asked for is no longer sold, the page shows another one, and selectedColorId says which. An id or link that Banana Republic does not know fails with a message that says so.

### How do I automatically get Banana Republic product on bananarepublic.gap.com?

Ask an AI agent connected to Reduck to run reduck/bananarepublic.gap.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bananarepublic.gap.com/get-product

### Is there a bananarepublic.gap.com API to get Banana Republic product?

You do not need one. "Get Banana Republic product" drives the real bananarepublic.gap.com pages in a browser, so it works whether or not bananarepublic.gap.com offers an API for this.

### What information do I need to provide?

Optional: url, zipCode, productId.

### What does it return?

It returns url, fits, name, brand, price, badges, colors, coupon, images, pickup, rating, details, currency, delivery, ships_to, variants, condition, productId, list_price, sizeLabels, description, reviewCount, availability, review_count, marketingFlags, shipping_price, selectedColorId.

### Do I need to be logged in to bananarepublic.gap.com?

No. It only uses pages of bananarepublic.gap.com that are reachable without signing in.

### Does it change anything on bananarepublic.gap.com, or only read data?

It only reads. It looks things up on bananarepublic.gap.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bananarepublic.gap.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bananarepublic.gap.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bananarepublic.gap.com/get-product
