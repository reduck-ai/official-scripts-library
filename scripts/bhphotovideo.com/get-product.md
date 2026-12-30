# Get B&H product

Automatically get B&H product on bhphotovideo.com. Get one B&H Photo Video product: name, price, availability, rating and options.

- Site: bhphotovideo.com
- Address: `reduck/bhphotovideo.com/get-product`
- Updated: 2026-12-28 (v12)
- Author: Reduck AI (reduck)

## About

Use it to check a camera or electronics product before you buy. You get the name, price, availability, rating, brand and images. Each option, such as capacity, color or kit, comes with its own item id. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bhphotovideo.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bhphotovideo.com/get-product
```

## Input

- `product` (string, required): B&H item id (for example 1948568, with or without its suffix) or a product page link.
- `country` (string, optional): A country code (NL) for delivery outside the US, from the countries B&H's shipping calculator lists. zipCode is then not used. For Puerto Rico, give its zipCode.
- `zipCode` (string, optional): A US ZIP code to deliver to, Puerto Rico's included (00901). Without it, B&H picks a place from the browser's address.

## Output

- `id` (string, required): B&H item id, for example 1948568-REG.
- `url` (string, required)
- `name` (string | null, required)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price to pay without the coupon. Null when the page shows none, as for a price B&H gives only in the cart.
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words: a coupon (Clip Coupon - Save $5.00, or $29.90 coupon applied in cart when B&H takes it off in the cart by itself), a quantity discount or a mail-in rebate, separated by a semicolon. price never includes it. Null when the page shows none.
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string, optional)
- `currency` (string | null, optional): The currency of price, as a code: USD. Null when price is null.
- `delivery` (string | null, optional): The delivery line of the page, as B&H writes it, with its date, place and condition. For another country, or a ZIP code only the shipping calculator takes, its first option with its time and cost (DHL Global Mail 8-10 Business Days $16.00). Null when it shows none.
- `ships_to` (string | null, optional): The place B&H names for the delivery, in its words, for example State College, PA, GERMANY or zip code 00901. Null when the page names none, as for a visitor outside the US who gives no place.
- `variants` (array, optional)
- `available` (boolean | null, optional)
- `bh_number` (string | null, optional)
- `condition` (string | null, optional): The condition B&H gives a used, open box or refurbished item, for example 10 Good as new. Null for a new one.
- `list_price` (number | null, optional): Price before discount, when the page shows one.
- `mfr_number` (string | null, optional)
- `availability` (string | null, optional): The stock line of the page, for example In Stock or Special Order, else its delivery line. Null when it shows neither.
- `review_count` (integer | null, optional)
- `stock_status` (string | null, optional)
- `shipping_price` (number | null, optional): What the delivery of the delivery line adds to price, in US dollars. 0 when B&H delivers the item free with no condition. Null when the page gives no delivery price, or free delivery only from a minimum order.

## FAQ

### What does "Get B&H product" do?

Read one B&H Photo Video product page from its B&H item id or link: name, price, availability, condition, delivery, rating, brand, images and the options (capacity, color, kit) with their item ids. The price is null when B&H does not show it on the page. zipCode sets a US delivery place, Puerto Rico included; country sets a delivery outside the US, with its first shipping option and cost. ships_to is the delivery place as B&H names it.

### How do I automatically get B&H product on bhphotovideo.com?

Ask an AI agent connected to Reduck to run reduck/bhphotovideo.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bhphotovideo.com/get-product

### Is there a bhphotovideo.com API to get B&H product?

You do not need one. "Get B&H product" drives the real bhphotovideo.com pages in a browser, so it works whether or not bhphotovideo.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country, zipCode.

### What does it return?

It returns id, url, gtin, name, brand, price, coupon, images, rating, seller, currency, delivery, ships_to, variants, available, bh_number, condition, list_price, mfr_number, availability, review_count, stock_status, shipping_price.

### Do I need to be logged in to bhphotovideo.com?

No. It only uses pages of bhphotovideo.com that are reachable without signing in.

### Does it change anything on bhphotovideo.com, or only read data?

It only reads. It looks things up on bhphotovideo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bhphotovideo.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bhphotovideo.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bhphotovideo.com/get-product
