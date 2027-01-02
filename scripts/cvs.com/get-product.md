# Get a CVS product

Automatically get a CVS product on cvs.com. Get the details of one CVS product: price, availability, rating and its variants.

- Site: cvs.com
- Address: `reduck/cvs.com/get-product`
- Updated: 2026-12-28 (v6)
- Author: Reduck AI (reduck)

## About

Use it to check a CVS product before you buy or to compare prices. Give it the product's id or page link. You get the name, brand, price, availability, rating, images and the variants with their ids for add_to_cart. An unknown id or a link that is not a product page gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cvs.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cvs.com/get-product
```

## Input

- `product` (string, required): The product id (e.g. "1010742", from search-products) or the link of its page on cvs.com.
- `zipCode` (string, optional): A US ZIP code, e.g. "60614": the pickup and delivery lines are then for it, from the nearest CVS store with pickup, which ships_to names. Without it, the site picks the store for the browser's location.

## Output

- `id` (string, required)
- `name` (string, required)
- `variants` (array, required): The variants the site sells the product in. Pass an id as variantId to add_to_cart.
- `url` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price the page shows, in the currency below.
- `coupon` (string | null, optional): The manufacturer coupons the page shows, which the shopper clips when signed in to pay less, with what each saves and its condition, e.g. "SAVE $6.00 • Colgate Toothpaste: On any TWO (2) Colgate Optic White…". Several are separated by "; ". Null when the page shows none.
- `images` (array, optional)
- `rating` (number | null, optional): The average rating out of 5, or null with no review.
- `category` (string | null, optional): The category path the site gives, e.g. "Vitamins > Letter Vitamins > Vitamin C".
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The line of the page's Delivery option, e.g. "Delivery: Order by 9:00 AM, get it by 12:00 PM", or null when delivery is not offered.
- `ships_to` (string | null, optional): The CVS store the page names for its pickup and delivery lines, e.g. "511 W. CORDOVA RD., SANTA FE, NM 87505": the nearest one with pickup to zipCode, else the one the site picks for the browser's location. Null when the page names none.
- `condition` (string | null, optional): Always null: the site sells new items only and shows no condition.
- `list_price` (number | null, optional): The regular price the page strikes through beside price, e.g. 11.79 for a product on sale at 8.99. Null when it strikes none.
- `availability` (string | null, optional): The line of the option the page selects under "How to get it", e.g. "Pickup: Order by 9:00 AM, ready by 10:00 AM", for the store of ships_to.
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): Always null: the page shows no delivery price.

## FAQ

### What does "Get a CVS product" do?

Get one CVS product (cvs.com, US) from its id or its page link: name, link, brand, category, price, regular price when on sale, coupon, currency, availability, delivery, rating, review count, images, and its variants (size, count, color and so on) with their ids for add_to_cart, prices, deal and the most the site sells per order. With a US ZIP code, the pickup and delivery lines are for the nearest store with pickup. An id the site does not know, a link that is not a product page, or a ZIP code with no store near it, gives an error that says so.

### How do I automatically get a CVS product on cvs.com?

Ask an AI agent connected to Reduck to run reduck/cvs.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cvs.com/get-product

### Is there a cvs.com API to get a CVS product?

You do not need one. "Get a CVS product" drives the real cvs.com pages in a browser, so it works whether or not cvs.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, url, name, brand, price, coupon, images, rating, category, currency, delivery, ships_to, variants, condition, list_price, availability, review_count, shipping_price.

### Do I need to be logged in to cvs.com?

No. It only uses pages of cvs.com that are reachable without signing in.

### Does it change anything on cvs.com, or only read data?

It only reads. It looks things up on cvs.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cvs.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cvs.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cvs.com/get-product
