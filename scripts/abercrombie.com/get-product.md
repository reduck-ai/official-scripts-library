# Get Abercrombie & Fitch product

Automatically get Abercrombie & Fitch product on abercrombie.com. Read one product of abercrombie.com from its page URL: name, price and price before a discount, the site's price line, rating and review count, rating distribution, the stock line the page shows ("Almost Gone!"), the first delivery option with its delay and price, badges, description, fabric, care, the colours of the product with their ids and links, the sizes of the shown colour with their stock status, the gallery pictures, and the store's current offers (free delivery from an amount). country sets the delivery country among those the site lists: price, currency, stock and delivery are then those of the store that serves it, and ships_to names it. Default: the US store, in US dollars. A product the site no longer has, or that the store of the country does not sell, fails with a clear error.

- Site: abercrombie.com
- Address: `reduck/abercrombie.com/get-product`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abercrombie.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abercrombie.com/get-product
```

## Input

- `url` (string, required): The product page URL, whole, as search-products returns it (https://www.abercrombie.com/shop/us/p/<name>-<id>?seq=12): seq picks the colour.
- `country` (string, optional): A country code (NL) for delivery outside the US, from the countries the site's Regional Preferences list. Price, currency, stock and delivery are then those of the store that serves it. When that store lacks the colour of the link, the site opens another colour of the product: id and color say which. Take the URL from search-products with the same country to avoid this. Default: the United States.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): How to pay less than price, in the site's words: the price of a member of its free programme ("€ 39 myA&F Price") and the item's promotion ("Extra 25% Off In Bag"). Null when the page shows none for the item; store_offers gives the offers of the whole store.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery option of the page, with its price and its delay. Null when the page gives none for the country.
- `ships_to` (string | null, required): The country the site names for delivery, for example "Netherlands".
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The stock line the page shows, for example "Almost Gone!", else its first delivery line. Null when it shows neither.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The price of the first delivery option of the page. Null when it depends on the order: a total by steps, or an item whose price reaches the amount of an offer in store_offers.
- `care` (array, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `fabric` (string | null, optional)
- `in_stock` (boolean | null, optional): The page's own data: whether the product is offered as in stock.
- `final_sale` (boolean | null, optional)
- `list_price` (number | null, optional)
- `price_flag` (string | null, optional)
- `price_text` (string | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `store_offers` (array, optional): The offers of the header, for example free delivery from an amount.
- `promo_message` (string | null, optional)
- `member_price_text` (string | null, optional)
- `short_description` (string | null, optional)
- `rating_distribution` (array, optional)

## FAQ

### What does "Get Abercrombie & Fitch product" do?

Read one product of abercrombie.com from its page URL: name, price and price before a discount, the site's price line, rating and review count, rating distribution, the stock line the page shows ("Almost Gone!"), the first delivery option with its delay and price, badges, description, fabric, care, the colours of the product with their ids and links, the sizes of the shown colour with their stock status, the gallery pictures, and the store's current offers (free delivery from an amount). country sets the delivery country among those the site lists: price, currency, stock and delivery are then those of the store that serves it, and ships_to names it. Default: the US store, in US dollars. A product the site no longer has, or that the store of the country does not sell, fails with a clear error.

### How do I automatically get Abercrombie & Fitch product on abercrombie.com?

Ask an AI agent connected to Reduck to run reduck/abercrombie.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abercrombie.com/get-product

### Is there a abercrombie.com API to get Abercrombie & Fitch product?

You do not need one. "Get Abercrombie & Fitch product" drives the real abercrombie.com pages in a browser, so it works whether or not abercrombie.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country.

### What does it return?

It returns id, url, care, name, color, price, sizes, badges, colors, coupon, fabric, images, rating, currency, delivery, in_stock, ships_to, condition, final_sale, list_price, price_flag, price_text, breadcrumbs, description, availability, review_count, store_offers, promo_message, shipping_price, member_price_text, short_description, rating_distribution.

### Do I need to be logged in to abercrombie.com?

No. It only uses pages of abercrombie.com that are reachable without signing in.

### Does it change anything on abercrombie.com, or only read data?

It only reads. It looks things up on abercrombie.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abercrombie.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abercrombie.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abercrombie.com/get-product
