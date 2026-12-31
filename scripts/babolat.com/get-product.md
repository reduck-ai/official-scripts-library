# Get Babolat product

Automatically get Babolat product on babolat.com. Read one product of babolat.com, the shop of the racquet-sports brand Babolat, from its link or its id, as search-products and list_deals give them. Returns its name, price and the price struck through before a discount, promotions, pictures of the gallery, stock line, delivery line, rating, review count and the first reviews, every option (color, size, grip size) with the values in stock, description, benefits, technologies, technical characteristics and breadcrumb. The link of an option's value opens the product with that value chosen. The shop writes a stock line only for what is sold out (Out of stock, or Expected soon for a chosen size): otherwise availability is the delivery line. delivery says that delivery is free, or from which order amount it is; shipping_price is 0 when it is free for this product, and null when it depends on the basket. Prices are those of the US store in US dollars, unless the link or country names the store of another country. A product that the store does not have fails with the cause not_found.

- Site: babolat.com
- Address: `reduck/babolat.com/get-product`
- Updated: 2026-12-30 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/babolat.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/babolat.com/get-product
```

## Input

- `url` (string, required): Link of the product page, for example https://www.babolat.com/us/pure-aero-gen9-unstrung/101569.html, or the id alone (101569).
- `country` (string, optional): Code of the country to shop from and deliver to, among the stores of the shop's country picker: US, GB, FR, DE, ES, IT, NL, AT, PT, BE. Default: the store of the link, or US for an id. Each store has its own range: a product can be missing from another one.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `label` (string | null, optional): The badge on the picture, for example New.
- `price` (number | null, optional)
- `coupon` (string | null, optional): A promotion that price does not include yet, in the page's words. Null when there is none, or when the page already took it off the price.
- `images` (array, optional): The pictures of the gallery, main one first.
- `rating` (number | null, optional): Average rating out of 5. Null when nobody rated the product.
- `options` (array, optional)
- `reviews` (array | null, optional): The first reviews that the page shows. Null when they did not load.
- `benefits` (array, optional)
- `category` (string | null, optional): The line under the name, for example tennis racquet.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The delivery line, in the page's words: Free delivery and return, or Free shipping on orders over $75.
- `ships_to` (string | null, optional): The country that the page's country picker shows, for example United States (English).
- `condition` (string | null, optional): Null: the shop states none.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The price before the discount, struck through on the page. Null when there is none.
- `promotions` (array, optional): The promotions that the page shows under the price, for example 40% Off Shoes.
- `variant_id` (string | null, optional): The item number of the variant the page selects, or the product's id while an option is still to choose.
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the page (Expected soon), else its delivery line.
- `review_count` (integer | null, optional)
- `technologies` (array, optional)
- `discount_label` (string | null, optional): For example -25%.
- `shipping_price` (number | null, optional): 0 when the page says that delivery of this product is free. Null when it depends on the amount of the order.
- `characteristics` (array, optional)
- `delivery_and_return` (string | null, optional): The line under the price, for example Free return.

## FAQ

### What does "Get Babolat product" do?

Read one product of babolat.com, the shop of the racquet-sports brand Babolat, from its link or its id, as search-products and list_deals give them. Returns its name, price and the price struck through before a discount, promotions, pictures of the gallery, stock line, delivery line, rating, review count and the first reviews, every option (color, size, grip size) with the values in stock, description, benefits, technologies, technical characteristics and breadcrumb. The link of an option's value opens the product with that value chosen. The shop writes a stock line only for what is sold out (Out of stock, or Expected soon for a chosen size): otherwise availability is the delivery line. delivery says that delivery is free, or from which order amount it is; shipping_price is 0 when it is free for this product, and null when it depends on the basket. Prices are those of the US store in US dollars, unless the link or country names the store of another country. A product that the store does not have fails with the cause not_found.

### How do I automatically get Babolat product on babolat.com?

Ask an AI agent connected to Reduck to run reduck/babolat.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/babolat.com/get-product

### Is there a babolat.com API to get Babolat product?

You do not need one. "Get Babolat product" drives the real babolat.com pages in a browser, so it works whether or not babolat.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country.

### What does it return?

It returns id, url, gtin, name, brand, label, price, coupon, images, rating, options, reviews, benefits, category, currency, delivery, ships_to, condition, breadcrumb, list_price, promotions, variant_id, description, availability, review_count, technologies, discount_label, shipping_price, characteristics, delivery_and_return.

### Do I need to be logged in to babolat.com?

No. It only uses pages of babolat.com that are reachable without signing in.

### Does it change anything on babolat.com, or only read data?

It only reads. It looks things up on babolat.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/babolat.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/babolat.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/babolat.com/get-product
