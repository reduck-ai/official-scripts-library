# Get a Sheng Siong product

Automatically get a Sheng Siong product on shengsiong.com.sg. Reads one product of Sheng Siong online (shengsiong.com.sg) from its URL or its SKU: price, price before the discount, promotion rules, unit price, stock, daily limit, carton option, SKU, barcodes, pictures, origin, dietary labels and category paths. The site shows no rating or review.

- Site: shengsiong.com.sg
- Address: `reduck/shengsiong.com.sg/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shengsiong.com.sg/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shengsiong.com.sg/get-product
```

## Input

- `sku` (string, optional): The SKU the product page shows, e.g. "702750". Give url or sku.
- `url` (string, optional): The product page, e.g. https://shengsiong.com.sg/product/le-bao-pork-luncheon-meat-397-g (the url of search-products and list_deals). Give url or sku.

## Output

- `sku` (string | null, optional): The SKU the page shows, the form the sku arg takes.
- `tag` (string | null, optional)
- `url` (string, optional): The product page.
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `title` (string, optional)
- `carton` (object | null, optional): The carton option of the page. Null when the page offers none.
- `images` (array, optional): Every picture of the product page, in large size.
- `dietary` (array, optional): e.g. "Halal".
- `barcodes` (array, optional): The EAN barcodes of the product, as the site's data gives them.
- `currency` (string, optional): ISO 4217 code.
- `sold_out` (boolean, optional)
- `image_url` (string | null, optional)
- `pack_size` (string | null, optional): e.g. "350 g".
- `pre_order` (boolean, optional)
- `categories` (array, optional): The category paths of the product, from the top category down, e.g. ["Convenience Food", "Canned Food", "Canned Meat"].
- `list_price` (number | null, optional): The struck-through price before the discount. Null when the site shows none.
- `product_id` (string, optional)
- `promotions` (array, optional): The promotion rules of the product, e.g. "Buy 2 for $10.95".
- `unit_price` (number | null, optional): The price per unit of unit_price_per.
- `description` (string | null, optional)
- `unit_price_per` (string | null, optional): e.g. "100g".
- `online_exclusive` (boolean, optional)
- `country_of_origin` (string | null, optional): The site's slug of the country, e.g. "malaysia".
- `daily_purchase_limit` (number | null, optional)
- `country_of_origin_name` (string | null, optional): The name the page shows, e.g. "Malaysia".

## FAQ

### What does "Get a Sheng Siong product" do?

Reads one product of Sheng Siong online (shengsiong.com.sg) from its URL or its SKU: price, price before the discount, promotion rules, unit price, stock, daily limit, carton option, SKU, barcodes, pictures, origin, dietary labels and category paths. The site shows no rating or review.

### How do I automatically get a Sheng Siong product on shengsiong.com.sg?

Ask an AI agent connected to Reduck to run reduck/shengsiong.com.sg/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shengsiong.com.sg/get-product

### Is there a shengsiong.com.sg API to get a Sheng Siong product?

You do not need one. "Get a Sheng Siong product" drives the real shengsiong.com.sg pages in a browser, so it works whether or not shengsiong.com.sg offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, tag, url, brand, price, title, carton, images, dietary, barcodes, currency, sold_out, image_url, pack_size, pre_order, categories, list_price, product_id, promotions, unit_price, description, unit_price_per, online_exclusive, country_of_origin, daily_purchase_limit, country_of_origin_name.

### Do I need to be logged in to shengsiong.com.sg?

No. It only uses pages of shengsiong.com.sg that are reachable without signing in.

### Does it change anything on shengsiong.com.sg, or only read data?

It only reads. It looks things up on shengsiong.com.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shengsiong.com.sg/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shengsiong.com.sg/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shengsiong.com.sg/get-product
