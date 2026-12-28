# Get Desigual product

Automatically get Desigual product on desigual.com. Read one product of the online store of Desigual (desigual.com) from its link or its id, as Search Desigual products returns them. Returns name, price and currency, price before the discount, discount, lowest price of the last 30 days when the store gives it, sale label, pictures, colour, every size with whether it can be bought, the other colours with their links, description, composition, model's height and size, category, and the delivery and returns lines of the page. coupon is the lower price that members get, when the page shows one, as during the private sales. availability is the page's stock line when the product is sold out; otherwise the page shows no stock line and it is the delivery line. The store gives free delivery from a minimum order, so shipping_price is null. The store shows no ratings and no reviews. country reads the product in the store of another country in Desigual's country picker, with its price, currency and language; without it, the store of the link is used, or Spain. A product the store does not have fails with cause not_found, and so does a link that the store sends to another product.

- Site: desigual.com
- Address: `reduck/desigual.com/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/desigual.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/desigual.com/get-product
```

## Input

- `id` (string, optional): Product code, for example 26WWVK512000. Give url or id.
- `url` (string, optional): Link of the product page on desigual.com. Give url or id.
- `country` (string, optional): Country code (FR) of the store to read, from Desigual's country picker. Default: the store of the link, else Spain (ES). IC is the Canary Islands.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price without an account.
- `images` (array, required)
- `currency` (string | null, required)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `label` (string | null, optional): The label above the name, for example Special Prices or Outlet.
- `coupon` (string | null, optional): The lower price that members of the store get, in the words of the page, for example 69,96 € Para miembros: the shopper registers or signs in to pay it. Null when the page shows none.
- `rating` (number | null, optional): Null: the store shows no ratings.
- `options` (array, optional): The colour and size pickers of the page.
- `returns` (string | null, optional)
- `category` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional): The country selected in the store's country picker, in its words.
- `condition` (string | null, optional): Null: the page states no condition.
- `master_id` (string | null, optional): The code all colours of the product share.
- `list_price` (number | null, optional): The original price, before the discount. Null when the product is not reduced.
- `model_size` (string | null, optional)
- `composition` (object, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The page's stock line when the product is sold out, else its delivery line.
- `model_height` (string | null, optional)
- `review_count` (integer | null, optional): Null: the store shows no reviews.
- `discount_label` (string | null, optional): The discount from the original price, for example -30%.
- `shipping_price` (number | null, optional): Null: the page gives free delivery from a minimum order, and no delivery price.
- `lowest_price_30_days` (number | null, optional): The figure the store gives beside the discount, when it gives one.

## FAQ

### What does "Get Desigual product" do?

Read one product of the online store of Desigual (desigual.com) from its link or its id, as Search Desigual products returns them. Returns name, price and currency, price before the discount, discount, lowest price of the last 30 days when the store gives it, sale label, pictures, colour, every size with whether it can be bought, the other colours with their links, description, composition, model's height and size, category, and the delivery and returns lines of the page. coupon is the lower price that members get, when the page shows one, as during the private sales. availability is the page's stock line when the product is sold out; otherwise the page shows no stock line and it is the delivery line. The store gives free delivery from a minimum order, so shipping_price is null. The store shows no ratings and no reviews. country reads the product in the store of another country in Desigual's country picker, with its price, currency and language; without it, the store of the link is used, or Spain. A product the store does not have fails with cause not_found, and so does a link that the store sends to another product.

### How do I automatically get Desigual product on desigual.com?

Ask an AI agent connected to Reduck to run reduck/desigual.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/desigual.com/get-product

### Is there a desigual.com API to get Desigual product?

You do not need one. "Get Desigual product" drives the real desigual.com pages in a browser, so it works whether or not desigual.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, url, name, brand, color, label, price, coupon, images, rating, options, returns, category, currency, delivery, ships_to, condition, master_id, list_price, model_size, composition, description, availability, model_height, review_count, discount_label, shipping_price, lowest_price_30_days.

### Do I need to be logged in to desigual.com?

No. It only uses pages of desigual.com that are reachable without signing in.

### Does it change anything on desigual.com, or only read data?

It only reads. It looks things up on desigual.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/desigual.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/desigual.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/desigual.com/get-product
