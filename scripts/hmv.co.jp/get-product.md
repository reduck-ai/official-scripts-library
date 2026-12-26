# Get HMV&BOOKS online product

Automatically get HMV&BOOKS online product on hmv.co.jp. Read one product of HMV&BOOKS online (hmv.co.jp, Japan: music, films, books, games, goods, new and used) from its URL or its id, as Search HMV&BOOKS online products returns it. Returns its name, artist or author, price in yen with the label the page gives it, price before the discount, bundle price (まとめ買い価格), price of used copies, pictures, stock and dispatch line, rating, review count and the reviews the page shows, condition for used items, format, points, campaigns, specifications, track list and description. When the page shows a member price (会員価格), price is that one: it needs a free HMV account, and an order without an account pays list_price. The page names no delivery price and no delivery place, so these are null. A product that no longer exists fails with cause "not_found". Texts are in Japanese. HMV shows its store to browsers in Japan only.

- Site: hmv.co.jp
- Address: `reduck/hmv.co.jp/get-product`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hmv.co.jp/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hmv.co.jp/get-product
```

## Input

- `id` (string, optional): The product id (HMV's SKU), the number at the end of its URL, e.g. 10137758. Used when url is not given.
- `url` (string, optional): The product page URL, as Search HMV&BOOKS online products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page highlights, in yen, tax included: the member price (会員価格) when there is one, the used price (中古価格) for a used item, else the price (価格). Null when the item has no price of its own.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no home delivery line.
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `condition` (string | null, required): The state of a used item, e.g. 中古:盤質A. Null for a new one.
- `availability` (string | null, required): The stock and dispatch line, e.g. 13時までのご注文で即日出荷.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price, only a link to the help.
- `notes` (array, optional)
- `artist` (string | null, optional)
- `badges` (array, optional)
- `format` (string | null, optional)
- `points` (array, optional)
- `edition` (string | null, optional)
- `reviews` (array, optional): The reviews the page shows, up to three.
- `sections` (array, optional): The text sections of the page: description, contents, track list, extras.
- `used_url` (string | null, optional)
- `campaigns` (array, optional)
- `new_price` (number | null, optional): For a used item, the price of a new copy (新品価格) its page gives for reference.
- `categories` (array, optional)
- `list_price` (number | null, optional): The regular price (価格) when a lower member price is shown; an order without an HMV account pays it.
- `used_price` (number | null, optional): The lowest price of used copies, when HMV has some.
- `price_label` (string | null, optional): The label of price, e.g. 会員価格.
- `release_date` (string | null, optional)
- `discount_label` (string | null, optional)
- `specifications` (object, optional)
- `multi_buy_label` (string | null, optional)
- `multi_buy_price` (number | null, optional): The price when bought with other items of its campaign (まとめ買い価格).
- `list_price_label` (string | null, optional)

## FAQ

### What does "Get HMV&BOOKS online product" do?

Read one product of HMV&BOOKS online (hmv.co.jp, Japan: music, films, books, games, goods, new and used) from its URL or its id, as Search HMV&BOOKS online products returns it. Returns its name, artist or author, price in yen with the label the page gives it, price before the discount, bundle price (まとめ買い価格), price of used copies, pictures, stock and dispatch line, rating, review count and the reviews the page shows, condition for used items, format, points, campaigns, specifications, track list and description. When the page shows a member price (会員価格), price is that one: it needs a free HMV account, and an order without an account pays list_price. The page names no delivery price and no delivery place, so these are null. A product that no longer exists fails with cause "not_found". Texts are in Japanese. HMV shows its store to browsers in Japan only.

### How do I automatically get HMV&BOOKS online product on hmv.co.jp?

Ask an AI agent connected to Reduck to run reduck/hmv.co.jp/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hmv.co.jp/get-product

### Is there a hmv.co.jp API to get HMV&BOOKS online product?

You do not need one. "Get HMV&BOOKS online product" drives the real hmv.co.jp pages in a browser, so it works whether or not hmv.co.jp offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, notes, price, artist, badges, format, images, points, rating, edition, reviews, currency, delivery, sections, ships_to, used_url, campaigns, condition, new_price, categories, list_price, used_price, price_label, availability, release_date, review_count, discount_label, shipping_price, specifications, multi_buy_label, multi_buy_price, list_price_label.

### Do I need to be logged in to hmv.co.jp?

No. It only uses pages of hmv.co.jp that are reachable without signing in.

### Does it change anything on hmv.co.jp, or only read data?

It only reads. It looks things up on hmv.co.jp and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hmv.co.jp/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hmv.co.jp/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hmv.co.jp/get-product
