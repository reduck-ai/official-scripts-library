# Get emag.bg product

Automatically get emag.bg product on emag.bg. Fetch one emag.bg product page by its product code or link (as Search emag.bg products returns). Returns name, brand, manufacturer number, category path, price in euro and the recommended retail price (ПЦД) when shown, the discount the page shows, stock line and whether it can be ordered, the seller of the offer shown and who delivers it, the product rating and review count, how many offers exist, the gallery pictures, the description and the technical attributes. An unknown product fails with an error that says so.

- Site: emag.bg
- Address: `reduck/emag.bg/get-product`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/emag.bg/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/emag.bg/get-product
```

## Input

- `product` (string, required): Link of an emag.bg product page or its product code, 9 capital letters and digits, as Search emag.bg products gives it (pnk), for example D2HCXN2BM.

## Output

- `pnk` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: not read yet (see shipping_price).
- `ships_to` (string | null, required): The town the delivery box names, as written (Бургас): the site picks it from the browser's address. Null when the box names none.
- `condition` (string | null, required): Null: the page states no condition for a new offer.
- `productId` (string, required)
- `availability` (string | null, required): The stock line as the page writes it, for example в наличност or последни 3 бр.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the delivery box loads its options per address after the page; not read yet.
- `mpn` (string | null, optional)
- `brand` (string | null, optional)
- `seller` (string | null, optional)
- `offerId` (string | null, optional)
- `category` (string | null, optional)
- `discount` (number | null, optional): The difference the page shows under the price (Разлика), in currency.
- `warranty` (string | null, optional)
- `orderable` (boolean | null, optional)
- `seller_id` (string | null, optional)
- `attributes` (array, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The ПЦД price shown above the price, when the page shows it.
- `description` (string | null, optional)
- `offers_count` (integer | null, optional)
- `list_price_label` (string | null, optional): Its label as the page writes it (ПЦД:).
- `availability_code` (string | null, optional): The site's stock code, for example in_stock.
- `fulfilled_by_emag` (boolean | null, optional)
- `lowest_price_30_days` (number | null, optional): The struck-through lowest price of the last 30 days, when the page shows it.

## FAQ

### What does "Get emag.bg product" do?

Fetch one emag.bg product page by its product code or link (as Search emag.bg products returns). Returns name, brand, manufacturer number, category path, price in euro and the recommended retail price (ПЦД) when shown, the discount the page shows, stock line and whether it can be ordered, the seller of the offer shown and who delivers it, the product rating and review count, how many offers exist, the gallery pictures, the description and the technical attributes. An unknown product fails with an error that says so.

### How do I automatically get emag.bg product on emag.bg?

Ask an AI agent connected to Reduck to run reduck/emag.bg/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/emag.bg/get-product

### Is there a emag.bg API to get emag.bg product?

You do not need one. "Get emag.bg product" drives the real emag.bg pages in a browser, so it works whether or not emag.bg offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns mpn, pnk, url, name, brand, price, images, rating, seller, offerId, category, currency, delivery, discount, ships_to, warranty, condition, orderable, productId, seller_id, attributes, breadcrumb, list_price, description, availability, offers_count, review_count, shipping_price, list_price_label, availability_code, fulfilled_by_emag, lowest_price_30_days.

### Do I need to be logged in to emag.bg?

No. It only uses pages of emag.bg that are reachable without signing in.

### Does it change anything on emag.bg, or only read data?

It only reads. It looks things up on emag.bg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/emag.bg/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/emag.bg/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/emag.bg/get-product
