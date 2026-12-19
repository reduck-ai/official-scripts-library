# Get Beliani.be product

Automatically get Beliani.be product on beliani.be. Read one product of the Belgian Beliani shop (beliani.be, in Dutch) from its page URL, as Search Beliani.be products gives it: name, article number, price in euros, struck-through price and discount, pictures, average rating and review count, stock line, estimated delivery, delivery cost as the page writes it ("Gratis"), the page's highlights, description, the options of the product (size, colour or fabric, each with the link to its own page and which one is shown), and the reviews the page shows. A link to a page that no longer exists fails with cause "not_found". When Beliani refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: beliani.be
- Address: `reduck/beliani.be/get-product`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/beliani.be/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/beliani.be/get-product
```

## Input

- `url` (string, required): The product page on beliani.be, for example https://www.beliani.be/bed-met-opbergruimte-boucle-gebroken-wit-90-x-200-cm-blagnac-654612.html, or its path.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): The price the page shows, in currency.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5, as the page writes it beside the stars.
- `currency` (string | null, required)
- `delivery` (string | null, required): The estimated delivery line, for example "Geschatte levering: 5 werkdagen, vermoedelijk op 28/12/2026 (maandag)".
- `condition` (string | null, required): Null: Beliani sells new products and states no condition.
- `availability` (string | null, required): The stock line, for example "Op voorraad: Verkrijgbaar".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says delivery is free; the amount when it gives one; else null.
- `sku` (string | null, optional)
- `options` (array, optional): The option lists of the page (size, then colour or fabric), each value with the link to its own product page.
- `reviews` (array, optional)
- `discount` (string | null, optional): The discount badge, for example "-33%".
- `shipping` (string | null, optional): The delivery cost as the page writes it, for example "Gratis".
- `highlights` (array, optional)
- `list_price` (number | null, optional): The struck-through price before the discount. Null when the page shows none.
- `description` (string | null, optional)

## FAQ

### What does "Get Beliani.be product" do?

Read one product of the Belgian Beliani shop (beliani.be, in Dutch) from its page URL, as Search Beliani.be products gives it: name, article number, price in euros, struck-through price and discount, pictures, average rating and review count, stock line, estimated delivery, delivery cost as the page writes it ("Gratis"), the page's highlights, description, the options of the product (size, colour or fabric, each with the link to its own page and which one is shown), and the reviews the page shows. A link to a page that no longer exists fails with cause "not_found". When Beliani refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get Beliani.be product on beliani.be?

Ask an AI agent connected to Reduck to run reduck/beliani.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beliani.be/get-product

### Is there a beliani.be API to get Beliani.be product?

You do not need one. "Get Beliani.be product" drives the real beliani.be pages in a browser, so it works whether or not beliani.be offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, price, images, rating, options, reviews, currency, delivery, discount, shipping, condition, highlights, list_price, description, availability, review_count, shipping_price.

### Do I need to be logged in to beliani.be?

No. It only uses pages of beliani.be that are reachable without signing in.

### Does it change anything on beliani.be, or only read data?

It only reads. It looks things up on beliani.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/beliani.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beliani.be/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/beliani.be/get-product
