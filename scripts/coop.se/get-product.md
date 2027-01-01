# Get Coop.se product

Automatically get Coop.se product on coop.se. Read one product of the Coop online grocery store (coop.se) from its URL, or from its EAN id as Search Coop.se products returns it: name, brand, package size, price in SEK of one item, list price, coupon, deposit (pant), comparative price, labels, category, ingredients, country of origin and picture. An offer that asks something of the shopper is a coupon, in the page's words: buy several ("2 för 35 kr") or be a Coop member ("Medlemspris 25 kr/st"); price is then the ordinary price of one item. An offer for everyone is in price, with the earlier price in list_price. deal gives the parts of either offer: its label, the number to buy, the limit per household and its end. Prices are those of the assortment for ships_to: home delivery in Stockholm by default, or a Swedish postcode, which also gives the next delivery time. Coop shows no rating or review on its product pages: those fields are null. A product that Coop does not sell is refused with an error.

- Site: coop.se
- Address: `reduck/coop.se/get-product`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coop.se/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coop.se/get-product
```

## Input

- `id` (string, optional): The product's EAN, as id of Search Coop.se products. Used when url is not given.
- `url` (string, optional): The product's page on coop.se, as url of Search Coop.se products.
- `zipCode` (string, optional): A Swedish postcode (41101) to show the price of the store that delivers there. Default: home delivery in Stockholm.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of one item without the coupon, its deposit (pant) not included. For a product sold by weight, the price the page gives per item (kr/st).
- `coupon` (string | null, required): What to do to pay less than price, in the page's words: buy several (2 för 35 kr) or be a Coop member (Medlemspris 25 kr/st). Null when there is no such offer.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `list_price` (number | null, required): The earlier price the page shows beside a reduced price, else null. list_price_label says which one it is.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `deal` (object | null, optional)
- `brand` (string | null, optional)
- `labels` (array, optional)
- `deposit` (number | null, optional): The refundable deposit added to price at checkout. Null when there is none.
- `category` (string | null, optional)
- `ingredients` (string | null, optional)
- `package_size` (string | null, optional)
- `list_price_label` (string | null, optional)
- `comparative_price` (string | null, optional): The price per kilo or litre that goes with price.
- `country_of_origin` (string | null, optional)

## FAQ

### What does "Get Coop.se product" do?

Read one product of the Coop online grocery store (coop.se) from its URL, or from its EAN id as Search Coop.se products returns it: name, brand, package size, price in SEK of one item, list price, coupon, deposit (pant), comparative price, labels, category, ingredients, country of origin and picture. An offer that asks something of the shopper is a coupon, in the page's words: buy several ("2 för 35 kr") or be a Coop member ("Medlemspris 25 kr/st"); price is then the ordinary price of one item. An offer for everyone is in price, with the earlier price in list_price. deal gives the parts of either offer: its label, the number to buy, the limit per household and its end. Prices are those of the assortment for ships_to: home delivery in Stockholm by default, or a Swedish postcode, which also gives the next delivery time. Coop shows no rating or review on its product pages: those fields are null. A product that Coop does not sell is refused with an error.

### How do I automatically get Coop.se product on coop.se?

Ask an AI agent connected to Reduck to run reduck/coop.se/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coop.se/get-product

### Is there a coop.se API to get Coop.se product?

You do not need one. "Get Coop.se product" drives the real coop.se pages in a browser, so it works whether or not coop.se offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, deal, name, brand, price, coupon, images, labels, rating, deposit, category, currency, delivery, ships_to, condition, list_price, ingredients, availability, package_size, review_count, shipping_price, list_price_label, comparative_price, country_of_origin.

### Do I need to be logged in to coop.se?

No. It only uses pages of coop.se that are reachable without signing in.

### Does it change anything on coop.se, or only read data?

It only reads. It looks things up on coop.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coop.se/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coop.se/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coop.se/get-product
