# Get Aritzia product

Automatically get Aritzia product on aritzia.com. Read one product page of Aritzia (aritzia.com) from its URL or its id. Returns the name, brand, price and list price, currency, pictures, availability, rating, review count, badge, description, features, care details and fit, every colour with its own price, and every size of the colour read with its stock line. A colour id picks the colour; without it, the one of the URL, else the page's default. delivery holds the page's shipping and delivery lines with their conditions; shipping_price is null, as free shipping depends on the order. country picks the store: Canada (CA, the default, in English or French) or the United States (US). A product that does not exist fails with a not_found error.

- Site: aritzia.com
- Address: `reduck/aritzia.com/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aritzia.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aritzia.com/get-product
```

## Input

- `product` (string, required): The URL of the product's page, or its id (127665), as Search Aritzia products gives them.
- `colour` (string, optional): The id of a colour, from colours. A coat sold in several heights lists a colour once for each, as 1274 and 1274_2. Default: the one in the URL, else the page's default.
- `country` (string, optional): The store to browse, by its country: CA (prices in CAD) or US (prices in USD). Default: the store of the URL, else CA.
- `language` (string, optional): Language of the store. French exists for CA only. Default: the one of the URL, else en.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of the colour read.
- `sizes` (array, required): The sizes of the colour read.
- `colour` (object, required)
- `coupon` (string | null, required): Null: the page shows no coupon, code or member price to a shopper who is not signed in.
- `images` (array, required): The gallery of the colour read, main picture first.
- `rating` (number | null, required): Average rating out of 5. Null when no one rated it.
- `colours` (array, required)
- `currency` (string | null, required)
- `ships_to` (string | null, required): The country the store is set to, as the site's country selector writes it.
- `condition` (string | null, required): Null: the site states no condition.
- `list_price` (number | null, required): The price before the discount. Null when the colour is not reduced.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page gives no price, only the condition for free shipping, which delivery holds.
- `fit` (string | null, optional)
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `model` (string | null, optional): The model's height and the size worn.
- `fabric` (string | null, optional)
- `warmth` (string | null, optional)
- `details` (string | null, optional): Origin, content and care.
- `tagline` (string | null, optional)
- `delivery` (string | null, optional): The page's shipping line, with its condition, then its delivery time. Null when the page shows no shipping lines.
- `features` (string | null, optional)
- `subtitle` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): Sold Out Online when no size of the colour can be ordered, else the page's delivery time, or null when the page shows none. The stock line of each size is in sizes.
- `size_and_fit` (array, optional)

## FAQ

### What does "Get Aritzia product" do?

Read one product page of Aritzia (aritzia.com) from its URL or its id. Returns the name, brand, price and list price, currency, pictures, availability, rating, review count, badge, description, features, care details and fit, every colour with its own price, and every size of the colour read with its stock line. A colour id picks the colour; without it, the one of the URL, else the page's default. delivery holds the page's shipping and delivery lines with their conditions; shipping_price is null, as free shipping depends on the order. country picks the store: Canada (CA, the default, in English or French) or the United States (US). A product that does not exist fails with a not_found error.

### How do I automatically get Aritzia product on aritzia.com?

Ask an AI agent connected to Reduck to run reduck/aritzia.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aritzia.com/get-product

### Is there a aritzia.com API to get Aritzia product?

You do not need one. "Get Aritzia product" drives the real aritzia.com pages in a browser, so it works whether or not aritzia.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: colour, country, language.

### What does it return?

It returns id, fit, url, name, badge, brand, model, price, sizes, colour, coupon, fabric, images, rating, warmth, colours, details, tagline, currency, delivery, features, ships_to, subtitle, condition, list_price, description, availability, review_count, size_and_fit, shipping_price.

### Do I need to be logged in to aritzia.com?

No. It only uses pages of aritzia.com that are reachable without signing in.

### Does it change anything on aritzia.com, or only read data?

It only reads. It looks things up on aritzia.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aritzia.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aritzia.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aritzia.com/get-product
