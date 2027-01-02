# Get Appliances Online product

Automatically get Appliances Online product on appliancesonline.com.au. Read one product of Appliances Online (appliancesonline.com.au, Australia) from its link or its id: name, model number, brand, price in Australian dollars, the RRP and the saving when the shop writes them, the coupon (a package to buy, a cashback to claim, a cut that the cart makes, in the shop's words), every promotion with its terms and dates, badges, the pictures of its gallery, description, features, specifications, paid services (installation, care plans), rating, review count and the 10 most recent reviews. The stock line, the delivery line and its price are those of an Australian postcode (Sydney 2000 when none is given), and ships_to names the suburb. A product the shop no longer sells keeps its page: availability says so, and its price is null. A link or an id the shop does not have fails with a not-found error.

- Site: appliancesonline.com.au
- Address: `reduck/appliancesonline.com.au/get-product`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/appliancesonline.com.au/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/appliancesonline.com.au/get-product
```

## Input

- `id` (string, optional): The product's id, instead of url.
- `url` (string, optional): The product's link on appliancesonline.com.au (https://www.appliancesonline.com.au/product/...), as Search Appliances Online products returns it.
- `zipCode` (string, optional): An Australian postcode for the delivery, set as the shop's postcode box does, with the first suburb it suggests. Sydney 2000 when omitted.

## Output

- `id` (string, required): The product's id: Get Appliances Online product takes it.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay, without the coupon. Null for a product the shop no longer sells.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the shop's words: a package to buy, a cashback to claim, a cut that the cart makes. An offer that the shop says is in its price already is in promotions only.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5, one decimal. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the page for the place, with its dates when shown.
- `ships_to` (string | null, required): The place the page names for its delivery.
- `condition` (string | null, required): The condition the page states. Null when it states none.
- `list_price` (number | null, required): The recommended retail price that the shop writes beside a lower price ("$701 off RRP of $1,649"). Null when it writes none.
- `availability` (string | null, required): The stock line of the page for the place, such as "In stock Less than 5 items left - hurry!", "Available to order" or "No longer available Adelaide SA 5000", else its delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says delivery is free to the place. Null when it says there may be a charge, without its amount, or when it does not deliver there.
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional): The shop's own names of the badges on the picture, such as "Lowest Price 90 Days" or "Boxing Day 2026 Deals".
- `reviews` (array | null, optional): The 10 most recent reviews. Null when they did not load.
- `discount` (number | null, optional): The saving the shop writes beside the price, in Australian dollars.
- `features` (array, optional)
- `services` (array, optional): The paid services the page offers with the product: installation, care plans. None is in price.
- `breadcrumb` (array, optional)
- `promotions` (array, optional): Every promotion the page shows for the product, in the shop's words: savings, packages, cashbacks, gifts, warranties.
- `description` (string | null, optional)
- `panel_lines` (array, optional): Each line of the page's panel for the place: delivery, stock, connection, removal of the old appliance.
- `delivery_note` (string | null, optional): What the page adds to its delivery line.
- `specifications` (array, optional)
- `availability_note` (string | null, optional): What the page adds to its stock line, such as the expected delivery date of a product on order.

## FAQ

### What does "Get Appliances Online product" do?

Read one product of Appliances Online (appliancesonline.com.au, Australia) from its link or its id: name, model number, brand, price in Australian dollars, the RRP and the saving when the shop writes them, the coupon (a package to buy, a cashback to claim, a cut that the cart makes, in the shop's words), every promotion with its terms and dates, badges, the pictures of its gallery, description, features, specifications, paid services (installation, care plans), rating, review count and the 10 most recent reviews. The stock line, the delivery line and its price are those of an Australian postcode (Sydney 2000 when none is given), and ships_to names the suburb. A product the shop no longer sells keeps its page: availability says so, and its price is null. A link or an id the shop does not have fails with a not-found error.

### How do I automatically get Appliances Online product on appliancesonline.com.au?

Ask an AI agent connected to Reduck to run reduck/appliancesonline.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/appliancesonline.com.au/get-product

### Is there a appliancesonline.com.au API to get Appliances Online product?

You do not need one. "Get Appliances Online product" drives the real appliancesonline.com.au pages in a browser, so it works whether or not appliancesonline.com.au offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, sku, url, name, brand, price, badges, coupon, images, rating, reviews, currency, delivery, discount, features, services, ships_to, condition, breadcrumb, list_price, promotions, description, panel_lines, availability, review_count, delivery_note, shipping_price, specifications, availability_note.

### Do I need to be logged in to appliancesonline.com.au?

No. It only uses pages of appliancesonline.com.au that are reachable without signing in.

### Does it change anything on appliancesonline.com.au, or only read data?

It only reads. It looks things up on appliancesonline.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/appliancesonline.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/appliancesonline.com.au/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/appliancesonline.com.au/get-product
