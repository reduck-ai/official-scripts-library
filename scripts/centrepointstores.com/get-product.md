# Get Centrepoint product

Automatically get Centrepoint product on centrepointstores.com. Read one product of Centrepoint (centrepointstores.com) from its link or its id (the product_id of Search Centrepoint products): name, brand, price with the struck-through list_price and its currency, coupon (the page's promotion offers: a promo code, a multi-buy, a bank card offer), stock line or delivery date as availability, the "Get it by" delivery line, rating, review count and the first 20 reviews, pictures, colours with the product_id of each, sizes with their price and stock, description, specifications and breadcrumb. When sizes have different prices, price is the lowest one, as the page shows it, and can be that of a size that is sold out: variants gives each size's own. Reads the Saudi Arabia store unless the link or country names another one (UAE, Bahrain, Kuwait, Qatar, Oman), in English or Arabic. The delivery date is the one the page shows before a shopper picks an area. The page shows no delivery price, so shipping_price is null. The rating is in half stars, as the page draws it. An id or a link that leads to no product fails with a not_found error.

- Site: centrepointstores.com
- Address: `reduck/centrepointstores.com/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/centrepointstores.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/centrepointstores.com/get-product
```

## Input

- `product` (string, required): The product's link on centrepointstores.com, or its id (for example 2129614).
- `country` (string, optional): Country to shop in and deliver to, as a code from the site's country picker: SA, AE, BH, KW, QA or OM. Default: the country of the link, else SA.
- `language` (string, optional): Language of the store: en or ar. Default: the language of the link, else en.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words ("Use code: TRAVEL100 to get SAR 100 off orders of SAR 1,000+ on premium baby travel gear", "Buy any 2 for SAR 49"). Several offers are separated by "; ". Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5, in half stars as the page draws it. Null when nobody rated the product.
- `currency` (string | null, required)
- `delivery` (string | null, required): The page's delivery line ("Get it by Saturday, 26th Dec"). Null when the product is out of stock.
- `ships_to` (string | null, required): The country selected in the site's country picker, in its words.
- `condition` (string | null, required): Null: the site states no condition.
- `product_id` (string, required)
- `availability` (string | null, required): The page's stock line ("In Stock", "Order Now, Only 4 Left!", "Out of Stock"). With sizes to choose from, the page draws none until one is chosen: then its delivery line, or "Out of Stock" when every size is out.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `colors` (array, optional): Every colour of the product, each with the id that opens it.
- `reviews` (array, optional): The first 20 reviews of the page.
- `variants` (array, optional): The sizes of this colour. Empty when there is nothing to choose.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): Struck-through price before the discount. Null when the page shows none.
- `returnable` (boolean | null, optional)
- `description` (string | null, optional)
- `specifications` (array, optional)

## FAQ

### What does "Get Centrepoint product" do?

Read one product of Centrepoint (centrepointstores.com) from its link or its id (the product_id of Search Centrepoint products): name, brand, price with the struck-through list_price and its currency, coupon (the page's promotion offers: a promo code, a multi-buy, a bank card offer), stock line or delivery date as availability, the "Get it by" delivery line, rating, review count and the first 20 reviews, pictures, colours with the product_id of each, sizes with their price and stock, description, specifications and breadcrumb. When sizes have different prices, price is the lowest one, as the page shows it, and can be that of a size that is sold out: variants gives each size's own. Reads the Saudi Arabia store unless the link or country names another one (UAE, Bahrain, Kuwait, Qatar, Oman), in English or Arabic. The delivery date is the one the page shows before a shopper picks an area. The page shows no delivery price, so shipping_price is null. The rating is in half stars, as the page draws it. An id or a link that leads to no product fails with a not_found error.

### How do I automatically get Centrepoint product on centrepointstores.com?

Ask an AI agent connected to Reduck to run reduck/centrepointstores.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/centrepointstores.com/get-product

### Is there a centrepointstores.com API to get Centrepoint product?

You do not need one. "Get Centrepoint product" drives the real centrepointstores.com pages in a browser, so it works whether or not centrepointstores.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country, language.

### What does it return?

It returns url, name, brand, color, price, colors, coupon, images, rating, reviews, currency, delivery, ships_to, variants, condition, breadcrumb, list_price, product_id, returnable, description, availability, review_count, shipping_price, specifications.

### Do I need to be logged in to centrepointstores.com?

No. It only uses pages of centrepointstores.com that are reachable without signing in.

### Does it change anything on centrepointstores.com, or only read data?

It only reads. It looks things up on centrepointstores.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/centrepointstores.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/centrepointstores.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/centrepointstores.com/get-product
