# Get Banana Republic product

Automatically get Banana Republic product on bananarepublic.gap.com. Get one Banana Republic US product with every color and size, its price in US dollars and stock.

- Site: bananarepublic.gap.com
- Address: `reduck/bananarepublic.gap.com/get-product`
- Updated: 2026-12-05 (v5)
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
- `productId` (string, optional): Banana Republic product id (for example "709387"), color id (for example "709387002") or sku (offerId), as returned by Search Banana Republic products or Get Banana Republic product. Give productId or url.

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
- `rating` (number | null, optional)
- `details` (array, optional)
- `sizeLabels` (array, optional)
- `description` (string | null, optional)
- `reviewCount` (integer | null, optional)

## FAQ

### What does "Get Banana Republic product" do?

Get one product of the Banana Republic US store (bananarepublic.gap.com) from its id or its product page link: the product id, name, brand, description and detail lines, rating and rating count, the fits (for example Regular, Tall, Petite) and size labels, every color with its id, name, price, regular price, stock status and image, and every size variant with its offerId (the sku), color, fit, size, price, regular price in US dollars and stock. Pass offerId and productId to Add a product to the Banana Republic cart. A product page can hold several colors that Banana Republic names differently: name is the name of the color the page shows (selectedColorId), and each color has its own title. An id or link that Banana Republic does not know fails with a message that says so.

### How do I automatically get Banana Republic product on bananarepublic.gap.com?

Ask an AI agent connected to Reduck to run reduck/bananarepublic.gap.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bananarepublic.gap.com/get-product

### Is there a bananarepublic.gap.com API to get Banana Republic product?

You do not need one. "Get Banana Republic product" drives the real bananarepublic.gap.com pages in a browser, so it works whether or not bananarepublic.gap.com offers an API for this.

### What information do I need to provide?

Optional: url, productId.

### What does it return?

It returns url, fits, name, brand, price, colors, images, rating, details, currency, variants, productId, sizeLabels, description, reviewCount, selectedColorId.

### Do I need to be logged in to bananarepublic.gap.com?

No. It only uses pages of bananarepublic.gap.com that are reachable without signing in.

### Does it change anything on bananarepublic.gap.com, or only read data?

It only reads. It looks things up on bananarepublic.gap.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bananarepublic.gap.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bananarepublic.gap.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bananarepublic.gap.com/get-product
