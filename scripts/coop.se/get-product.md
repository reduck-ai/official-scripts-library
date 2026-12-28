# Get Coop.se product

Automatically get Coop.se product on coop.se. Read one product of the Coop online grocery store (coop.se) from its URL, or from its EAN id as Search Coop.se products returns it: name, brand, package size, price in SEK, the ordinary price and the offer when one runs (its label as the page writes it, such as "2 för 30 kr", the number to buy, and whether it is for members only), comparative price, labels, category, ingredients, country of origin and picture. Prices are those of the assortment the page names in ships_to (by default home delivery in Stockholm). Coop shows no rating, review or delivery line on its product pages: those fields are null. A product that Coop does not sell is refused with an error.

- Site: coop.se
- Address: `reduck/coop.se/get-product`
- Updated: 2026-12-26 (v3)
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
- `price` (number | null, required): The price of one item: the offer's price per item when an offer runs, else the ordinary price.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `deal` (object | null, optional)
- `brand` (string | null, optional)
- `labels` (array, optional)
- `category` (string | null, optional)
- `list_price` (number | null, optional): The ordinary price (Ord. pris) when an offer runs, else null.
- `ingredients` (string | null, optional)
- `package_size` (string | null, optional)
- `comparative_price` (string | null, optional)
- `country_of_origin` (string | null, optional)

## FAQ

### What does "Get Coop.se product" do?

Read one product of the Coop online grocery store (coop.se) from its URL, or from its EAN id as Search Coop.se products returns it: name, brand, package size, price in SEK, the ordinary price and the offer when one runs (its label as the page writes it, such as "2 för 30 kr", the number to buy, and whether it is for members only), comparative price, labels, category, ingredients, country of origin and picture. Prices are those of the assortment the page names in ships_to (by default home delivery in Stockholm). Coop shows no rating, review or delivery line on its product pages: those fields are null. A product that Coop does not sell is refused with an error.

### How do I automatically get Coop.se product on coop.se?

Ask an AI agent connected to Reduck to run reduck/coop.se/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coop.se/get-product

### Is there a coop.se API to get Coop.se product?

You do not need one. "Get Coop.se product" drives the real coop.se pages in a browser, so it works whether or not coop.se offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, deal, name, brand, price, images, labels, rating, category, currency, delivery, ships_to, condition, list_price, ingredients, availability, package_size, review_count, shipping_price, comparative_price, country_of_origin.

### Do I need to be logged in to coop.se?

No. It only uses pages of coop.se that are reachable without signing in.

### Does it change anything on coop.se, or only read data?

It only reads. It looks things up on coop.se and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coop.se/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coop.se/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coop.se/get-product
