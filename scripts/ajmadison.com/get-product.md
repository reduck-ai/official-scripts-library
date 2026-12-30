# Get AJ Madison product

Automatically get AJ Madison product on ajmadison.com. Read one product or appliance package of ajmadison.com (US appliance store) from its URL or its model number (sku, as search-products returns it). Returns its name, brand, description, price and the MSRP struck through beside it in US dollars, its rebates and cart savings (coupon) with what to buy, what each gives and when it ends, its tags, its pictures, the stock badge, the delivery estimate for a ZIP code and the free delivery banner, its rating and review count, its color and the other colors of the same model with their price and stock, and its UPC. ships_to names the place the delivery line is for: when the site does not take the ZIP code, it is null or another place, so compare it with the one asked. A package also gives the model numbers of its appliances; its page has no delivery estimate, so the ZIP code changes nothing there.

- Site: ajmadison.com
- Address: `reduck/ajmadison.com/get-product`
- Updated: 2026-12-29 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ajmadison.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ajmadison.com/get-product
```

## Input

- `sku` (string, optional): The model number, e.g. SHP78CM5N. Used when url is not given.
- `url` (string, optional): The product page URL, e.g. https://www.ajmadison.com/cgi-bin/ajmadison/SHP78CM5N.html
- `zipCode` (string, optional): A US ZIP code to deliver to, e.g. 10001: the delivery line is then the one the page shows for that place. Without it, the page shows the place it guesses from the browser's address, or none.

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): The rebates and cart savings the page offers beyond the price, each with what to buy, what it gives and its end date, separated by " | ". Mail-in rebates are paid back after the purchase. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery estimate, e.g. "Get it as soon as Mon, December 28th".
- `ships_to` (string | null, required): The place the page names for its delivery line, e.g. "Shipping to New York, NY". Null when the page names no place.
- `condition` (string | null, required)
- `availability` (string | null, required): The stock badge, e.g. "In stock", else the delivery estimate.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says free delivery is available, else null.
- `upc` (string | null, optional)
- `tags` (array, optional): The tags beside the name, e.g. "Sale", "Buy More Save More", "2 Year Warranty".
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `variants` (array, optional)
- `list_price` (number | null, optional): The struck-through MSRP beside the price. Null when the page shows none.
- `description` (string | null, optional)
- `package_skus` (array, optional): The model numbers of the appliances of a package. Empty for a single product.
- `delivery_banner` (string | null, optional): e.g. "FREE Delivery Available".

## FAQ

### What does "Get AJ Madison product" do?

Read one product or appliance package of ajmadison.com (US appliance store) from its URL or its model number (sku, as search-products returns it). Returns its name, brand, description, price and the MSRP struck through beside it in US dollars, its rebates and cart savings (coupon) with what to buy, what each gives and when it ends, its tags, its pictures, the stock badge, the delivery estimate for a ZIP code and the free delivery banner, its rating and review count, its color and the other colors of the same model with their price and stock, and its UPC. ships_to names the place the delivery line is for: when the site does not take the ZIP code, it is null or another place, so compare it with the one asked. A package also gives the model numbers of its appliances; its page has no delivery estimate, so the ZIP code changes nothing there.

### How do I automatically get AJ Madison product on ajmadison.com?

Ask an AI agent connected to Reduck to run reduck/ajmadison.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajmadison.com/get-product

### Is there a ajmadison.com API to get AJ Madison product?

You do not need one. "Get AJ Madison product" drives the real ajmadison.com pages in a browser, so it works whether or not ajmadison.com offers an API for this.

### What information do I need to provide?

Optional: sku, url, zipCode.

### What does it return?

It returns sku, upc, url, name, tags, brand, color, price, coupon, images, rating, currency, delivery, ships_to, variants, condition, list_price, description, availability, package_skus, review_count, shipping_price, delivery_banner.

### Do I need to be logged in to ajmadison.com?

No. It only uses pages of ajmadison.com that are reachable without signing in.

### Does it change anything on ajmadison.com, or only read data?

It only reads. It looks things up on ajmadison.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ajmadison.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajmadison.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ajmadison.com/get-product
