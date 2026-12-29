# Get Aaron's product

Automatically get Aaron's product on aarons.com. Read one Aaron's (rent-to-own) product from its URL or its SKU, for a US ZIP code: name, brand, category path, pictures, deal badge and sale label, the weekly and monthly lease payments with the payments before the discount, every lease plan with its term, its payment due today and its total cost, the cash price, the stock or delivery line, the delivery price, the place they are for, the rating and review count, the description and the specifications. price is one weekly lease payment of the selected plan, as the page shows it first, not the price of the whole product: total_cost and cash_price give that. The reviews themselves are read by get-product-reviews.

- Site: aarons.com
- Address: `reduck/aarons.com/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aarons.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aarons.com/get-product
```

## Input

- `sku` (string, optional): Aaron's item id, e.g. 7301F0C. Give url or sku.
- `url` (string, optional): The product page on www.aarons.com, e.g. https://www.aarons.com/7301F0C.html (the url of a search or deals item).
- `zipCode` (string, optional): US ZIP code to deliver to, e.g. 30303: payments, stock and delivery are for the store that serves it. Without it, the site picks the ZIP code from the browser's address, or 30303 (Atlanta) when no store serves that one, and ships_to says which. A ZIP code no Aaron's store serves is refused.

## Output

- `sku` (string, required): Aaron's item id.
- `url` (string, required): The product page read.
- `name` (string, required): Product name.
- `plans` (array, required): The plans the page offers, each with its payments and its total cost. Empty when the page shows no payment.
- `title` (string, required): Product name, the same as name.
- `images` (array, required): Every product picture, main one first, at the size the page draws.
- `currency` (string, required): USD.
- `specifications` (array, required): Specifications in page order.
- `badge` (string | null, optional): Deal badge, e.g. UP TO 40% OFF.
- `brand` (string | null, optional): Brand name.
- `price` (number | null, optional): The payment the page shows first: one weekly lease payment of the selected plan, before tax (price_period says so), not the price of the whole product. total_cost is what the plan costs in all, cash_price what a store asks for the product at once. Null when the page shows no payment.
- `coupon` (string | null, optional): A coupon to use to pay less than price. Aaron's product pages show none, so null.
- `rating` (number | null, optional): Average rating out of 5, one decimal as the site shows it. Null without reviews.
- `delivery` (string | null, optional): Delivery line as written, e.g. Free Delivery: Estimated 5-7 business days. The page can show it on a product out of stock too.
- `ships_to` (string | null, optional): The place the page names, e.g. Deliver to 30303: payments, stock and delivery are for it.
- `condition` (string | null, optional): Condition of the product. Aaron's product pages show none, so null.
- `due_today` (number | null, optional): Payment due at the start of the selected plan, USD, before tax.
- `image_url` (string | null, optional): Main product picture, the first of images.
- `cash_price` (number | null, optional): Cash price, USD, as the payment overview states: to buy the product at once in a participating store, not online.
- `categories` (array, optional): Breadcrumb path, e.g. Electronics, TVs.
- `list_price` (number | null, optional): The struck-through payment beside price, for the same plan. Null when none is struck.
- `sale_label` (string | null, optional): Sale label above the weekly payment, e.g. Sale.
- `total_cost` (number | null, optional): All the payments of the selected plan added up, as the page states it, USD, before tax.
- `description` (string | null, optional): Product description.
- `availability` (string | null, optional): Out of stock when the page says so, else its delivery line, e.g. Free Delivery: Estimated 5-7 business days.
- `delivery_zip` (string | null, optional): ZIP code the availability, payment and delivery are for.
- `monthly_term` (string | null, optional): The term as written, e.g. /mo. for 18 months, plus tax.
- `price_period` (string | null, optional): What price is for, in the page's words, e.g. per week + tax.
- `review_count` (integer | null, optional): Number of reviews behind the rating.
- `weekly_price` (number | null, optional): Weekly lease payment of the selected plan, USD, before tax.
- `monthly_price` (number | null, optional): Monthly lease payment, USD, before tax.
- `shipping_price` (number | null, optional): What delivery adds, USD: 0 when the page says delivery is free. Null when it shows no delivery price.
- `recently_leased` (integer | null, optional): How many were recently leased, when the page says so.
- `weekly_list_price` (number | null, optional): The weekly payment it was, USD, when shown.
- `monthly_list_price` (number | null, optional): Struck-through monthly payment, USD, when shown.

## FAQ

### What does "Get Aaron's product" do?

Read one Aaron's (rent-to-own) product from its URL or its SKU, for a US ZIP code: name, brand, category path, pictures, deal badge and sale label, the weekly and monthly lease payments with the payments before the discount, every lease plan with its term, its payment due today and its total cost, the cash price, the stock or delivery line, the delivery price, the place they are for, the rating and review count, the description and the specifications. price is one weekly lease payment of the selected plan, as the page shows it first, not the price of the whole product: total_cost and cash_price give that. The reviews themselves are read by get-product-reviews.

### How do I automatically get Aaron's product on aarons.com?

Ask an AI agent connected to Reduck to run reduck/aarons.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/get-product

### Is there a aarons.com API to get Aaron's product?

You do not need one. "Get Aaron's product" drives the real aarons.com pages in a browser, so it works whether or not aarons.com offers an API for this.

### What information do I need to provide?

Optional: sku, url, zipCode.

### What does it return?

It returns sku, url, name, badge, brand, plans, price, title, coupon, images, rating, currency, delivery, ships_to, condition, due_today, image_url, cash_price, categories, list_price, sale_label, total_cost, description, availability, delivery_zip, monthly_term, price_period, review_count, weekly_price, monthly_price, shipping_price, specifications, recently_leased, weekly_list_price, monthly_list_price.

### Do I need to be logged in to aarons.com?

No. It only uses pages of aarons.com that are reachable without signing in.

### Does it change anything on aarons.com, or only read data?

It only reads. It looks things up on aarons.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aarons.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aarons.com/get-product
