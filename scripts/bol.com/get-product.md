# Get bol.com product

Automatically get bol.com product on bol.com. Get one bol.com product: title, brand, seller, price in euros, rating and delivery promise.

- Site: bol.com
- Address: `reduck/bol.com/get-product`
- Updated: 2026-12-28 (v14)
- Author: Reduck AI (reduck)

## About

Use it to check a price or an offer on the Dutch store. Give a product id or link. You also get the price for Select members and whether an offer is on sale now. A product with no offer shows as not available, with no price. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bol.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bol.com/get-product
```

## Input

- `product` (string, required): A bol.com product id as returned by Search bol.com products (for example 9300000000353594), or the link of a bol.com product page.
- `country` (string, optional): The country of the store, as bol.com's country picker offers it: NL (Netherlands) or BE (Belgium). Prices, stock and delivery are those of that country.
- `zipCode` (string, optional): A postcode of the Netherlands (for example 9711LM), set as the page's own location dialog does: the delivery options are then those of that postcode, and ships_to names it. The pages of some products have no such dialog: ships_to then names the country, for which their delivery line is. Only with country NL: bol.com's Belgian store has no postcode picker, and a zipCode with country BE fails.

## Output

- `url` (string | null, required): The product page link, in the form this script takes.
- `name` (string | null, required): The product name as the page writes it.
- `coupon` (string | null, required): What the shopper must do to pay less than price, and what it saves, in the page's words, in Dutch, with its condition: "Bespaar direct € 2,00 met deze Select-deal" (with a Select membership), "2 × 12,34 (5% korting)" (the price of each when buying 2), "2 + 1 gratis: 2+1 gratis op wasstrip". Several are separated by "; ". Null when the page shows none.
- `ships_to` (string | null, required): The place the page names for its delivery, as it writes it: the postcode when zipCode is set (for example 9711LM), else the country of the store (Nederland or België).
- `productId` (string, required)
- `list_price` (number | null, required): The price before a discount that the page strikes through beside price. Null when it strikes none: bol.com writes its advised and usual prices without striking them, see reference_price.
- `brand` (string | null, optional)
- `price` (number | null, optional): The price of the best offer, the one the page shows first, without the coupon. Null when no offer is on sale.
- `images` (array, optional): Every picture of the product page, main one first, each in its largest size.
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `offerId` (string | null, optional)
- `currency` (string | null, optional): The currency of price (EUR). Null when price is null.
- `delivery` (string | null, optional): The delivery line of the best offer, in Dutch, for example "Uiterlijk 16 december in huis".
- `available` (boolean, optional)
- `condition` (string | null, optional): The condition of the best offer, in Dutch, for example "Refurbished - Licht gebruikt" or "Tweedehands - Als nieuw". Null for a new product.
- `description` (string | null, optional)
- `reviewCount` (integer | null, optional)
- `selectPrice` (number | null, optional): The price for Select members, when the page shows one.
- `availability` (string | null, optional): The stock line of the best offer, else its delivery line, in Dutch. "Niet leverbaar" when no offer is on sale.
- `review_count` (integer | null, optional): The number of reviews that rating is the average of. Null when there are none.
- `shipping_price` (number | null, optional): 0 when the page says that the price includes delivery. Null when delivery is free only from a minimum order.
- `reference_price` (number | null, optional): The higher price the page writes under price, not struck through. reference_price_label says what it is. Null when it shows none.
- `delivery_options` (array, optional): The delivery option lines the page shows for that postcode, in Dutch, for example "Ook zondag in huis (bestel voor za 23:00)" or "Alleen standaard bezorgopties". Empty when no postcode is set.
- `deliveryDescription` (string | null, optional)
- `reference_price_label` (string | null, optional): What reference_price is, in the page's words: "Adviesprijs" (the price the maker advises) or "Meest getoonde prijs in de laatste 90 dagen, promoties uitgezonderd" (the price shown most in the last 90 days).

## FAQ

### What does "Get bol.com product" do?

Fetch one bol.com product page (Netherlands, Dutch site) by product id or page link: name, link, brand, seller of the best offer, offer id, price in euros and the price for Select members, coupon (how to pay less than the price: a Select membership, a quantity, 2 + 1 gratis, cashback, with its conditions), rating, review count, availability, condition, delivery line and shipping price, every picture (main one first) and description, and whether an offer is on sale now. A product with no offer returns available false and no price. An id or link that is not a bol.com product fails with an error that says so.

### How do I automatically get bol.com product on bol.com?

Ask an AI agent connected to Reduck to run reduck/bol.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bol.com/get-product

### Is there a bol.com API to get bol.com product?

You do not need one. "Get bol.com product" drives the real bol.com pages in a browser, so it works whether or not bol.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country, zipCode.

### What does it return?

It returns url, name, brand, price, coupon, images, rating, seller, offerId, currency, delivery, ships_to, available, condition, productId, list_price, description, reviewCount, selectPrice, availability, review_count, shipping_price, reference_price, delivery_options, deliveryDescription, reference_price_label.

### Do I need to be logged in to bol.com?

No. It only uses pages of bol.com that are reachable without signing in.

### Does it change anything on bol.com, or only read data?

It only reads. It looks things up on bol.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bol.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bol.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bol.com/get-product
