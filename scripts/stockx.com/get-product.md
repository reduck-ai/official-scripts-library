# Get StockX product

Automatically get StockX product on stockx.com. Reads one product of StockX (a resale marketplace of sneakers, apparel, accessories and collectibles) from its page URL, key or id, as stockx.com/search-products returns them. Returns its name, brand, model, category, gender, style id, colorway, release date, retail price as StockX lists it, description, details, breadcrumb and pictures; its market in the currency of the browser's region: lowest ask, lowest Xpress Ship ask, highest bid, last sale, number of asks and bids, sales of the last 72 hours and 90 days, average price over 90 days; the badges the page shows (below retail, selling fast); and every size with its labels in each size system, GTINs and its own asks, bids and last sale. StockX shows no rating or review on its products. An unknown product fails with a user error.

- Site: stockx.com
- Address: `reduck/stockx.com/get-product`
- Updated: 2026-12-17 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/stockx.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/stockx.com/get-product
```

## Input

- `product` (string, required): The product: its page URL (https://stockx.com/adidas-samba-og-cloud-white-core-black), its key (adidas-samba-og-cloud-white-core-black) or its id, as stockx.com/search-products returns them.

## Output

- `id` (string, required)
- `url` (string, required): The product page on stockx.com.
- `name` (string, required)
- `asks` (integer | null, optional): The number of asks.
- `bids` (integer | null, optional): The number of bids.
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `price` (number | null, optional): The lowest ask with standard delivery, the price to buy it now, in currency. Null when nobody sells it now.
- `sizes` (array, optional): Every size the page offers, in the page order, with its own prices. A product with one size has one.
- `badges` (array, optional): The badges the page shows, for example an amount below retail or a number sold in the last days.
- `gender` (string | null, optional)
- `images` (array, optional): The gallery of the page, else the main picture.
- `market` (string | null, optional): The country of the market the prices are for.
- `category` (string | null, optional)
- `colorway` (string | null, optional)
- `currency` (string | null, optional): ISO 4217 code of the asks, bids and sales: the currency of the browser's region.
- `style_id` (string | null, optional): The manufacturer's style code.
- `condition` (string | null, optional): The condition StockX sells it in, for example New.
- `image_url` (string | null, optional)
- `last_sale` (number | null, optional)
- `size_type` (string | null, optional): The size system of size, for example US M.
- `attributes` (object, optional): The product details the page lists (Style, Colorway, Retail Price, Release Date), by their name.
- `breadcrumb` (array, optional)
- `description` (string | null, optional)
- `highest_bid` (number | null, optional)
- `release_date` (string | null, optional): As StockX lists it, YYYY-MM-DD.
- `retail_price` (number | null, optional): The Retail Price StockX lists for the product, not converted (usually USD). Null when it lists none.
- `express_price` (number | null, optional): The lowest ask with Xpress Ship. Null when none.
- `primary_title` (string | null, optional)
- `sales_90_days` (integer | null, optional)
- `secondary_title` (string | null, optional): Usually the colorway, as the page shows it under the name.
- `size_descriptor` (string | null, optional): What the page calls the option, for example Size.
- `sales_last_72_hours` (integer | null, optional)
- `average_price_90_days` (number | null, optional)

## FAQ

### What does "Get StockX product" do?

Reads one product of StockX (a resale marketplace of sneakers, apparel, accessories and collectibles) from its page URL, key or id, as stockx.com/search-products returns them. Returns its name, brand, model, category, gender, style id, colorway, release date, retail price as StockX lists it, description, details, breadcrumb and pictures; its market in the currency of the browser's region: lowest ask, lowest Xpress Ship ask, highest bid, last sale, number of asks and bids, sales of the last 72 hours and 90 days, average price over 90 days; the badges the page shows (below retail, selling fast); and every size with its labels in each size system, GTINs and its own asks, bids and last sale. StockX shows no rating or review on its products. An unknown product fails with a user error.

### How do I automatically get StockX product on stockx.com?

Ask an AI agent connected to Reduck to run reduck/stockx.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/stockx.com/get-product

### Is there a stockx.com API to get StockX product?

You do not need one. "Get StockX product" drives the real stockx.com pages in a browser, so it works whether or not stockx.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, asks, bids, name, brand, model, price, sizes, badges, gender, images, market, category, colorway, currency, style_id, condition, image_url, last_sale, size_type, attributes, breadcrumb, description, highest_bid, release_date, retail_price, express_price, primary_title, sales_90_days, secondary_title, size_descriptor, sales_last_72_hours, average_price_90_days.

### Do I need to be logged in to stockx.com?

No. It only uses pages of stockx.com that are reachable without signing in.

### Does it change anything on stockx.com, or only read data?

It only reads. It looks things up on stockx.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/stockx.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/stockx.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/stockx.com/get-product
