# Get Connection.com product

Automatically get Connection.com product on connection.com. Read one Connection.com product page from its SKU (Item #, as search-products returns it) or its URL. Returns the name, manufacturer and part number, the price to pay, the struck-through price before a discount and the You Save text when shown, the lease offer, availability and the estimated ship line as the page writes them, the condition of a clearance product (Open Box, Refurbished...), its pickers (capacity, color) with the SKU each value opens, highlights, description, specifications, and every picture of the gallery (main first). price is null for a product sold as "Call for price". Connection shows no ratings, reviews, coupons, delivery price or delivery place: these fields are null. An unknown SKU is refused.

- Site: connection.com
- Address: `reduck/connection.com/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/connection.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/connection.com/get-product
```

## Input

- `sku` (string, optional): Connection item number, e.g. 41808528 (search-products items[].sku).
- `url` (string, optional): A connection.com product URL (/product/<name>/<part>/<sku>). Give sku or url.

## Output

- `sku` (string, required): Connection item number (Item#).
- `url` (string, required): The address of the product's page.
- `name` (string | null, required): Product name, the page heading.
- `price` (number | null, required): The price to pay, in currency. Null when the page gives none ("Call for price").
- `coupon` (string | null, required): What the shopper must do to pay less than price. Null: Connection shows no coupon.
- `images` (array, required): Every picture of the product's gallery, main first.
- `rating` (number | null, required): Average rating. Null: Connection shows no ratings.
- `currency` (string | null, required): ISO code of price, USD. Null when price is null.
- `delivery` (string | null, required): The Est. Ship line as the page writes it, e.g. "Ships in 48 Hours" or "Call for next available delivery".
- `ships_to` (string | null, required): The place the page names for delivery. Null: the page names none, its delivery line is for the United States.
- `condition` (string | null, required): The condition of a clearance product, as its name states it: "Open Box", "Scratch & Dent", "Refurbished". Null when the page states none.
- `list_price` (number | null, required): The struck-through price beside price. Null when the page strikes none.
- `availability` (string | null, required): The Availability line as the page writes it, e.g. "In Stock", "Limited Quantity Available" or "Temporarily Out-of-Stock".
- `review_count` (integer | null, required): Number of ratings. Null: Connection shows none.
- `shipping_price` (number | null, required): What delivery adds to price. Null: the page shows no delivery price.
- `lease` (string | null, optional): The lease offer under the price, as the page writes it, e.g. "Lease as low as $32.46/mo". Null when the page shows none.
- `options` (array, optional): The pickers of the page (e.g. Capacity, Color), in page order. Empty when the product has none.
- `savings` (string | null, optional): The You Save text as the page writes it, e.g. "$757.21 (42%)". Null when the page shows none.
- `highlights` (array, optional): The bullets at the top of the Overview, such as the warranty of a refurbished unit.
- `price_text` (string | null, optional): The words of the page for price, e.g. "$68.79" or "Call for price".
- `description` (string | null, optional): The Overview text.
- `manufacturer` (string | null, optional): The By: value next to the name.
- `specifications` (array, optional): The Specifications groups in page order.
- `list_price_text` (string | null, optional)
- `mfr_part_number` (string | null, optional): The MFG Part# value next to the name.

## FAQ

### What does "Get Connection.com product" do?

Read one Connection.com product page from its SKU (Item #, as search-products returns it) or its URL. Returns the name, manufacturer and part number, the price to pay, the struck-through price before a discount and the You Save text when shown, the lease offer, availability and the estimated ship line as the page writes them, the condition of a clearance product (Open Box, Refurbished...), its pickers (capacity, color) with the SKU each value opens, highlights, description, specifications, and every picture of the gallery (main first). price is null for a product sold as "Call for price". Connection shows no ratings, reviews, coupons, delivery price or delivery place: these fields are null. An unknown SKU is refused.

### How do I automatically get Connection.com product on connection.com?

Ask an AI agent connected to Reduck to run reduck/connection.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/connection.com/get-product

### Is there a connection.com API to get Connection.com product?

You do not need one. "Get Connection.com product" drives the real connection.com pages in a browser, so it works whether or not connection.com offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, url, name, lease, price, coupon, images, rating, options, savings, currency, delivery, ships_to, condition, highlights, list_price, price_text, description, availability, manufacturer, review_count, shipping_price, specifications, list_price_text, mfr_part_number.

### Do I need to be logged in to connection.com?

No. It only uses pages of connection.com that are reachable without signing in.

### Does it change anything on connection.com, or only read data?

It only reads. It looks things up on connection.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/connection.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/connection.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/connection.com/get-product
