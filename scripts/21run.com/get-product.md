# Get 21RUN product

Automatically get 21RUN product on 21run.com. Read one product of 21RUN (21run.com), the running shop, from its link or its id, as Search 21RUN products and List 21RUN deals return them. Returns its name, brand, item number, price, the price struck through with its label (UVP, the recommended price), the note on the lowest price of the last 30 days, the discount code the page shows and what it saves (coupon, not taken off price), pictures, stock line, delivery line and its price, every size with its stock, the other colors with their links, description, specifications and breadcrumb. A product is one color; its price is the same for all sizes. country reads the store that delivers to Germany, Austria, France, Sweden, Denmark, Ireland, Italy, Luxembourg, Portugal or Spain, each with its own prices, currency and language; without it, the store of the link is used, or the German one for an id. The shop takes no postcode. shipping_price is 0 when the page says delivery is free and null when it says nothing, as for cheap products that pay delivery below a minimum order, or in the store for Europe, where it depends on the country. The shop shows no product ratings or reviews. A product the shop no longer has fails with cause not_found.

- Site: 21run.com
- Address: `reduck/21run.com/get-product`
- Updated: 2027-01-02 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/21run.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/21run.com/get-product
```

## Input

- `id` (string, optional): Product id, as search-products and list_deals return it, for example 738891. Give url or id.
- `url` (string, optional): Link of the product page. Give url or id.
- `country` (string, optional): Country to deliver to, as a code: DE, AT, FR, SE, DK, IE, IT, LU, PT or ES. Austria is served by the German store, and the last five by the store the site calls Europe. Default: the store of url, else DE.

## Output

- `id` (string, required)
- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `color` (string | null, required): The color of this product when the page offers several. With one color, specifications gives it.
- `price` (number | null, required)
- `sizes` (array, required)
- `colors` (array, required): The colors the page offers, this one included. Empty when there is only one.
- `coupon` (string | null, required): The discount code the page shows and what it saves, in its words. price never includes it. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Null: the shop shows no product rating.
- `currency` (string | null, required)
- `delivery` (string | null, required): The page's delivery line. Null when the product cannot be ordered.
- `ships_to` (string | null, required): The country the page names, in its words: Deutschland, France, Sverige, Denmark or Europe.
- `condition` (string | null, required): Null: the page states none.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The price struck through beside price. Null when none is.
- `price_note` (string | null, required): The page's note on the price, for example the lowest price of the last 30 days.
- `promotions` (array, required): Every offer shown under the price, those of coupon included.
- `description` (string | null, required)
- `availability` (string | null, required): The page's stock line, for example Auf Lager, else its delivery line.
- `review_count` (integer | null, required): Null: the shop shows no product reviews.
- `shipping_label` (string | null, required): The page's words on the delivery price, for example Kostenloser Versand.
- `shipping_price` (number | null, required): 0 when the page says delivery is free. Null when it gives no price, and in the store for Europe, where it depends on the country.
- `specifications` (array, required)
- `list_price_label` (string | null, required): The page's word before list_price, for example UVP (recommended retail price).

## FAQ

### What does "Get 21RUN product" do?

Read one product of 21RUN (21run.com), the running shop, from its link or its id, as Search 21RUN products and List 21RUN deals return them. Returns its name, brand, item number, price, the price struck through with its label (UVP, the recommended price), the note on the lowest price of the last 30 days, the discount code the page shows and what it saves (coupon, not taken off price), pictures, stock line, delivery line and its price, every size with its stock, the other colors with their links, description, specifications and breadcrumb. A product is one color; its price is the same for all sizes. country reads the store that delivers to Germany, Austria, France, Sweden, Denmark, Ireland, Italy, Luxembourg, Portugal or Spain, each with its own prices, currency and language; without it, the store of the link is used, or the German one for an id. The shop takes no postcode. shipping_price is 0 when the page says delivery is free and null when it says nothing, as for cheap products that pay delivery below a minimum order, or in the store for Europe, where it depends on the country. The shop shows no product ratings or reviews. A product the shop no longer has fails with cause not_found.

### How do I automatically get 21RUN product on 21run.com?

Ask an AI agent connected to Reduck to run reduck/21run.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/21run.com/get-product

### Is there a 21run.com API to get 21RUN product?

You do not need one. "Get 21RUN product" drives the real 21run.com pages in a browser, so it works whether or not 21run.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, sku, url, name, brand, color, price, sizes, colors, coupon, images, rating, currency, delivery, ships_to, condition, breadcrumb, list_price, price_note, promotions, description, availability, review_count, shipping_label, shipping_price, specifications, list_price_label.

### Do I need to be logged in to 21run.com?

No. It only uses pages of 21run.com that are reachable without signing in.

### Does it change anything on 21run.com, or only read data?

It only reads. It looks things up on 21run.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/21run.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/21run.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/21run.com/get-product
