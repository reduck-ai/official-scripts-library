# Get Bed Bath & Beyond NZ product

Automatically get Bed Bath & Beyond NZ product on bedbathandbeyond.co.nz. Read one product page of the New Zealand store Bed Bath & Beyond (bedbathandbeyond.co.nz), from its URL or its product id: name, brand, price in New Zealand dollars, price before the discount, badges, pictures, stock line, the freight line that applies to it and its price, category path, features, description, care and delivery texts, options (colour, size) and variants with their price and stock, rating, review count and the newest 4 reviews. A URL with ?variant= reads that variant. The store ships within New Zealand only, at one price for the country: 8 dollars up to 200, a bulky rate for large items. Above 200, standard freight is free for registered customers, so shipping_price is null and delivery has the condition. A product in stock has no stock line: availability is then its freight line. A URL or an id that opens no product is refused with the cause not_found.

- Site: bedbathandbeyond.co.nz
- Address: `reduck/bedbathandbeyond.co.nz/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bedbathandbeyond.co.nz/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bedbathandbeyond.co.nz/get-product
```

## Input

- `id` (string, optional): The product id, for example tb0043-avalon-bath-towel-500gsm (product_id of Search Bed Bath & Beyond NZ products). Give url or id.
- `url` (string, optional): The URL of the product page on bedbathandbeyond.co.nz, with ?variant= for one colour or size. Give url or id.

## Output

- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price of the variant the page selects.
- `badges` (array, required)
- `coupon` (null, required): Null: the store's product pages show no coupon, code or member price. Its reductions are already in price.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when nobody rated it.
- `options` (array, required)
- `reviews` (array | null, required): The newest 4, as on the page. Null when the reviews could not be read.
- `currency` (string | null, required)
- `delivery` (string | null, required): The row of the store's freight table that applies to this product.
- `features` (array, required)
- `sections` (array, required): The other panels of the page, such as care instructions, delivery and returns.
- `ships_to` (string | null, required)
- `variants` (array, required)
- `condition` (string | null, required): Null: the page states no condition.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The crossed-out price before the discount. Null when the page shows none, as for a clearance product.
- `price_text` (string | null, required)
- `product_id` (string, required)
- `description` (string | null, required)
- `availability` (string | null, required): The sold out line, else the freight line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What freight within New Zealand adds for this product alone. Null when it depends on a condition.

## FAQ

### What does "Get Bed Bath & Beyond NZ product" do?

Read one product page of the New Zealand store Bed Bath & Beyond (bedbathandbeyond.co.nz), from its URL or its product id: name, brand, price in New Zealand dollars, price before the discount, badges, pictures, stock line, the freight line that applies to it and its price, category path, features, description, care and delivery texts, options (colour, size) and variants with their price and stock, rating, review count and the newest 4 reviews. A URL with ?variant= reads that variant. The store ships within New Zealand only, at one price for the country: 8 dollars up to 200, a bulky rate for large items. Above 200, standard freight is free for registered customers, so shipping_price is null and delivery has the condition. A product in stock has no stock line: availability is then its freight line. A URL or an id that opens no product is refused with the cause not_found.

### How do I automatically get Bed Bath & Beyond NZ product on bedbathandbeyond.co.nz?

Ask an AI agent connected to Reduck to run reduck/bedbathandbeyond.co.nz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bedbathandbeyond.co.nz/get-product

### Is there a bedbathandbeyond.co.nz API to get Bed Bath & Beyond NZ product?

You do not need one. "Get Bed Bath & Beyond NZ product" drives the real bedbathandbeyond.co.nz pages in a browser, so it works whether or not bedbathandbeyond.co.nz offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns url, name, brand, price, badges, coupon, images, rating, options, reviews, currency, delivery, features, sections, ships_to, variants, condition, breadcrumb, list_price, price_text, product_id, description, availability, review_count, shipping_price.

### Do I need to be logged in to bedbathandbeyond.co.nz?

No. It only uses pages of bedbathandbeyond.co.nz that are reachable without signing in.

### Does it change anything on bedbathandbeyond.co.nz, or only read data?

It only reads. It looks things up on bedbathandbeyond.co.nz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bedbathandbeyond.co.nz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bedbathandbeyond.co.nz/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bedbathandbeyond.co.nz/get-product
