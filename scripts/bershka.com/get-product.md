# Get Bershka product

Automatically get Bershka product on bershka.com. Get a Bershka France product with every colour, its price in euros and the stock state of each size.

- Site: bershka.com
- Address: `reduck/bershka.com/get-product`
- Updated: 2026-12-28 (v6)
- Author: Reduck AI (reduck)

## About

Give a product id or link. You get the name, description and reference, and for each colour every size in each length, with the id that the Add Bershka product to cart script takes. A product id that Bershka does not know gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bershka.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bershka.com/get-product
```

## Input

- `product` (string, required): Product id (such as the productId of Search Bershka products) or the link of a Bershka product page.
- `country` (string, optional): Country to shop from and deliver to, as a two-letter code such as FR, ES, GB or TN: the store of that country, with its prices and currency. Default: the store of the link, else France.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Price of the colour the page shows first, without the coupon: the colour of the link (its colorId), else the product's own colour.
- `colors` (array, required): Every colour of the product, each with every size.
- `coupon` (string | null, required): What to do to pay less than price and what it saves, in the site's words: the discount for buying several products that carry the same label (Combo Wins). Null when the page shows none.
- `images` (array, required): Every picture of the colour the page shows first, in the order of the page, main picture first.
- `rating` (number | null, required): Null: Bershka shows no rating.
- `currency` (string, required): Currency of the prices, as an ISO code.
- `delivery` (string | null, required): The home delivery line of the page, in its words, such as free delivery from a minimum basket. Null when the page shows none.
- `ships_to` (string | null, required): Country the page names, which it sells and delivers to.
- `condition` (string | null, required): Null: Bershka states no condition.
- `productId` (string, required)
- `description` (string | null, required)
- `availability` (string | null, required): The stock line of the colour the page shows first (sold out, coming soon), else the first pickup or delivery line, in the page's words.
- `review_count` (integer | null, required): Null: Bershka shows no reviews.
- `shipping_price` (number | null, required): Null: the price of home delivery depends on a minimum basket, which the delivery line gives.
- `displayReference` (string | null, required): Reference the page shows.
- `benefits` (array, optional): Every line the page shows under the product on store pickup, home delivery and returns, in its words.
- `oldPrice` (number | null, optional): Price before the reduction of the colour the page shows first, or null.

## FAQ

### What does "Get Bershka product" do?

Get one Bershka (bershka.com) product from its product id or its link, in the store of the country you give, with its prices and currency; the default is the store of the link, else France. Gives the name, description, reference, pictures, price and price before a reduction, the stock line, the home delivery line and the other pickup and returns lines of the page, and every colour with its price, link, and every size once for each length it comes in (short, regular, long), with its offerId (the id that Add Bershka product to cart takes, for the store of France), price and stock state. Bershka shows no rating, review or condition. A product id that the store does not know gives an error that tells you to search again, and so does a country where Bershka does not sell online.

### How do I automatically get Bershka product on bershka.com?

Ask an AI agent connected to Reduck to run reduck/bershka.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bershka.com/get-product

### Is there a bershka.com API to get Bershka product?

You do not need one. "Get Bershka product" drives the real bershka.com pages in a browser, so it works whether or not bershka.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country.

### What does it return?

It returns url, name, price, colors, coupon, images, rating, benefits, currency, delivery, oldPrice, ships_to, condition, productId, description, availability, review_count, shipping_price, displayReference.

### Do I need to be logged in to bershka.com?

No. It only uses pages of bershka.com that are reachable without signing in.

### Does it change anything on bershka.com, or only read data?

It only reads. It looks things up on bershka.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bershka.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bershka.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bershka.com/get-product
