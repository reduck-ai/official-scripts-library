# Get Dedeman product

Automatically get Dedeman product on dedeman.ro. Read one product of dedeman.ro, the Romanian DIY and home store, from its page URL (as Search Dedeman products returns it): product code, name, price in RON, price before a discount and its label (for example "Super Preț"), the unit of sale, the date until which the price holds as the page writes it, pictures of the gallery, rating and review count, the online and in-store availability lines and the stock label (for example "În stoc"). Delivery depends on a locality the shopper picks, so the delivery fields are null. A page that does not exist fails with a clear error.

- Site: dedeman.ro
- Address: `reduck/dedeman.ro/get-product`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dedeman.ro/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dedeman.ro/get-product
```

## Input

- `url` (string, required): The product page URL, for example https://www.dedeman.ro/ro/masina-de-gaurit-si-insurubat-cu-2-acumulatori-12-v-1-3-ah-panzer-cd-1213am-1350-rpm-mandrina-rapida-cu-valiza/p/1059514 (from Search Dedeman products).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay, in RON.
- `coupon` (null, required): Null: Dedeman's product page shows no coupon or voucher to apply.
- `images` (array, required): The pictures of the gallery, main one first, at the size the page draws (700 px).
- `rating` (number | null, required): Average stars out of 5, as drawn. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (null, required): Null: the page shows a delivery line only once a locality is picked.
- `ships_to` (null, required): Null: the page names a place only once the shopper picks a county and a locality, and delivers within Romania only.
- `condition` (null, required): Null: Dedeman states no condition.
- `availability` (string | null, required): The stock label of the online offer (for example "În stoc"), else its first availability line.
- `review_count` (integer | null, required)
- `shipping_price` (null, required): Null: the page shows a delivery price only once a locality is picked.
- `list_price` (number | null, optional)
- `price_note` (string | null, optional): The line under the price, as written (for example the date until which the price holds).
- `price_unit` (string | null, optional)
- `price_label` (string | null, optional)
- `availability_lines` (array, optional): Each availability line of the page, as written (online, in store).

## FAQ

### What does "Get Dedeman product" do?

Read one product of dedeman.ro, the Romanian DIY and home store, from its page URL (as Search Dedeman products returns it): product code, name, price in RON, price before a discount and its label (for example "Super Preț"), the unit of sale, the date until which the price holds as the page writes it, pictures of the gallery, rating and review count, the online and in-store availability lines and the stock label (for example "În stoc"). Delivery depends on a locality the shopper picks, so the delivery fields are null. A page that does not exist fails with a clear error.

### How do I automatically get Dedeman product on dedeman.ro?

Ask an AI agent connected to Reduck to run reduck/dedeman.ro/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dedeman.ro/get-product

### Is there a dedeman.ro API to get Dedeman product?

You do not need one. "Get Dedeman product" drives the real dedeman.ro pages in a browser, so it works whether or not dedeman.ro offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, price, coupon, images, rating, currency, delivery, ships_to, condition, list_price, price_note, price_unit, price_label, availability, review_count, shipping_price, availability_lines.

### Do I need to be logged in to dedeman.ro?

No. It only uses pages of dedeman.ro that are reachable without signing in.

### Does it change anything on dedeman.ro, or only read data?

It only reads. It looks things up on dedeman.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dedeman.ro/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dedeman.ro/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dedeman.ro/get-product
