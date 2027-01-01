# Get ALEX AND ANI product

Automatically get ALEX AND ANI product on alexandani.com. Get one product of ALEX AND ANI (alexandani.com) from its link or its handle, as search-products and list_deals return them: name, brand, type, price and the struck-through price before a discount, the offer the page adds to the price (for example 15% OFF 1, 20% OFF 2), pictures, stock line, delivery line, every option (finish, size, letter) with its own price, stock, SKU and link, the same piece in other symbols or colours, the description, details and care sections, and the shop's promises. A link with ?variant= gives that option; without it, the option the page shows first. The page writes no stock line for a product in stock: availability is then the delivery line, and in_stock says it. Delivery is free from an amount only, so shipping_price is null. The shop shows no rating or review. country sets the delivery country and the currency, among those of the shop's picker (US, CA, GB, IE, AU, NZ); the shop takes no postcode. A link or handle with no product is refused.

- Site: alexandani.com
- Address: `reduck/alexandani.com/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alexandani.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alexandani.com/get-product
```

## Input

- `product` (string, required): The product's link (https://www.alexandani.com/products/<handle>, with or without ?variant=) or its handle, as search-products and list_deals return them.
- `country` (string, optional): Country code of the delivery, from the shop's country picker: US (default), CA, GB, IE, AU or NZ. Prices are then in that country's currency. Another country is refused.

## Output

- `url` (string, required): The product's page.
- `name` (string, required)
- `price` (number | null, required): The price now of the option shown, in currency.
- `coupon` (string | null, required): The offer of the page that price does not hold yet, in its words, for example 15% OFF 1, 20% OFF 2, 25% OFF 3+. Null when the page shows none.
- `images` (array, required): The pictures of the page's gallery, main one first.
- `rating` (number | null, required): Null: the shop shows no rating.
- `currency` (string | null, required): Null when price is null.
- `delivery` (string | null, required): The delivery line, for example Free shipping on all orders $85+!
- `ships_to` (string | null, required): The country the shop's picker shows for these prices, for example United States.
- `condition` (string | null, required): Null: the shop states no condition.
- `list_price` (number | null, required): The struck-through price beside price. Null when the page strikes none.
- `product_id` (string, required)
- `availability` (string | null, required): The stock line of the option shown (Sold Out, Hurry! Low inventory), else the delivery line: the page writes no line for a product in stock.
- `review_count` (integer | null, required): Null: the shop shows no review.
- `shipping_price` (number | null, required): Null: the page only says from which amount delivery is free.
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional): The badges on the picture, for example Sale or OUTLET.
- `handle` (string, optional): The product's id in links; get-product takes it.
- `details` (array, optional): The sections of the page, for example Product Details and Care Instructions.
- `in_stock` (boolean, optional): Whether the option shown can be bought.
- `variants` (array, optional): Every option of the product, with its own price and stock.
- `price_text` (string | null, optional)
- `variant_id` (string, optional): The option shown.
- `description` (string | null, optional)
- `price_notes` (array, optional): The lines the page writes around the price: promotions, or what the price is for (Starting at:).
- `product_type` (string | null, optional)
- `other_designs` (array, optional): The same piece with another symbol or colour, each a product of its own.
- `shop_promises` (array, optional): The shop's lines on delivery, guarantee and points.
- `list_price_text` (string | null, optional)
- `selected_options` (object, optional)

## FAQ

### What does "Get ALEX AND ANI product" do?

Get one product of ALEX AND ANI (alexandani.com) from its link or its handle, as search-products and list_deals return them: name, brand, type, price and the struck-through price before a discount, the offer the page adds to the price (for example 15% OFF 1, 20% OFF 2), pictures, stock line, delivery line, every option (finish, size, letter) with its own price, stock, SKU and link, the same piece in other symbols or colours, the description, details and care sections, and the shop's promises. A link with ?variant= gives that option; without it, the option the page shows first. The page writes no stock line for a product in stock: availability is then the delivery line, and in_stock says it. Delivery is free from an amount only, so shipping_price is null. The shop shows no rating or review. country sets the delivery country and the currency, among those of the shop's picker (US, CA, GB, IE, AU, NZ); the shop takes no postcode. A link or handle with no product is refused.

### How do I automatically get ALEX AND ANI product on alexandani.com?

Ask an AI agent connected to Reduck to run reduck/alexandani.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alexandani.com/get-product

### Is there a alexandani.com API to get ALEX AND ANI product?

You do not need one. "Get ALEX AND ANI product" drives the real alexandani.com pages in a browser, so it works whether or not alexandani.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country.

### What does it return?

It returns sku, url, gtin, name, brand, price, badges, coupon, handle, images, rating, details, currency, delivery, in_stock, ships_to, variants, condition, list_price, price_text, product_id, variant_id, description, price_notes, availability, product_type, review_count, other_designs, shop_promises, shipping_price, list_price_text, selected_options.

### Do I need to be logged in to alexandani.com?

No. It only uses pages of alexandani.com that are reachable without signing in.

### Does it change anything on alexandani.com, or only read data?

It only reads. It looks things up on alexandani.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alexandani.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alexandani.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alexandani.com/get-product
