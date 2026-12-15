# Get Myprotein product

Automatically get Myprotein product on myprotein.com. Read one Myprotein UK (myprotein.com) product from its URL or its product id: name, brand, category, description, the price and was price of the selected variant in GBP, pictures, stock, the delivery line under the basket button, rating and review count, the latest reviews the page carries, the site-wide promotion, and every variant (flavour, size) with its own SKU, price, was price and stock. A ?variation=<sku> in the URL selects that variant. A link that does not lead to a product page is refused. Built and tested through a United Kingdom address.

- Site: myprotein.com
- Address: `reduck/myprotein.com/get-product`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/myprotein.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/myprotein.com/get-product
```

## Input

- `id` (string, optional): Myprotein's product number (id of search-products), when no url is given.
- `url` (string, optional): The product page on myprotein.com, as search-products returns it. A ?variation=<sku> selects that variant.

## Output

- `id` (string, required)
- `url` (string, required): The page the browser ended on.
- `name` (string, required)
- `price` (number | null, required): The price of the selected variant, in currency.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line under the basket button, in the page's words.
- `condition` (string | null, required): Null: Myprotein sells new products only and states no condition.
- `availability` (string | null, required): "Out of stock" when the selected variant is, else the delivery line under the basket button ("Free delivery over £55").
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows delivery free only over a basket amount.
- `brand` (string | null, optional)
- `reviews` (array, optional): The reviews the page carries (the latest ones, about 10).
- `category` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `preorder` (boolean | null, optional)
- `variants` (array, optional)
- `promotion` (string | null, optional): The site-wide promotion the page shows ("20% OFF ALMOST EVERYTHING. ...").
- `list_price` (number | null, optional): The struck-through price of the selected variant.
- `description` (string | null, optional)
- `selected_variant` (any, optional)

## FAQ

### What does "Get Myprotein product" do?

Read one Myprotein UK (myprotein.com) product from its URL or its product id: name, brand, category, description, the price and was price of the selected variant in GBP, pictures, stock, the delivery line under the basket button, rating and review count, the latest reviews the page carries, the site-wide promotion, and every variant (flavour, size) with its own SKU, price, was price and stock. A ?variation=<sku> in the URL selects that variant. A link that does not lead to a product page is refused. Built and tested through a United Kingdom address.

### How do I automatically get Myprotein product on myprotein.com?

Ask an AI agent connected to Reduck to run reduck/myprotein.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/myprotein.com/get-product

### Is there a myprotein.com API to get Myprotein product?

You do not need one. "Get Myprotein product" drives the real myprotein.com pages in a browser, so it works whether or not myprotein.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, images, rating, reviews, category, currency, delivery, in_stock, preorder, variants, condition, promotion, list_price, description, availability, review_count, shipping_price, selected_variant.

### Do I need to be logged in to myprotein.com?

No. It only uses pages of myprotein.com that are reachable without signing in.

### Does it change anything on myprotein.com, or only read data?

It only reads. It looks things up on myprotein.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/myprotein.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/myprotein.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/myprotein.com/get-product
