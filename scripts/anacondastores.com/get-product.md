# Get Anaconda product

Automatically get Anaconda product on anacondastores.com. Fetch one product page of Anaconda (anacondastores.com, Australian camping, outdoor and sports shop) by its url or id: name, brand, price, coupon, list_price (the full price before a sale), club_price (the price for members of the Adventure Club), colours, sizes, stock, delivery option, delivery rates by zone, rating, the reviews the page shows, pictures, description, features and specifications. price is what a shopper who is not a member pays for one; for a range across sizes it is the low end and price_max the high end. coupon is what to do to pay less, in the page's words: the club price with how to join, and multi-buys; it is null when the page shows none, and a free gift is only in promotion. A product with sizes shows its stock and delivery only once a size is chosen: pass the url or id of one of its sizes. zipCode, an Australian postcode, adds the stock of the nearest stores for Click & Collect in stores, and ships_to names it. delivery_rates gives what the page asks for this product's delivery type in metro, regional and remote areas; the page does not say which area a postcode is in, so shipping_price is null unless delivery costs the same everywhere. A product that does not exist fails with an error that says so.

- Site: anacondastores.com
- Address: `reduck/anacondastores.com/get-product`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/anacondastores.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/anacondastores.com/get-product
```

## Input

- `id` (string, optional): The product's id, for example "BP90215161", with its colour "BP90242222-olive", or one of its sizes "90242220". Give url or id.
- `url` (string, optional): The product's page, as Search Anaconda products gives it. Give url or id.
- `zipCode` (string, optional): An Australian postcode, for example 4000, to check the stock of the stores near it.

## Output

- `id` (string, required): The id in the address of the page read.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price a shopper who is not a club member pays; the low end of a range.
- `sizes` (array, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words: the club price with how to get it ("CLUB $59 - Sign Up or Log In for free to access exclusive Club Prices") and multi-buys ("Buy 2 ... for $99"), separated by "; ". Null when the page shows none. A gift that does not lower the price is only in promotion.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5, as the page shows it. Null when nobody rated it.
- `stores` (array, required): The stores near zipCode and the product's Click & Collect status in each. Empty without zipCode.
- `colours` (array, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The page's delivery option, by its type and status. Null when the page shows none.
- `ships_to` (string | null, required): The postcode the page checks stock for, or, before a size is chosen, the store near it that the header names. Null without zipCode.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The first Click & Collect or delivery line that the shopper can get, with its status as the page writes it (Available, Low Stock), else the first line. Null when the page shows none, as before a size is chosen.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What delivery adds to price, when the page gives one price for every area with no condition. Null otherwise: see delivery_rates.
- `sku` (string | null, optional): The article the page sells. Null when a size must be chosen first.
- `brand` (string | null, optional)
- `badges` (array, optional)
- `reviews` (array | null, optional): The first reviews of the page, up to 8. Null when they did not load.
- `features` (string | null, optional)
- `price_max` (number | null, optional): The high end when the page shows a price range across sizes.
- `promotion` (string | null, optional)
- `breadcrumb` (array, optional)
- `club_price` (number | null, optional): The price for members of the Adventure Club, when the page shows one.
- `list_price` (number | null, optional): The full price before the sale. Null when the page shows none.
- `description` (string | null, optional)
- `delivery_rates` (object | null, optional): What the page's delivery table asks for this product's delivery type, by area, in its words.
- `specifications` (object, optional)
- `club_price_label` (string | null, optional)
- `rating_breakdown` (object | null, optional): The number of ratings for each number of stars.

## FAQ

### What does "Get Anaconda product" do?

Fetch one product page of Anaconda (anacondastores.com, Australian camping, outdoor and sports shop) by its url or id: name, brand, price, coupon, list_price (the full price before a sale), club_price (the price for members of the Adventure Club), colours, sizes, stock, delivery option, delivery rates by zone, rating, the reviews the page shows, pictures, description, features and specifications. price is what a shopper who is not a member pays for one; for a range across sizes it is the low end and price_max the high end. coupon is what to do to pay less, in the page's words: the club price with how to join, and multi-buys; it is null when the page shows none, and a free gift is only in promotion. A product with sizes shows its stock and delivery only once a size is chosen: pass the url or id of one of its sizes. zipCode, an Australian postcode, adds the stock of the nearest stores for Click & Collect in stores, and ships_to names it. delivery_rates gives what the page asks for this product's delivery type in metro, regional and remote areas; the page does not say which area a postcode is in, so shipping_price is null unless delivery costs the same everywhere. A product that does not exist fails with an error that says so.

### How do I automatically get Anaconda product on anacondastores.com?

Ask an AI agent connected to Reduck to run reduck/anacondastores.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anacondastores.com/get-product

### Is there a anacondastores.com API to get Anaconda product?

You do not need one. "Get Anaconda product" drives the real anacondastores.com pages in a browser, so it works whether or not anacondastores.com offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, sku, url, name, brand, price, sizes, badges, coupon, images, rating, stores, colours, reviews, currency, delivery, features, ships_to, condition, price_max, promotion, breadcrumb, club_price, list_price, description, availability, review_count, delivery_rates, shipping_price, specifications, club_price_label, rating_breakdown.

### Do I need to be logged in to anacondastores.com?

No. It only uses pages of anacondastores.com that are reachable without signing in.

### Does it change anything on anacondastores.com, or only read data?

It only reads. It looks things up on anacondastores.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/anacondastores.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anacondastores.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/anacondastores.com/get-product
