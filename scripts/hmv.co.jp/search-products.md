# Search HMV&BOOKS online products

Automatically search HMV&BOOKS online products on hmv.co.jp. Search HMV&BOOKS online (hmv.co.jp, Japan: music, films, books, games, goods, new and used) by free text, or by barcode for CDs and discs, with its sort orders and filters: category, format, features, price range, products on sale now and free delivery. Returns one page of 20, 40 or 60 results: id and URL (Get HMV&BOOKS online product takes both), name, artist or author, price in yen with its label, price before the discount, bundle price, price of used copies, picture, rating, review count, format, release date and badges, with the total and has_next_page. When a card shows a member price (会員価格), price is that one: it needs a free HMV account, and an order without an account pays list_price. A card shows no stock line except when the product is no longer sold; Get HMV&BOOKS online product gives it. An empty list means HMV found nothing, or the page is after the last one. Texts are in Japanese, so search in Japanese for the best results. HMV shows its store to browsers in Japan only.

- Site: hmv.co.jp
- Address: `reduck/hmv.co.jp/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hmv.co.jp/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hmv.co.jp/search-products
```

## Input

- `query` (string, required): Free-text search words: a title, an artist, an author, or the barcode (JAN) of a disc.
- `page` (integer, optional): Result page.
- `sort` (string, optional): Sort order: オススメ (recommended), ベストセラー, 発売日 新しい順, 発売日 古い順, 価格 安い順, 価格 高い順, レビュー数 多い順, レビュー評価 高い順, 人物・団体 A- or Z-, タイトル A- or Z-.
- `formats` (array, optional): Keep these formats: CD, CD single, SACD, SHM-CD, Blu-spec CD2, Hi Quality CD, DVD, DVD audio, Blu-ray, Blu-ray audio, LP record, LaserDisc, 12-inch, 7-inch, UMD, VHS, cassette.
- `category` (string, optional): Category: everything, books and magazines, music, films and TV, anime, goods, games, Loppi picks, classical, products that also have used copies.
- `features` (array, optional): Keep products with these marks: limited edition, Japanese edition, import, with an extra, with a DVD, with a Blu-ray, paper sleeve, box set, special edition, audio sample, video clip, has reviews, has used copies, without discontinued ones, HMV and Loppi only, HMV only, Loppi only, HMV's own extra, famous recording, masterpiece, popular, bestseller.
- `max_price` (integer, optional): Highest price in yen, on HMV's regular price.
- `min_price` (integer, optional): Lowest price in yen, on HMV's regular price.
- `page_size` (integer, optional): Results a page.
- `on_sale_now` (boolean, optional): Only products that can be ordered now (販売中).
- `free_delivery` (boolean, optional): Only products HMV marks as free delivery (送料無料).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "Search HMV&BOOKS online products" do?

Search HMV&BOOKS online (hmv.co.jp, Japan: music, films, books, games, goods, new and used) by free text, or by barcode for CDs and discs, with its sort orders and filters: category, format, features, price range, products on sale now and free delivery. Returns one page of 20, 40 or 60 results: id and URL (Get HMV&BOOKS online product takes both), name, artist or author, price in yen with its label, price before the discount, bundle price, price of used copies, picture, rating, review count, format, release date and badges, with the total and has_next_page. When a card shows a member price (会員価格), price is that one: it needs a free HMV account, and an order without an account pays list_price. A card shows no stock line except when the product is no longer sold; Get HMV&BOOKS online product gives it. An empty list means HMV found nothing, or the page is after the last one. Texts are in Japanese, so search in Japanese for the best results. HMV shows its store to browsers in Japan only.

### How do I automatically search HMV&BOOKS online products on hmv.co.jp?

Ask an AI agent connected to Reduck to run reduck/hmv.co.jp/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hmv.co.jp/search-products

### Is there a hmv.co.jp API to search HMV&BOOKS online products?

You do not need one. "Search HMV&BOOKS online products" drives the real hmv.co.jp pages in a browser, so it works whether or not hmv.co.jp offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, formats, category, features, max_price, min_price, page_size, on_sale_now, free_delivery.

### What does it return?

It returns url, page, items, query, total, currency, has_next_page.

### Do I need to be logged in to hmv.co.jp?

No. It only uses pages of hmv.co.jp that are reachable without signing in.

### Does it change anything on hmv.co.jp, or only read data?

It only reads. It looks things up on hmv.co.jp and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hmv.co.jp/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hmv.co.jp/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hmv.co.jp/search-products
