# Get Back Market France product

Automatically get Back Market France product on backmarket.fr. Get a Back Market France product with the price, grade, seller and warranty of its offer.

- Site: backmarket.fr
- Address: `reduck/backmarket.fr/get-product`
- Updated: 2026-12-19 (v6)
- Author: Reduck AI (reduck)

## About

Give it the product link from the search script. You get the title, brand, model, color, price when new, and the offer for the grade: price in euros, condition, seller, warranty and delivery dates. You also get the other grades and variants and if the product is out of stock. A link that is not a product page fails. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.fr/get-product
```

## Input

- `link` (string, required): Product page link on www.backmarket.fr, from Search Back Market France products, e.g. https://www.backmarket.fr/fr-fr/p/<name>/<id>?l=10

## Output

- `url` (string, required): The product page link, with the grade in its l parameter.
- `price` (number | null, required): The price to pay that the page shows first: the price of the offer for the grade and options the link selects. Null when the page shows no offer (out of stock).
- `images` (array, required): Every picture of the product gallery, main one first.
- `choices` (array, required): The grade and variant pickers of the page, as the site gives them.
- `productId` (string, required)
- `name` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `model` (string | null, optional)
- `offer` (object | null, optional): The offer the page shows for the selected grade and options. Null when the product is out of stock.
- `rating` (number | null, optional): The average rating of the product, out of 5. Null when no one rated it.
- `category` (string | null, optional)
- `currency` (string | null, optional): The currency of price, as a code (EUR). Null when price is null.
- `delivery` (string | null, optional): The delivery line of the page, in its words (Livraison gratuite, 22 - 23 déc.). Null when the page shows none.
- `condition` (string | null, optional): The condition grade of the shown offer, in the page's words (État correct, Très bon état). Null when out of stock.
- `description` (string | null, optional)
- `productType` (string | null, optional)
- `availability` (string | null, optional): The stock line of the offer when the page shows one, else its delivery line.
- `isOutOfStock` (boolean | null, optional)
- `priceWhenNew` (number | null, optional): The price of the product when new, in euros, that the page shows struck through beside the price.
- `review_count` (integer | null, optional): The number of reviews shown beside the rating.
- `shipping_price` (number | null, optional): What delivery adds to price, in euros: 0 when delivery is free. Null when out of stock.

## FAQ

### What does "Get Back Market France product" do?

Fetch one backmarket.fr product page from its link (as Search Back Market France products returns it, the grade is the l parameter). Returns the title, brand, model, color, type (new or refurbished), the price to pay (the price of the offer the page shows for that grade and options) in EUR, the price when new, every picture of the gallery, and that offer: offer id, price, condition grade, seller (name, country, city, seller since), warranty, delivery dates and whether delivery is free. Also returns the grade and variant choices the page offers, each with its price, and whether the product is out of stock. A link that is not a product page fails with an error.

### How do I automatically get Back Market France product on backmarket.fr?

Ask an AI agent connected to Reduck to run reduck/backmarket.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.fr/get-product

### Is there a backmarket.fr API to get Back Market France product?

You do not need one. "Get Back Market France product" drives the real backmarket.fr pages in a browser, so it works whether or not backmarket.fr offers an API for this.

### What information do I need to provide?

Required: link.

### What does it return?

It returns url, name, brand, color, model, offer, price, images, rating, choices, category, currency, delivery, condition, productId, description, productType, availability, isOutOfStock, priceWhenNew, review_count, shipping_price.

### Do I need to be logged in to backmarket.fr?

No. It only uses pages of backmarket.fr that are reachable without signing in.

### Does it change anything on backmarket.fr, or only read data?

It only reads. It looks things up on backmarket.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.fr/get-product
