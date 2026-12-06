# Get bol.com product

Automatically get bol.com product on bol.com. Get one bol.com product: title, brand, seller, price in euros, rating and delivery promise.

- Site: bol.com
- Address: `reduck/bol.com/get-product`
- Updated: 2026-12-05 (v7)
- Author: Reduck AI (reduck)

## About

Use it to check a price or an offer on the Dutch store. Give a product id or link. You also get the price for Select members and whether an offer is on sale now. A product with no offer shows as not available, with no price. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bol.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bol.com/get-product
```

## Input

- `product` (string, required): A bol.com product id as returned by Search bol.com products (for example 9300000000353594), or the link of a bol.com product page.

## Output

- `url` (string | null, required): The product page link, in the form this script takes.
- `name` (string | null, required): The product name as the page writes it.
- `brand` (string | null, required)
- `price` (number | null, required): The price of the best offer, the one the page shows first. Null when no offer is on sale.
- `images` (array, required): Every picture of the product page, main one first, each in its largest size.
- `rating` (number | null, required)
- `seller` (string | null, required)
- `offerId` (string | null, required)
- `currency` (string | null, required): The currency of price (EUR). Null when price is null.
- `available` (boolean, required)
- `productId` (string, required)
- `description` (string | null, required)
- `reviewCount` (integer | null, required)
- `selectPrice` (number | null, required): The price for Select members, when the page shows one.
- `deliveryDescription` (string | null, required)

## FAQ

### What does "Get bol.com product" do?

Fetch one bol.com product page (Netherlands, Dutch site) by product id or page link: name, link, brand, seller of the best offer, offer id, price in euros and the price for Select members, rating, review count, delivery promise, every picture (main one first) and description, and whether an offer is on sale now. A product with no offer returns available false and no price. An id or link that is not a bol.com product fails with an error that says so. On a cloud browser, run it with country "NL": bol.com shows an "Access blocked" page to datacenter browsers, and the script then fails with an error that says so.

### How do I automatically get bol.com product on bol.com?

Ask an AI agent connected to Reduck to run reduck/bol.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bol.com/get-product

### Is there a bol.com API to get bol.com product?

You do not need one. "Get bol.com product" drives the real bol.com pages in a browser, so it works whether or not bol.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, brand, price, images, rating, seller, offerId, currency, available, productId, description, reviewCount, selectPrice, deliveryDescription.

### Do I need to be logged in to bol.com?

No. It only uses pages of bol.com that are reachable without signing in.

### Does it change anything on bol.com, or only read data?

It only reads. It looks things up on bol.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bol.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bol.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bol.com/get-product
