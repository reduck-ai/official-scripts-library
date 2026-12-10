# Get Aaron's product

Automatically get Aaron's product on aarons.com. Read one Aaron's (rent-to-own) product from its URL or its SKU: title, brand, SKU, URL, category path, pictures, deal badge and sale label, the monthly lease payment with the payment before the discount and its term, the weekly lease payment of the selected plan with the payment before the discount, the cash price, the rating and review count, the delivery line and the ZIP it is for, the description and the specifications (name and value). Prices are lease payments as the site shows them; Aaron's shows them only to a browser with a delivery location (store) set. The reviews themselves are in a Bazaarvoice panel of their own.

- Site: aarons.com
- Address: `reduck/aarons.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aarons.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aarons.com/get-product
```

## Input

- `sku` (string, optional): Aaron's item id, e.g. 7301F0C. Give url or sku.
- `url` (string, optional): The product page on www.aarons.com, e.g. https://www.aarons.com/7301F0C.html (the url of a search or deals item).

## Output

- `sku` (string, required): Aaron's item id.
- `url` (string, required): The product page read.
- `title` (string, required): Product name.
- `images` (array, required): Every product picture, full size, in page order.
- `currency` (string, required): USD.
- `specifications` (array, required): Specifications in page order.
- `badge` (string | null, optional): Deal badge, e.g. UP TO 40% OFF.
- `brand` (string | null, optional): Brand name.
- `rating` (number | null, optional): Average rating out of 5, one decimal as shown, null without reviews.
- `delivery` (string | null, optional): Delivery line as written, e.g. Free Delivery: Estimated 5-7 business days.
- `image_url` (string | null, optional): Main product picture, full size.
- `cash_price` (number | null, optional): Cash price, USD, as the payment overview states.
- `categories` (array, optional): Breadcrumb path, e.g. Electronics, TVs.
- `sale_label` (string | null, optional): Sale label above the weekly payment, e.g. Sale.
- `description` (string | null, optional): Product description.
- `delivery_zip` (string | null, optional): ZIP code the availability, payment and delivery are for.
- `monthly_term` (string | null, optional): The term as written, e.g. /mo. for 18 months, plus tax.
- `review_count` (integer | null, optional): Number of reviews shown next to the rating.
- `weekly_price` (number | null, optional): Weekly lease payment of the selected plan, USD, before tax.
- `monthly_price` (number | null, optional): Monthly lease payment, USD, before tax.
- `weekly_list_price` (number | null, optional): The weekly payment it was, USD, when shown.
- `monthly_list_price` (number | null, optional): Struck-through monthly payment, USD, when shown.

## FAQ

### What does "Get Aaron's product" do?

Read one Aaron's (rent-to-own) product from its URL or its SKU: title, brand, SKU, URL, category path, pictures, deal badge and sale label, the monthly lease payment with the payment before the discount and its term, the weekly lease payment of the selected plan with the payment before the discount, the cash price, the rating and review count, the delivery line and the ZIP it is for, the description and the specifications (name and value). Prices are lease payments as the site shows them; Aaron's shows them only to a browser with a delivery location (store) set. The reviews themselves are in a Bazaarvoice panel of their own.

### How do I automatically get Aaron's product on aarons.com?

Ask an AI agent connected to Reduck to run reduck/aarons.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/get-product

### Is there a aarons.com API to get Aaron's product?

You do not need one. "Get Aaron's product" drives the real aarons.com pages in a browser, so it works whether or not aarons.com offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, url, badge, brand, title, images, rating, currency, delivery, image_url, cash_price, categories, sale_label, description, delivery_zip, monthly_term, review_count, weekly_price, monthly_price, specifications, weekly_list_price, monthly_list_price.

### Do I need to be logged in to aarons.com?

No. It only uses pages of aarons.com that are reachable without signing in.

### Does it change anything on aarons.com, or only read data?

It only reads. It looks things up on aarons.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aarons.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aarons.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aarons.com/get-product
