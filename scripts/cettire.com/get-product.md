# Get Cettire product

Automatically get Cettire product on cettire.com. Read one Cettire product from its URL or its handle (the id Search Cettire products gives): name, designer, price and the struck-through original price (the lowest price of a size in stock, as the page shows it, duties included), currency, pictures, stock, estimated delivery, every size with its own price and stock, product code, designer colour, highlights, composition, dimensions, origin and description. Prices are those of the shipping country chosen in Cettire's location picker (country, India by default), in the currency the site uses for it (US dollars for India). A product that no longer exists is refused with an error.

- Site: cettire.com
- Address: `reduck/cettire.com/get-product`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cettire.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cettire.com/get-product
```

## Input

- `product` (string, required): The product's URL (https://www.cettire.com/products/<handle>) or its handle, as Search Cettire products gives it in id.
- `country` (string, optional): The shipping country, as a code (IN, US, GB) from Cettire's location picker: prices, currency and delivery are those of that country.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows, duties included: the lowest price of a size in stock. Null when every size is sold out.
- `coupon` (string | null, required): Null: the product page shows no coupon.
- `images` (array, required)
- `rating` (number | null, required): Null: Cettire shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): The page's estimated delivery, e.g. "Estimated delivery 2 Jan – 9 Jan".
- `ships_to` (string | null, required): The shipping country of the location picker.
- `condition` (string | null, required): Null: Cettire states no condition.
- `list_price` (number | null, required): The struck-through original price beside price. Null when it is not reduced.
- `availability` (string | null, required): "Sold out" when no size is in stock, else "In stock", or "Only N left" when one size remains with that stock.
- `review_count` (integer | null, required): Null: Cettire shows no reviews.
- `shipping_price` (number | null, required): Null: the product page shows no delivery price (it is calculated at checkout).
- `brand` (string | null, optional)
- `sizes` (array, optional)
- `made_in` (string | null, optional)
- `category` (string | null, optional)
- `dimensions` (string | null, optional)
- `highlights` (array, optional)
- `composition` (string | null, optional)
- `description` (string | null, optional)
- `product_code` (string | null, optional)
- `designer_colour` (string | null, optional)

## FAQ

### What does "Get Cettire product" do?

Read one Cettire product from its URL or its handle (the id Search Cettire products gives): name, designer, price and the struck-through original price (the lowest price of a size in stock, as the page shows it, duties included), currency, pictures, stock, estimated delivery, every size with its own price and stock, product code, designer colour, highlights, composition, dimensions, origin and description. Prices are those of the shipping country chosen in Cettire's location picker (country, India by default), in the currency the site uses for it (US dollars for India). A product that no longer exists is refused with an error.

### How do I automatically get Cettire product on cettire.com?

Ask an AI agent connected to Reduck to run reduck/cettire.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cettire.com/get-product

### Is there a cettire.com API to get Cettire product?

You do not need one. "Get Cettire product" drives the real cettire.com pages in a browser, so it works whether or not cettire.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country.

### What does it return?

It returns id, url, name, brand, price, sizes, coupon, images, rating, made_in, category, currency, delivery, ships_to, condition, dimensions, highlights, list_price, composition, description, availability, product_code, review_count, shipping_price, designer_colour.

### Do I need to be logged in to cettire.com?

No. It only uses pages of cettire.com that are reachable without signing in.

### Does it change anything on cettire.com, or only read data?

It only reads. It looks things up on cettire.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cettire.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cettire.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cettire.com/get-product
