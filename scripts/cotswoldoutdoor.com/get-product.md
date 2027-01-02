# Get Cotswold Outdoor product

Automatically get Cotswold Outdoor product on cotswoldoutdoor.com. Get one product of Cotswold Outdoor (cotswoldoutdoor.com, UK) from its page address or its product code: name, brand, price in pounds, price before a discount (RRP or the shop's former price), coupon, promotion, stock and delivery line, delivery price, pictures, colours and sizes with their own price and stock, other models, description, highlights, specifications, rating and review count. The page has one price per colour: the address or colour_id picks it, else the shop's default colour. The shop shows a delivery date, and the stock line, only once a size is chosen: pass size to get them. A product with a single size needs none. shipping_price is 0 when the page says the product qualifies for free delivery, and null when it only gives the order amount that makes delivery free. zipCode, a UK postcode, sets the place of the shop's store picker: with a size, stores then lists the nearest stores and when the product can be collected there. Home delivery is the same for the whole UK. Some products, such as gas cartridges, are sold for collection in a store only: delivery then says so. A product that is sold out in every colour has a null price, and availability says so. reviews gives the latest five reviews when the shop's review service answers, and null when it does not. A product that does not exist fails with an error that says so.

- Site: cotswoldoutdoor.com
- Address: `reduck/cotswoldoutdoor.com/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cotswoldoutdoor.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cotswoldoutdoor.com/get-product
```

## Input

- `url` (string, optional): The product's page on cotswoldoutdoor.com, as Search Cotswold Outdoor products gives it. Give this or product_id.
- `size` (string, optional): The size to select, as sizes names it (for example M). Its price, stock line and delivery date are then returned.
- `zipCode` (string, optional): A UK postcode (LS1 4DY), set in the shop's store picker: ships_to then names it. With a size, or on a product with a single size, stores lists the nearest stores.
- `colour_id` (integer, optional): The colour to read, by its id from colours. Default: the colour in url, else the shop's default colour.
- `product_id` (string, optional): The product code, for example B12AE90462. Give this or url.

## Output

- `url` (string, required): The page of the product, in the colour that was read.
- `name` (string, required)
- `price` (number | null, required): The price the page shows for the colour, and the size when one is selected, after its discount and without the coupon. Null when the product is sold out.
- `coupon` (string | null, required): What the shopper must do to pay less than price, and what it saves, in the page's words: the promotion above the buy button or the label on the picture, when it states a saving. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): What the page says of the cost of delivery, then the delivery date of the selected size. For a product sold for collection in a store only, the page's line that says it is not delivered.
- `ships_to` (string | null, required): The place set in the store picker by zipCode. Null without one: the page then names no place, and its delivery is the same for the whole UK.
- `condition` (string | null, required): Null: the page states no condition.
- `product_id` (string, required)
- `availability` (string | null, required): The stock line of the page, else its first delivery line: the delivery date of the selected size, or what the page says of free delivery when no size is selected. For a product sold for collection only, the collection line of the nearest store that has it when zipCode is given, else the page's line that says it is not delivered.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says the product qualifies for free delivery. Null when it only gives the order amount that makes delivery free, or when the product is sold for collection only.
- `fit` (string | null, optional): The shop's advice on the size.
- `size` (string | null, optional): The selected size. Null when none is.
- `badge` (string | null, optional): The other label on the picture, for example Exclusive or Click + Collect Only.
- `brand` (string | null, optional)
- `sizes` (array, optional): The sizes of the colour, in page order.
- `colour` (string | null, optional)
- `gender` (string | null, optional)
- `models` (array, optional): The models the page offers a choice of, this product included, for example the volumes of a rucksack. Empty when the page shows none.
- `notice` (string | null, optional): A text of its own that the page writes above its buy button. Null when it writes none.
- `stores` (array | null, optional): The stores nearest to zipCode, with when the selected size can be collected there. Null without zipCode, or when no size is selected.
- `colours` (array, optional): The colours the page offers. Empty when the product is sold out.
- `reviews` (array | null, optional): The latest five reviews. Null when this run could not read them.
- `summary` (string | null, optional)
- `colour_id` (integer, optional)
- `promotion` (string | null, optional): The promotion the page writes above its buy button, with its condition. Null when it shows none.
- `breadcrumb` (array, optional)
- `highlights` (array, optional): The features of the page's In a nutshell block.
- `list_price` (number | null, optional)
- `shop_terms` (array, optional): The lines under the buy button: free delivery, collection, price match, returns.
- `description` (string | null, optional)
- `discount_label` (string | null, optional): The discount label on the picture, for example -30%.
- `specifications` (array, optional)

## FAQ

### What does "Get Cotswold Outdoor product" do?

Get one product of Cotswold Outdoor (cotswoldoutdoor.com, UK) from its page address or its product code: name, brand, price in pounds, price before a discount (RRP or the shop's former price), coupon, promotion, stock and delivery line, delivery price, pictures, colours and sizes with their own price and stock, other models, description, highlights, specifications, rating and review count. The page has one price per colour: the address or colour_id picks it, else the shop's default colour. The shop shows a delivery date, and the stock line, only once a size is chosen: pass size to get them. A product with a single size needs none. shipping_price is 0 when the page says the product qualifies for free delivery, and null when it only gives the order amount that makes delivery free. zipCode, a UK postcode, sets the place of the shop's store picker: with a size, stores then lists the nearest stores and when the product can be collected there. Home delivery is the same for the whole UK. Some products, such as gas cartridges, are sold for collection in a store only: delivery then says so. A product that is sold out in every colour has a null price, and availability says so. reviews gives the latest five reviews when the shop's review service answers, and null when it does not. A product that does not exist fails with an error that says so.

### How do I automatically get Cotswold Outdoor product on cotswoldoutdoor.com?

Ask an AI agent connected to Reduck to run reduck/cotswoldoutdoor.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cotswoldoutdoor.com/get-product

### Is there a cotswoldoutdoor.com API to get Cotswold Outdoor product?

You do not need one. "Get Cotswold Outdoor product" drives the real cotswoldoutdoor.com pages in a browser, so it works whether or not cotswoldoutdoor.com offers an API for this.

### What information do I need to provide?

Optional: url, size, zipCode, colour_id, product_id.

### What does it return?

It returns fit, url, name, size, badge, brand, price, sizes, colour, coupon, gender, images, models, notice, rating, stores, colours, reviews, summary, currency, delivery, ships_to, colour_id, condition, promotion, breadcrumb, highlights, list_price, product_id, shop_terms, description, availability, review_count, discount_label, shipping_price, specifications.

### Do I need to be logged in to cotswoldoutdoor.com?

No. It only uses pages of cotswoldoutdoor.com that are reachable without signing in.

### Does it change anything on cotswoldoutdoor.com, or only read data?

It only reads. It looks things up on cotswoldoutdoor.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cotswoldoutdoor.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cotswoldoutdoor.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cotswoldoutdoor.com/get-product
