# Get ANA Mall product

Automatically get ANA Mall product on ana.co.jp. Read one product of ANA Mall (anamall.ana.co.jp), the shopping mall of ANA (ana.co.jp) in Japan, from its link or its id, as Search ANA Mall products returns them. Returns its name, price in yen, regular price and discount label when on sale, pictures, stock line, delivery cost and shipping date to a prefecture (Tokyo by default), rating, review count and first reviews, used label, brand, shop, coupons, description, specifications, category path and, for a product with sizes or colours, every variant with its id, price and stock. Pass the id of a variant to read that variant. A product that is no longer sold fails with a message. Texts are in Japanese.

- Site: ana.co.jp
- Address: `reduck/ana.co.jp/get-product`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ana.co.jp/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ana.co.jp/get-product
```

## Input

- `id` (string, optional): The product id, for example 0008-4961310131739. Used when url is not given.
- `url` (string, optional): A product link of anamall.ana.co.jp, for example https://anamall.ana.co.jp/shop/g/g0008-4961310131739/.
- `prefecture` (string, optional): Prefecture of Japan to deliver to, as the mall lists them.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Price in yen, tax included, without the coupon.
- `coupon` (string | null, required): Every coupon the page offers for this product, one per line: what it saves, its condition and its dates, in the page's words. The shopper gets it on the page, then uses it at checkout. Null when the page shows none.
- `images` (array, required): The pictures of the gallery, main one first. For a product with variants, those of the variant read.
- `rating` (number | null, required): Average out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery cost line and the shipping date line of the page.
- `ships_to` (string | null, required): The prefecture the page names for delivery.
- `condition` (string | null, required): 中古 for a used product. Null when none is shown.
- `availability` (string | null, required): The stock line of the product read, else its delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Delivery cost in yen to ships_to. 0 when the page says it is free.
- `brand` (string | null, optional)
- `seller` (string | null, optional)
- `coupons` (array, optional): The same coupons as coupon, one by one.
- `details` (array, optional): The other text blocks of the page.
- `notices` (array, optional): Notes beside the cart button, for example that the order cannot be cancelled.
- `reviews` (array | null, optional): The first reviews, up to 10. Null when they could not be read.
- `variants` (array, optional): Every size and colour of the product, in the page order. Empty when it has none.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The regular price (通常価格) shown for a product on sale. Null when none is shown.
- `seller_url` (string | null, optional)
- `description` (string | null, optional)
- `discount_label` (string | null, optional): For example 49%OFF.
- `specifications` (array, optional)
- `can_add_to_cart` (boolean, optional): False when the page offers no way to buy the product read, as when it is out of stock.

## FAQ

### What does "Get ANA Mall product" do?

Read one product of ANA Mall (anamall.ana.co.jp), the shopping mall of ANA (ana.co.jp) in Japan, from its link or its id, as Search ANA Mall products returns them. Returns its name, price in yen, regular price and discount label when on sale, pictures, stock line, delivery cost and shipping date to a prefecture (Tokyo by default), rating, review count and first reviews, used label, brand, shop, coupons, description, specifications, category path and, for a product with sizes or colours, every variant with its id, price and stock. Pass the id of a variant to read that variant. A product that is no longer sold fails with a message. Texts are in Japanese.

### How do I automatically get ANA Mall product on ana.co.jp?

Ask an AI agent connected to Reduck to run reduck/ana.co.jp/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ana.co.jp/get-product

### Is there a ana.co.jp API to get ANA Mall product?

You do not need one. "Get ANA Mall product" drives the real ana.co.jp pages in a browser, so it works whether or not ana.co.jp offers an API for this.

### What information do I need to provide?

Optional: id, url, prefecture.

### What does it return?

It returns id, url, name, brand, price, coupon, images, rating, seller, coupons, details, notices, reviews, currency, delivery, ships_to, variants, condition, breadcrumb, list_price, seller_url, description, availability, review_count, discount_label, shipping_price, specifications, can_add_to_cart.

### Do I need to be logged in to ana.co.jp?

No. It only uses pages of ana.co.jp that are reachable without signing in.

### Does it change anything on ana.co.jp, or only read data?

It only reads. It looks things up on ana.co.jp and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ana.co.jp/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ana.co.jp/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ana.co.jp/get-product
