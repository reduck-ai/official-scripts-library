# Get Xiaomi product

Automatically get Xiaomi product on mi.com. Get one product of the Xiaomi UK store with every variant, its price in pounds and whether it can be bought.

- Site: mi.com
- Address: `reduck/mi.com/get-product`
- Updated: 2026-12-14 (v6)
- Author: Reduck AI (reduck)

## About

Give a product slug or link. Each variant has an item id that you can give to Add to Xiaomi UK cart. You also get the option lists, such as colour, and the most you can order. An unknown product fails with an error that says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mi.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mi.com/get-product
```

## Input

- `product` (string, required): The product's slug (the slug of Search Xiaomi products, e.g. redmi-buds-5-pro) or its product link on mi.com/uk, /de, /fr, /it or /es. A link names its own store.
- `store` (string, optional): The Xiaomi store of a slug: uk (mi.com/uk, pounds), de (Germany), fr (France), it (Italy) or es (Spain), in euros. Default uk. With a link, leave it out or give the link's store.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `slug` (string, required)
- `price` (number | null, required): The price the page shows first: that of the variant it selects when it opens. Each variant has its own price.
- `images` (array, required): The pictures of the selected variant, main one first.
- `variants` (array, required)
- `store` (string, optional): The store read: uk, de, fr, it or es.
- `rating` (number | null, optional): Average review score out of 5. Null when no one reviewed it.
- `options` (array, optional)
- `currency` (string, optional): GBP for uk, EUR for the other stores.
- `delivery` (string | null, optional): The text of the store's delivery box on the page, in its words, e.g. "Lieferung in 2–5 Werktagen." with its lines for large items, or the UK's "Free for orders over £59".
- `condition` (string | null, optional): Null: the store sells new items and its buy page shows no condition.
- `product_id` (string | null, optional)
- `availability` (string | null, optional): The stock line of the selected variant, in the page's words. Null when the page shows none.
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): The selected variant's: 0 when its tips say delivery is free, null when the page shows no delivery price.
- `selected_item_id` (string | null, optional): The variant the page selects when it opens. price, images, availability and shipping_price are this variant's.

## FAQ

### What does "Get Xiaomi product" do?

Get one product of the Xiaomi store of the UK, Germany, France, Italy or Spain from its product link (mi.com/uk, /de, /fr, /it, /es), or from its slug and store (the UK by default). It gives the product as its buy page shows it, in the store's currency (GBP or EUR): name, link, rating and review count, the store's delivery text, its option lists (colour, storage), and every variant with its item id, price, struck-through price, recommended retail price, whether it can be bought, its stock line in the page's words (the sold-out or low-stock line), its tips (such as free delivery), shipping_price, the most that can be ordered and an image. The top-level price, pictures, availability and shipping_price are those of the variant the page selects first. An unknown product fails with an error that says so.

### How do I automatically get Xiaomi product on mi.com?

Ask an AI agent connected to Reduck to run reduck/mi.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mi.com/get-product

### Is there a mi.com API to get Xiaomi product?

You do not need one. "Get Xiaomi product" drives the real mi.com pages in a browser, so it works whether or not mi.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: store.

### What does it return?

It returns url, name, slug, price, store, images, rating, options, currency, delivery, variants, condition, product_id, availability, review_count, shipping_price, selected_item_id.

### Do I need to be logged in to mi.com?

No. It only uses pages of mi.com that are reachable without signing in.

### Does it change anything on mi.com, or only read data?

It only reads. It looks things up on mi.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mi.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mi.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mi.com/get-product
