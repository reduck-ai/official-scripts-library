# Get a Blibli product

Automatically get a Blibli product on blibli.com. Read one product of Blibli (Indonesia) from its link or its SKU (the id that Search Blibli products returns): name, price as the page shows it (Blibli's estimated final price, after the vouchers it applies by itself), sale_price, list_price, the price breakdown and the vouchers applied, currency (IDR), images, stock, rating, review_count, sold count, seller with its rating and location, brand, categories, options, and the first reviews of the page. A product that Blibli no longer has fails with a not_found error.

- Site: blibli.com
- Address: `reduck/blibli.com/get-product`
- Updated: 2026-12-28 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blibli.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blibli.com/get-product
```

## Input

- `id` (string, optional): The product SKU, e.g. PHH-70008-00072, as Search Blibli products returns it. Give url or id.
- `url` (string, optional): The product's link on blibli.com, e.g. https://www.blibli.com/p/philips-rice-cooker/ps--PHH-70008-00072.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, in rupiah: Blibli's estimated final price (Estimasi harga akhir), after the vouchers it applies by itself.
- `currency` (string, required)
- `brand` (string | null, optional)
- `stock` (integer | null, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `status` (string | null, optional): AVAILABLE, or Blibli's other status for the item.
- `options` (array, optional)
- `reviews` (array, optional)
- `delivery` (string | null, optional)
- `item_sku` (string | null, optional)
- `services` (array, optional): The promises the page lists (Disediakan Blibli, 2 jam sampai…).
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional): The struck-through price (Harga awal).
- `sale_price` (number | null, optional): The product's price before Blibli's vouchers.
- `sold_count` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `seller_rating` (number | null, optional)
- `shipping_price` (number | null, optional)
- `price_breakdown` (array, optional)
- `seller_location` (string | null, optional)
- `discount_percent` (number | null, optional)
- `vouchers_applied` (array, optional): The vouchers Blibli applied by itself to price, in its words.
- `seller_review_count` (integer | null, optional)

## FAQ

### What does "Get a Blibli product" do?

Read one product of Blibli (Indonesia) from its link or its SKU (the id that Search Blibli products returns): name, price as the page shows it (Blibli's estimated final price, after the vouchers it applies by itself), sale_price, list_price, the price breakdown and the vouchers applied, currency (IDR), images, stock, rating, review_count, sold count, seller with its rating and location, brand, categories, options, and the first reviews of the page. A product that Blibli no longer has fails with a not_found error.

### How do I automatically get a Blibli product on blibli.com?

Ask an AI agent connected to Reduck to run reduck/blibli.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blibli.com/get-product

### Is there a blibli.com API to get a Blibli product?

You do not need one. "Get a Blibli product" drives the real blibli.com pages in a browser, so it works whether or not blibli.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, stock, coupon, images, rating, seller, status, options, reviews, currency, delivery, item_sku, services, ships_to, condition, categories, list_price, sale_price, sold_count, availability, review_count, seller_rating, shipping_price, price_breakdown, seller_location, discount_percent, vouchers_applied, seller_review_count.

### Do I need to be logged in to blibli.com?

No. It only uses pages of blibli.com that are reachable without signing in.

### Does it change anything on blibli.com, or only read data?

It only reads. It looks things up on blibli.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blibli.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blibli.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blibli.com/get-product
