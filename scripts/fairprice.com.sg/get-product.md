# Get FairPrice product

Automatically get FairPrice product on fairprice.com.sg. Reads one product of FairPrice Singapore (www.fairprice.com.sg) from its link or its item number: name, brand, pictures, pack size, barcodes, categories, price and price before the discount in SGD, the promotions on it with their end date, stock, the details of its page (key information, country of origin, ingredients, nutrition, storage...), dietary attributes, the rating with its distribution, and the first page of reviews the page shows (5, from Bazaarvoice). get-product-reviews reads every review.

- Site: fairprice.com.sg
- Address: `reduck/fairprice.com.sg/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fairprice.com.sg/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fairprice.com.sg/get-product
```

## Input

- `url` (string, optional): The link of the product page, for example https://www.fairprice.com.sg/product/milo-chocolate-malt-milk-uht-packet-drink-24-x-200ml-ctn-12700043 (url of search-products or list_deals).
- `product_id` (string, optional): The item number that ends the product link, for example 12700043 (product_id of search-products). Used when url is not given.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): The price of one item now, in SGD.
- `reviews` (array, required): The reviews the page shows first, most relevant first.
- `currency` (string, required): SGD.
- `product_id` (string, required): The item number that ends the product link.
- `brand` (string | null, optional)
- `images` (array, optional)
- `offers` (array, optional)
- `rating` (number | null, optional): Stars out of 5. Null without ratings.
- `details` (array, optional): The sections of the page under the product, in its order.
- `dietary` (array, optional): For example Halal or Healthier Choice.
- `barcodes` (array, optional)
- `category` (string | null, optional)
- `discount` (number | null, optional): The amount saved on one item, in SGD. Null when one item is not reduced.
- `in_stock` (boolean, optional): True when the store that serves online orders has stock.
- `image_url` (string | null, optional)
- `categories` (array, optional): From the top category to the product's own, as the page's breadcrumb, for example Frozen, Frozen Food, Chicken Delights.
- `list_price` (number | null, optional): The struck-through price. Null when one item is not reduced.
- `description` (string | null, optional)
- `display_unit` (string | null, optional): As the page writes it, for example 500g or 24 x 200ml (CTN).
- `rating_count` (integer, optional): The number of ratings the page shows (178 ratings).
- `stock_status` (string | null, optional): The site's code, for example inStock.
- `country_of_origin` (string | null, optional)
- `review_text_count` (integer, optional): How many reviews with words the product has, all pages together.
- `linkpoint_eligible` (boolean | null, optional)
- `rating_distribution` (array, optional)

## FAQ

### What does "Get FairPrice product" do?

Reads one product of FairPrice Singapore (www.fairprice.com.sg) from its link or its item number: name, brand, pictures, pack size, barcodes, categories, price and price before the discount in SGD, the promotions on it with their end date, stock, the details of its page (key information, country of origin, ingredients, nutrition, storage...), dietary attributes, the rating with its distribution, and the first page of reviews the page shows (5, from Bazaarvoice). get-product-reviews reads every review.

### How do I automatically get FairPrice product on fairprice.com.sg?

Ask an AI agent connected to Reduck to run reduck/fairprice.com.sg/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fairprice.com.sg/get-product

### Is there a fairprice.com.sg API to get FairPrice product?

You do not need one. "Get FairPrice product" drives the real fairprice.com.sg pages in a browser, so it works whether or not fairprice.com.sg offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns url, name, brand, price, images, offers, rating, details, dietary, reviews, barcodes, category, currency, discount, in_stock, image_url, categories, list_price, product_id, description, display_unit, rating_count, stock_status, country_of_origin, review_text_count, linkpoint_eligible, rating_distribution.

### Do I need to be logged in to fairprice.com.sg?

No. It only uses pages of fairprice.com.sg that are reachable without signing in.

### Does it change anything on fairprice.com.sg, or only read data?

It only reads. It looks things up on fairprice.com.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fairprice.com.sg/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fairprice.com.sg/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fairprice.com.sg/get-product
