# Get Halfords product

Automatically get Halfords product on halfords.com. Fetch one Halfords (halfords.com, UK) product page by product id or product link. Returns name, link, brand, price and price before a discount in pounds sterling, pictures, rating and review count, badges, offer texts, highlights, description, specifications, category path, the options (size, colour) and every version with its own id and price. zipCode sets a UK postcode as the page's postcode box does: ships_to names it, delivery gives the delivery option with its date and condition, shipping_price its cost, availability the first collection or delivery line the shopper can get there, and fulfilment both options. A product sold in several sizes or colours shows no stock and no delivery until one is chosen: then these are null, and the id of a version in variants gives them. Products that Halfords only fits or books, such as tyres, show no delivery. An unknown product fails with an error that says so.

- Site: halfords.com
- Address: `reduck/halfords.com/get-product`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/halfords.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/halfords.com/get-product
```

## Input

- `product` (string, required): Product id (the id of Search Halfords products or List Halfords deals, or of a version in variants), or the link of the product page.
- `zipCode` (string, optional): A full postcode of the UK or the Isle of Man ("M1 1AE") to deliver to. Default: central London.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery option for the postcode, with its date and condition, and the offer that makes it free when there is one.
- `ships_to` (string | null, required): The postcode that the delivery block names.
- `condition` (string | null, required): Null: the page states no condition.
- `requested` (string, required)
- `list_price` (number | null, required): The price before the discount. Null when the page shows none.
- `availability` (string | null, required): The first collection or delivery line that the shopper can get at the postcode, else the first line. Null when a size or a colour is still to choose, or when the page shows neither.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The cost of that delivery option for this product alone. 0 when it is free. Null when the product cannot be delivered or no version is chosen.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `options` (array, optional)
- `variants` (array, optional): Every version of the product. Its id opens its own page.
- `breadcrumb` (array, optional)
- `fulfilment` (array, optional): The collection and delivery options of the page.
- `highlights` (array, optional)
- `price_text` (string | null, optional): The price as the page writes it, for example "From £59.99". Null when the page draws it only beside its fitting options.
- `promotions` (array, optional): The offer texts of the product.
- `description` (string | null, optional)
- `specifications` (array, optional)

## FAQ

### What does "Get Halfords product" do?

Fetch one Halfords (halfords.com, UK) product page by product id or product link. Returns name, link, brand, price and price before a discount in pounds sterling, pictures, rating and review count, badges, offer texts, highlights, description, specifications, category path, the options (size, colour) and every version with its own id and price. zipCode sets a UK postcode as the page's postcode box does: ships_to names it, delivery gives the delivery option with its date and condition, shipping_price its cost, availability the first collection or delivery line the shopper can get there, and fulfilment both options. A product sold in several sizes or colours shows no stock and no delivery until one is chosen: then these are null, and the id of a version in variants gives them. Products that Halfords only fits or books, such as tyres, show no delivery. An unknown product fails with an error that says so.

### How do I automatically get Halfords product on halfords.com?

Ask an AI agent connected to Reduck to run reduck/halfords.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/halfords.com/get-product

### Is there a halfords.com API to get Halfords product?

You do not need one. "Get Halfords product" drives the real halfords.com pages in a browser, so it works whether or not halfords.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, ean, url, name, brand, price, badges, images, rating, options, currency, delivery, ships_to, variants, condition, requested, breadcrumb, fulfilment, highlights, list_price, price_text, promotions, description, availability, review_count, shipping_price, specifications.

### Do I need to be logged in to halfords.com?

No. It only uses pages of halfords.com that are reachable without signing in.

### Does it change anything on halfords.com, or only read data?

It only reads. It looks things up on halfords.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/halfords.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/halfords.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/halfords.com/get-product
