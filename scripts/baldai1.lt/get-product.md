# Get Baldai1.lt product

Automatically get Baldai1.lt product on baldai1.lt. Fetch one product page of Baldai1.lt, a Lithuanian furniture shop, by its link, in Lithuanian or English. Returns the name, brand, price, pictures, stock line or delivery time, delivery terms, rating, review count and the latest reviews the page shows, the fabrics, colours and sizes with the link, price and delivery time of each, matching products, dimensions and other attributes, packages, and the condition of an outlet product. A link with variation_id opens one fabric, colour or size. Prices are in euros and delivery is in Lithuania only. A product the shop no longer sells has no page: the run then fails with an error that says so.

- Site: baldai1.lt
- Address: `reduck/baldai1.lt/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/baldai1.lt/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/baldai1.lt/get-product
```

## Input

- `url` (string, required): The product's link on baldai1.lt, as Search Baldai1.lt products returns it.
- `language` (string, optional): Language of the page: lt (Lithuanian) or en (English).

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price. Null: the shop shows no coupon or code on its product pages.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery time and the delivery offer of the page.
- `ships_to` (string | null, required): The country the page names in its delivery offer.
- `condition` (string | null, required): What the page says of the state of an outlet product, such as damaged packaging. Null when the page says nothing.
- `product_id` (string, required)
- `availability` (string | null, required): The stock line ("Šia kaina liko vos 1 vienetas", only 1 left at this price), else the delivery time.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says that delivery is free.
- `brand` (string | null, optional)
- `badges` (array, optional)
- `options` (array, optional): Each choice of the page (fabric, colour, size), with its values.
- `reviews` (array, optional): The reviews the page shows first, latest first. review_count counts them all.
- `packages` (array, optional)
- `services` (array, optional)
- `attributes` (array, optional)
- `breadcrumb` (array, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional): The price before a discount. Null when the page shows none.
- `installments` (string | null, optional)
- `discount_label` (string | null, optional)
- `additional_info` (array, optional)
- `additional_products` (array, optional): Products the page offers to add, such as a mattress.

## FAQ

### What does "Get Baldai1.lt product" do?

Fetch one product page of Baldai1.lt, a Lithuanian furniture shop, by its link, in Lithuanian or English. Returns the name, brand, price, pictures, stock line or delivery time, delivery terms, rating, review count and the latest reviews the page shows, the fabrics, colours and sizes with the link, price and delivery time of each, matching products, dimensions and other attributes, packages, and the condition of an outlet product. A link with variation_id opens one fabric, colour or size. Prices are in euros and delivery is in Lithuania only. A product the shop no longer sells has no page: the run then fails with an error that says so.

### How do I automatically get Baldai1.lt product on baldai1.lt?

Ask an AI agent connected to Reduck to run reduck/baldai1.lt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/baldai1.lt/get-product

### Is there a baldai1.lt API to get Baldai1.lt product?

You do not need one. "Get Baldai1.lt product" drives the real baldai1.lt pages in a browser, so it works whether or not baldai1.lt offers an API for this.

### What information do I need to provide?

Required: url. Optional: language.

### What does it return?

It returns url, name, brand, price, badges, coupon, images, rating, options, reviews, currency, delivery, packages, services, ships_to, condition, attributes, breadcrumb, highlights, list_price, product_id, availability, installments, review_count, discount_label, shipping_price, additional_info, additional_products.

### Do I need to be logged in to baldai1.lt?

No. It only uses pages of baldai1.lt that are reachable without signing in.

### Does it change anything on baldai1.lt, or only read data?

It only reads. It looks things up on baldai1.lt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/baldai1.lt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/baldai1.lt/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/baldai1.lt/get-product
