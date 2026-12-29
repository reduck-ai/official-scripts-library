# Search ABC-MART products

Automatically search ABC-MART products on abc-mart.net. Search ABC-MART (abc-mart.net), the Japanese shoe shop, by free text, brand or product code, with its sort orders and filters: gender, brand, category, shoe size, clothing size, colour, material, price range, sale products only, and sold-out products included. Returns one page of up to 60 products (limit keeps the first ones), with the total and has_next_page. Each has its id and URL (Get ABC-MART product takes both), name, full name with its colour, brand, gender, price in yen with tax, the price before the discount and discount label when reduced, badges such as NEW, SALE or GOOD PRICE, labels such as waterproof or excluded from coupons, coupon when the card says a coupon takes the product, and picture. Coupons on a whole order, which the shop announces on its campaign pages only, are not on the cards and not returned. Each colour of a model is a product of its own. Cards show no stock line, delivery or rating: Get ABC-MART product gives them. ABC-MART shows at most 17 pages (about 1,000 products): narrow a wider search with the filters. An empty list means ABC-MART found nothing, or the page is after the last one. The products of its GRAND STAGE store are not included. Texts are in Japanese, so search in Japanese or by brand name.

- Site: abc-mart.net
- Address: `reduck/abc-mart.net/search-products`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abc-mart.net/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abc-mart.net/search-products
```

## Input

- `query` (string, required): Free text, a brand name or a product code, e.g. スニーカー, new balance 996, 7194010001046. Japanese and unaccented Latin characters only.
- `page` (integer, optional): Result page, 60 products each. has_next_page says when to stop.
- `sort` (string, optional): The site's sort orders: 新着順 (its default), おすすめ順, 人気順, 割引率が高い順, 価格が安い順, 価格が高い順.
- `brand` (string, optional): Exact brand name as the site writes it on its products, capitals included, e.g. NIKE, New Balance, adidas, VANS, HAWKINS.
- `color` (string, optional): A colour of the site's filter: black, grey, beige, red, purple, green, orange, gold, pattern, brown, white, blue, pink, khaki, yellow, silver, multicolour, other.
- `limit` (integer, optional): Keep only the first products of the page. Omit for the full page.
- `gender` (string, optional): メンズ, レディース or キッズ・ジュニア.
- `on_sale` (boolean, optional): Only sale products (セール商品のみ).
- `category` (string, optional): A category of the site, in Japanese, or a path to a narrower one with >, e.g. スニーカー, スニーカー>ローカットスニーカー, スポーツシューズ>ランニングシューズ, サンダル, ブーツ, ウェア.
- `material` (string, optional): A material of the site's filter: leather, synthetic leather, synthetic fibre, synthetic resin, rubber, cotton, polyester, polyurethane, rayon, nylon, acrylic.
- `price_max` (integer, optional): Maximum price in yen.
- `price_min` (integer, optional): Minimum price in yen.
- `shoe_size` (number, optional): Shoe size in centimetres, e.g. 24.5.
- `clothing_size` (string, optional): Size of clothes and goods, as the site writes it. ﾌﾘｰ is one size. Not together with shoe_size.
- `include_sold_out` (boolean, optional): Also list products that are sold out. The site leaves them out by default.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required)
- `complete` (boolean, required): False when limit left out products that the page shows.
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search ABC-MART products" do?

Search ABC-MART (abc-mart.net), the Japanese shoe shop, by free text, brand or product code, with its sort orders and filters: gender, brand, category, shoe size, clothing size, colour, material, price range, sale products only, and sold-out products included. Returns one page of up to 60 products (limit keeps the first ones), with the total and has_next_page. Each has its id and URL (Get ABC-MART product takes both), name, full name with its colour, brand, gender, price in yen with tax, the price before the discount and discount label when reduced, badges such as NEW, SALE or GOOD PRICE, labels such as waterproof or excluded from coupons, coupon when the card says a coupon takes the product, and picture. Coupons on a whole order, which the shop announces on its campaign pages only, are not on the cards and not returned. Each colour of a model is a product of its own. Cards show no stock line, delivery or rating: Get ABC-MART product gives them. ABC-MART shows at most 17 pages (about 1,000 products): narrow a wider search with the filters. An empty list means ABC-MART found nothing, or the page is after the last one. The products of its GRAND STAGE store are not included. Texts are in Japanese, so search in Japanese or by brand name.

### How do I automatically search ABC-MART products on abc-mart.net?

Ask an AI agent connected to Reduck to run reduck/abc-mart.net/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abc-mart.net/search-products

### Is there a abc-mart.net API to search ABC-MART products?

You do not need one. "Search ABC-MART products" drives the real abc-mart.net pages in a browser, so it works whether or not abc-mart.net offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brand, color, limit, gender, on_sale, category, material, price_max, price_min, shoe_size, clothing_size, include_sold_out.

### What does it return?

It returns url, page, items, query, total, complete, currency, has_next_page.

### Do I need to be logged in to abc-mart.net?

No. It only uses pages of abc-mart.net that are reachable without signing in.

### Does it change anything on abc-mart.net, or only read data?

It only reads. It looks things up on abc-mart.net and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abc-mart.net/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abc-mart.net/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abc-mart.net/search-products
