# Get Cainz product

Automatically get Cainz product on cainz.com. Read one product of the online shop of Cainz (cainz.com), a Japanese home improvement and household store, from its URL or its product code (as Search Cainz products returns it), optionally for a Japanese postcode. Returns its name, brand, price in yen, labels such as セール, pictures, rating, review count and latest reviews, the stock and price of home delivery and of store pickup, the delivery line with the place it is for, the shipping notes, the variants (type, size, colour) with the selected one, the category path, the specifications and the description. Without zipCode, delivery is for the site's default place in Tokyo. The price is the one of the option the page selects: home delivery, else store pickup. shipping_price is null when the page gives no amount, as for the shop's basic delivery fee. Cainz delivers in Japan only. A code that Cainz does not know fails with a not_found error.

- Site: cainz.com
- Address: `reduck/cainz.com/get-product`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cainz.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cainz.com/get-product
```

## Input

- `id` (string, optional): The product code, e.g. 4550596128498. Used when url is not given.
- `url` (string, optional): The product page URL, e.g. https://www.cainz.com/g/4550596128498.html.
- `zipCode` (string, optional): A Japanese postcode to deliver to (5300001 or 530-0001), set as the site's 配送先変更 picker does.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of the option the page selects, in yen, tax included.
- `coupon` (string | null, required): What the shopper must do to pay less than the price, in the page's words. Null: Cainz's pages show no coupon; its CAINZ Pay point gifts give points after purchase and lower no price.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required): Null: the page states no condition.
- `list_price` (number | null, required): The price before a discount that the page strikes through. Null: Cainz strikes none, also on a product it labels セール.
- `availability` (string | null, required): The stock line of the option the page selects, e.g. 在庫 364, else what the page says of delivery, e.g. 配送不可.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says 送料無料, the amount for one item when the product has its own (個別送料). Null when the page gives no amount: the shop's basic delivery fee then applies.
- `brand` (string | null, optional)
- `labels` (array, optional)
- `options` (array, optional)
- `reviews` (array | null, optional): The reviews the page shows first. Null when this run could not read them: reviews_error says why.
- `variants` (array, optional)
- `breadcrumb` (array, optional)
- `description` (string | null, optional)
- `reviews_error` (string | null, optional): Why the reviews are missing. Null when they were read.
- `shipping_notes` (array, optional)
- `specifications` (array, optional)

## FAQ

### What does "Get Cainz product" do?

Read one product of the online shop of Cainz (cainz.com), a Japanese home improvement and household store, from its URL or its product code (as Search Cainz products returns it), optionally for a Japanese postcode. Returns its name, brand, price in yen, labels such as セール, pictures, rating, review count and latest reviews, the stock and price of home delivery and of store pickup, the delivery line with the place it is for, the shipping notes, the variants (type, size, colour) with the selected one, the category path, the specifications and the description. Without zipCode, delivery is for the site's default place in Tokyo. The price is the one of the option the page selects: home delivery, else store pickup. shipping_price is null when the page gives no amount, as for the shop's basic delivery fee. Cainz delivers in Japan only. A code that Cainz does not know fails with a not_found error.

### How do I automatically get Cainz product on cainz.com?

Ask an AI agent connected to Reduck to run reduck/cainz.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cainz.com/get-product

### Is there a cainz.com API to get Cainz product?

You do not need one. "Get Cainz product" drives the real cainz.com pages in a browser, so it works whether or not cainz.com offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, name, brand, price, coupon, images, labels, rating, options, reviews, currency, delivery, ships_to, variants, condition, breadcrumb, list_price, description, availability, review_count, reviews_error, shipping_notes, shipping_price, specifications.

### Do I need to be logged in to cainz.com?

No. It only uses pages of cainz.com that are reachable without signing in.

### Does it change anything on cainz.com, or only read data?

It only reads. It looks things up on cainz.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cainz.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cainz.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cainz.com/get-product
