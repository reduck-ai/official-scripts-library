# Get Castorama.pl product

Automatically get Castorama.pl product on castorama.pl. Fetch one castorama.pl (Castorama Poland) product page by its link or its product id, from Search Castorama.pl products. Returns the name, price and struck-through list price in złoty, coupon, unit price, rating and review count, the seller (Castorama or a partner seller), the home delivery and store pickup lines with whether each is available, description, features, technical specifications, manuals, pictures and breadcrumb. For products sold by the pack, price is the price of the pack and unit_price the price of a square metre. coupon gives the promotion lines that the page shows under the price, null when it shows none; an offer on the whole basket that the site announces only on its home page is not in it. Price, stock and delivery are for a Polish postcode and its nearest store: pass zipCode, or leave it out for Warsaw (00-001). ships_to names the area. shipping_price is 0 when the product is marked as delivered free, else null, as the site gives the cost only at checkout. An unknown id or a link that is not a product page fails with an error that says so.

- Site: castorama.pl
- Address: `reduck/castorama.pl/get-product`
- Updated: 2026-12-27 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/castorama.pl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/castorama.pl/get-product
```

## Input

- `product` (string, required): A castorama.pl product link (ends with <id>_CAPL.prd) or the product id returned by Search Castorama.pl products, for example 5035048648919.
- `zipCode` (string, optional): A Polish postcode to deliver to, for example 30-001, as the site's postcode box takes it. Without it, Warsaw (00-001).

## Output

- `url` (string | null, required)
- `name` (string | null, required)
- `price` (number | null, required): The price of one piece or one pack, taxes included, without the coupon.
- `productId` (string, required)
- `unit` (string | null, optional): The unit of unit_price, for example m².
- `badge` (string | null, optional)
- `coupon` (string | null, optional): The promotion lines the page shows under the price: what to do to pay less than price, in the site's words. Several are separated by " | ". Null when it shows none.
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `manuals` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The home delivery line, when home delivery is available.
- `features` (array, optional)
- `ships_to` (string | null, optional): The delivery area the page names (Rejon dostawy 30-001).
- `condition` (string | null, optional): Null: the site states no condition.
- `price_per` (string | null, optional): What price buys, as the site writes it: szt., opak., kpl.
- `breadcrumb` (array, optional)
- `fulfilment` (array, optional): Each home delivery and store pickup line of the page.
- `list_price` (number | null, optional): The struck-through price, for the same piece or pack: the lowest price of the 30 days before the reduction. Null without one.
- `unit_price` (number | null, optional): The price per unit of measure, when the page shows one.
- `description` (string | null, optional)
- `availability` (string | null, optional): The first delivery or pickup line of an option the shopper can get, else the first line.
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): 0 when the product is marked as delivered free, else null.
- `specifications` (array, optional)

## FAQ

### What does "Get Castorama.pl product" do?

Fetch one castorama.pl (Castorama Poland) product page by its link or its product id, from Search Castorama.pl products. Returns the name, price and struck-through list price in złoty, coupon, unit price, rating and review count, the seller (Castorama or a partner seller), the home delivery and store pickup lines with whether each is available, description, features, technical specifications, manuals, pictures and breadcrumb. For products sold by the pack, price is the price of the pack and unit_price the price of a square metre. coupon gives the promotion lines that the page shows under the price, null when it shows none; an offer on the whole basket that the site announces only on its home page is not in it. Price, stock and delivery are for a Polish postcode and its nearest store: pass zipCode, or leave it out for Warsaw (00-001). ships_to names the area. shipping_price is 0 when the product is marked as delivered free, else null, as the site gives the cost only at checkout. An unknown id or a link that is not a product page fails with an error that says so.

### How do I automatically get Castorama.pl product on castorama.pl?

Ask an AI agent connected to Reduck to run reduck/castorama.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/castorama.pl/get-product

### Is there a castorama.pl API to get Castorama.pl product?

You do not need one. "Get Castorama.pl product" drives the real castorama.pl pages in a browser, so it works whether or not castorama.pl offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns url, name, unit, badge, price, coupon, images, rating, seller, manuals, currency, delivery, features, ships_to, condition, price_per, productId, breadcrumb, fulfilment, list_price, unit_price, description, availability, review_count, shipping_price, specifications.

### Do I need to be logged in to castorama.pl?

No. It only uses pages of castorama.pl that are reachable without signing in.

### Does it change anything on castorama.pl, or only read data?

It only reads. It looks things up on castorama.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/castorama.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/castorama.pl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/castorama.pl/get-product
