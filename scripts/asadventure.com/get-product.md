# Get A.S.Adventure product

Automatically get A.S.Adventure product on asadventure.com. Get one product of A.S.Adventure (asadventure.com, Belgium) from its page address or its product code: name, brand, price in euros, price before a discount, coupon, promotion and its condition, stock and delivery line, pictures, colours and sizes with their own price and stock, other models (women, men, kids), description, specifications, rating and review count. price is what one item costs when bought alone. In the shop's bundle sales (Koppelverkoop, Kerstpromo), the reduced price the page shows holds only when any second product is bought with it: it is in coupon_price, and coupon gives the condition. The page has one price per colour: the address or colour_id picks it, else the shop's default colour. The shop shows a delivery date, and the stock line, only once a size is chosen: pass size to get them. A product with a single size needs none. A product that is sold out in every colour shows no price: price is then null, and availability says so. A sold-out colour opens the shop's default colour: colour_id says which one was read. reviews gives the latest five reviews when the shop's review service answers, and null when it does not.

- Site: asadventure.com
- Address: `reduck/asadventure.com/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asadventure.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asadventure.com/get-product
```

## Input

- `url` (string, optional): The product's page on asadventure.com, as Search A.S.Adventure products gives it. Give this or product_id.
- `size` (string, optional): The size to select, as sizes names it (for example M). Its price, stock line and delivery date are then returned.
- `language` (string, optional): Language of the shop: Dutch, French or English. Default: the one of url, else Dutch.
- `colour_id` (integer, optional): The colour to read, by its id from colours. Default: the colour in url, else the shop's default colour.
- `product_id` (string, optional): The product code, for example B42A190091. Give this or url.

## Output

- `url` (string, required): The page of the product, in the colour that was read.
- `name` (string, required)
- `price` (number | null, required): What one item costs when bought alone, for the colour, and the size when one is selected. When there is a coupon_price, it is the usual price, which the basket asks for one item. When the sizes have different prices and none is selected, the one of the cheapest size. Null when the product is sold out: the page then shows none.
- `coupon` (string | null, required): What the shopper must do to pay less than price, and what it saves, in the page's words, for example "Koppelverkoop\nKorting geldig bij aankoop van eender welk 2e product. -30%" (30% off when any second product is bought too). "Setprijs" is a lower price when bought as a set, "2e aan -50%" the second one at half price. Null when there is none.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery date line of the selected size, else the shop's delivery offer (free delivery from an amount).
- `ships_to` (string | null, required): Null: the page names no place. Its delivery is the same for all of Belgium.
- `condition` (string | null, required): Null: the page states no condition.
- `product_id` (string, required)
- `availability` (string | null, required): The stock line of the page, else its delivery date. Null when no size is selected: the page then shows neither, and sizes says which are in stock.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page gives free delivery from a minimum amount, and no price under it.
- `fit` (string | null, optional): The shop's advice on the size.
- `size` (string | null, optional): The selected size. Null when none is.
- `badge` (string | null, optional): The other label on the picture, for example Koppelverkoop, Kerstpromo or Expert review.
- `brand` (string | null, optional)
- `sizes` (array, optional): The sizes of the colour, in page order.
- `colour` (string | null, optional)
- `gender` (string | null, optional)
- `models` (array, optional): The other models of the product, for example women, men and kids. Empty when the page shows none.
- `notice` (string | null, optional): What the page warns of above its buy button, for example a product too large for a pickup point. Null when it warns of nothing.
- `colours` (array, optional): The colours the page offers. Empty when the product is sold out.
- `reviews` (array | null, optional): The latest five reviews. Null when this run could not read them.
- `summary` (string | null, optional)
- `colour_id` (integer, optional)
- `promotion` (string | null, optional): The promotion the page writes above its buy button, with its condition. Null when it shows none.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The price the page strikes through, when price is reduced with no condition. Null otherwise.
- `shop_terms` (array, optional): The lines under the buy button: free delivery, returns, customer service.
- `description` (string | null, optional)
- `coupon_price` (number | null, optional): The reduced price the page shows, which holds only with the condition of coupon. Null when the page shows none.
- `delivery_offer` (string | null, optional): What the page says of the cost of delivery, for example free delivery from 45 euros.
- `discount_label` (string | null, optional): The discount label on the picture, for example -30%. It is the discount of coupon_price when there is one.
- `original_price` (number | null, optional): The original price the page writes under a price reduced several times ("Originele prijs"), when it is neither price nor list_price. Null otherwise.
- `specifications` (array, optional)

## FAQ

### What does "Get A.S.Adventure product" do?

Get one product of A.S.Adventure (asadventure.com, Belgium) from its page address or its product code: name, brand, price in euros, price before a discount, coupon, promotion and its condition, stock and delivery line, pictures, colours and sizes with their own price and stock, other models (women, men, kids), description, specifications, rating and review count. price is what one item costs when bought alone. In the shop's bundle sales (Koppelverkoop, Kerstpromo), the reduced price the page shows holds only when any second product is bought with it: it is in coupon_price, and coupon gives the condition. The page has one price per colour: the address or colour_id picks it, else the shop's default colour. The shop shows a delivery date, and the stock line, only once a size is chosen: pass size to get them. A product with a single size needs none. A product that is sold out in every colour shows no price: price is then null, and availability says so. A sold-out colour opens the shop's default colour: colour_id says which one was read. reviews gives the latest five reviews when the shop's review service answers, and null when it does not.

### How do I automatically get A.S.Adventure product on asadventure.com?

Ask an AI agent connected to Reduck to run reduck/asadventure.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asadventure.com/get-product

### Is there a asadventure.com API to get A.S.Adventure product?

You do not need one. "Get A.S.Adventure product" drives the real asadventure.com pages in a browser, so it works whether or not asadventure.com offers an API for this.

### What information do I need to provide?

Optional: url, size, language, colour_id, product_id.

### What does it return?

It returns fit, url, name, size, badge, brand, price, sizes, colour, coupon, gender, images, models, notice, rating, colours, reviews, summary, currency, delivery, ships_to, colour_id, condition, promotion, breadcrumb, list_price, product_id, shop_terms, description, availability, coupon_price, review_count, delivery_offer, discount_label, original_price, shipping_price, specifications.

### Do I need to be logged in to asadventure.com?

No. It only uses pages of asadventure.com that are reachable without signing in.

### Does it change anything on asadventure.com, or only read data?

It only reads. It looks things up on asadventure.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asadventure.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asadventure.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asadventure.com/get-product
