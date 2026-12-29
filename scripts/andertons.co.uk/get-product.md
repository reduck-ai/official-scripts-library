# Get Andertons product

Automatically get Andertons product on andertons.co.uk. Read one product page of Andertons Music Co. (andertons.co.uk) from its link: name, brand, SKU, price and price before a discount in pounds, pictures, stock line with the stock of the Guildford store and of the warehouse, delivery line with its date and its price in the UK, condition of second hand and B-stock products, description, colours, sizes and other options with the link of each, bundles, rating with its breakdown, and the latest reviews the page shows (up to 5). A link that is gone, that opens another page or that is a list of products is refused with an error that says so. For a product sold at several values, such as a gift voucher, price is the first one the page shows.

- Site: andertons.co.uk
- Address: `reduck/andertons.co.uk/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/andertons.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/andertons.co.uk/get-product
```

## Input

- `url` (string, required): The product's page on andertons.co.uk, as url of Search Andertons products gives it, or its path alone (/vic-firth-5a/).

## Output

- `id` (string, required): The product's SKU, as Search Andertons products gives it.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price, as the promotion line says it, for example Get £45 Cashback Until January 13th 2027! or 4 For 3 On Tone City & Landlord FX Pedals!. Null when the page shows none, as for a free gift or a saving already in price.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The UK delivery line, followed by the delivery date, or by what the page says when the product is not in stock.
- `ships_to` (string | null, required): The place the delivery line names.
- `condition` (string | null, required): For example Second Hand - Loved, or B Stock. Null when the page states no condition.
- `availability` (string | null, required): The stock line, for example 2 In Stock, Preorder Now, Out of Stock or Downloadable.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): UK delivery, in pounds: 0 when the page says it is free for this product, else the lowest price it gives (UK Delivery - From £5.99 is 5.99). Null when the page shows none, as for a download.
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `bundles` (array, optional)
- `options` (array, optional): The colours, sizes or values the page offers. A value with a link is a product of its own.
- `reviews` (array | null, optional): The latest reviews, as the page first shows them. Null when they did not load.
- `summary` (string | null, optional): The short line under the name. Null when the page shows none.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price before the discount. Null when the page shows none.
- `price_text` (string | null, optional): The price as the page writes it, a range for a product sold at several values.
- `product_id` (string | null, optional)
- `promo_text` (string | null, optional): The promotion line above the name, whatever its kind.
- `description` (string | null, optional)
- `saving_text` (string | null, optional)
- `stock_store` (string | null, optional)
- `badge_images` (array, optional)
- `delivery_note` (string | null, optional)
- `stock_warehouse` (string | null, optional)
- `rating_breakdown` (object | null, optional): The number of ratings of each star, for example {"5_star": 5}.
- `delivery_estimate` (string | null, optional)
- `promotion_details` (array, optional): The offer boxes of the page, as they read: how to claim a cashback, a free gift, an extended warranty.

## FAQ

### What does "Get Andertons product" do?

Read one product page of Andertons Music Co. (andertons.co.uk) from its link: name, brand, SKU, price and price before a discount in pounds, pictures, stock line with the stock of the Guildford store and of the warehouse, delivery line with its date and its price in the UK, condition of second hand and B-stock products, description, colours, sizes and other options with the link of each, bundles, rating with its breakdown, and the latest reviews the page shows (up to 5). A link that is gone, that opens another page or that is a list of products is refused with an error that says so. For a product sold at several values, such as a gift voucher, price is the first one the page shows.

### How do I automatically get Andertons product on andertons.co.uk?

Ask an AI agent connected to Reduck to run reduck/andertons.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/andertons.co.uk/get-product

### Is there a andertons.co.uk API to get Andertons product?

You do not need one. "Get Andertons product" drives the real andertons.co.uk pages in a browser, so it works whether or not andertons.co.uk offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, name, brand, price, coupon, images, rating, bundles, options, reviews, summary, currency, delivery, ships_to, condition, breadcrumb, list_price, price_text, product_id, promo_text, description, saving_text, stock_store, availability, badge_images, review_count, delivery_note, shipping_price, stock_warehouse, rating_breakdown, delivery_estimate, promotion_details.

### Do I need to be logged in to andertons.co.uk?

No. It only uses pages of andertons.co.uk that are reachable without signing in.

### Does it change anything on andertons.co.uk, or only read data?

It only reads. It looks things up on andertons.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/andertons.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/andertons.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/andertons.co.uk/get-product
