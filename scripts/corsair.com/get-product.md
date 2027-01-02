# Get Corsair product

Automatically get Corsair product on corsair.com. Get one product of Corsair's own shop (corsair.com) from its link or its SKU, as Search Corsair products gives them: name, price, struck-through price, currency, pictures, stock line, shipping and delivery or backorder line, returns line, badges, description, specs, the choices of the product (colour, layout, size) with each variant's price and page, the contents of a bundle, and the products sold at a discount when bought together with it. country sets the store, with its language, currency and prices; without it, the store of the link, else Germany. Corsair takes no postcode. price is null for a product that Corsair lists without selling it in the store. Corsair's pages show no rating and no review. A product the store does not have fails with an error that says so.

- Site: corsair.com
- Address: `reduck/corsair.com/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/corsair.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/corsair.com/get-product
```

## Input

- `product` (string, required): The product link, as Search Corsair products gives it, or the SKU (CH-911911E-DE).
- `country` (string, optional): The country to deliver to, as a two-letter code (DE, FR, GB, US, CH, SE, JP). It sets the store, its language, currency and prices. An EU country with no store of its own (NL, AT, BE) gets the Europe store. When omitted: the store of the link, else DE. A store can lack a product that another one sells.

## Output

- `sku` (string, required): Corsair's article code; Get Corsair product takes it.
- `url` (string, required): The product's page in the store; Get Corsair product takes it.
- `name` (string, required)
- `price` (number | null, optional): The price shown, in currency. Null when Corsair does not sell the product in this store: it then shows none.
- `specs` (array, optional)
- `badges` (array, optional): The badges of the product as the shop's data writes them, for example BESTSELLER or NEW.
- `coupon` (string | null, optional): Null: Corsair shows no coupon on its products.
- `images` (array, optional): The pictures of the page's gallery, main one first.
- `rating` (number | null, optional): Null: Corsair's pages show no rating.
- `options` (array, optional): The choices of the product (colour, layout), as the shop's data names them.
- `returns` (string | null, optional): The returns line of the page.
- `currency` (string | null, optional): ISO 4217 code of price. Null when price is null.
- `delivery` (string | null, optional): The shipping line and the delivery or backorder line of the page, in the store's language.
- `ships_to` (string | null, optional): The location the store is set to, as the site's location picker names it, for example "Deutschland".
- `variants` (array, optional): Each version of the product, this one included, with its own page.
- `condition` (string | null, optional): The state that a refurbished product's name gives, for example "Refurbished". Null for a new product.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price, in currency. Null when there is none.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the page ("Auf Lager"), else its delivery or backorder line, in the store's language. Null when the page shows neither.
- `max_quantity` (integer | null, optional)
- `review_count` (integer | null, optional): Null: Corsair's pages show no review.
- `stock_status` (string, optional): The shop's own stock status, for example IN_STOCK (backorders included) or OUT_OF_STOCK.
- `bundle_offers` (array, optional): Other products sold at a discount when bought together with this one; 100 percent is a free gift. Some may be out of stock in the store.
- `promo_message` (string | null, optional): The promotion the shop attaches to the product, in the store's language.
- `shipping_price` (number | null, optional): 0 when the page says that shipping is free for the item. Null when it shows no shipping line.
- `bundle_contents` (array, optional): The products of a bundle. Empty for a single product.

## FAQ

### What does "Get Corsair product" do?

Get one product of Corsair's own shop (corsair.com) from its link or its SKU, as Search Corsair products gives them: name, price, struck-through price, currency, pictures, stock line, shipping and delivery or backorder line, returns line, badges, description, specs, the choices of the product (colour, layout, size) with each variant's price and page, the contents of a bundle, and the products sold at a discount when bought together with it. country sets the store, with its language, currency and prices; without it, the store of the link, else Germany. Corsair takes no postcode. price is null for a product that Corsair lists without selling it in the store. Corsair's pages show no rating and no review. A product the store does not have fails with an error that says so.

### How do I automatically get Corsair product on corsair.com?

Ask an AI agent connected to Reduck to run reduck/corsair.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/corsair.com/get-product

### Is there a corsair.com API to get Corsair product?

You do not need one. "Get Corsair product" drives the real corsair.com pages in a browser, so it works whether or not corsair.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country.

### What does it return?

It returns sku, url, name, price, specs, badges, coupon, images, rating, options, returns, currency, delivery, ships_to, variants, condition, breadcrumb, list_price, price_text, description, availability, max_quantity, review_count, stock_status, bundle_offers, promo_message, shipping_price, bundle_contents.

### Do I need to be logged in to corsair.com?

No. It only uses pages of corsair.com that are reachable without signing in.

### Does it change anything on corsair.com, or only read data?

It only reads. It looks things up on corsair.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/corsair.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/corsair.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/corsair.com/get-product
