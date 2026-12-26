# Get Galeries Lafayette product

Automatically get Galeries Lafayette product on galerieslafayette.com. Get the details of one Galeries Lafayette product, with its sizes and colours.

- Site: galerieslafayette.com
- Address: `reduck/galerieslafayette.com/get-product`
- Updated: 2026-12-25 (v11)
- Author: Reduck AI (reduck)

## About

Use it to check a product before you buy or to compare it with other stores. Give it the product's link or code. It reads one product per run. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/galerieslafayette.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/galerieslafayette.com/get-product
```

## Input

- `product` (string, required): A galerieslafayette.com product link (https://www.galerieslafayette.com/p/...) or a product code from search-products.

## Output

- `id` (string, required): Code of this colour
- `url` (string, required)
- `name` (string | null, required)
- `variants` (array, required): Buyable sizes of this colour (or the colour itself when it has no sizes)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `price` (number | null, optional): The price everyone pays, without the loyalty programme or a code. When sizes have different prices, the lowest one, as the page shows first, or the price of the size asked for.
- `images` (array, optional)
- `rating` (number | null, optional): Null: the site shows no rating.
- `seller` (string | null, optional)
- `currency` (string | null, optional): The currency of price. Null when price is null.
- `delivery` (string | null, optional): The home delivery line for the offer of price, in French, for example "Livraison à domicile : Offert à partir de 150,00 € ou 4,90 € - entre 1 et 3 jours". Null when the product is out of stock or has no home delivery.
- `ships_to` (string | null, optional): The place the page's delivery options are for: "France Métropolitaine", the only one the site offers. Null when delivery is null.
- `condition` (string | null, optional): Null: the site shows no condition.
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `marketplace` (boolean, optional)
- `availability` (string | null, optional): The home delivery line, or the site's out of stock line, in French. variants gives the stock of each size.
- `offers_count` (integer, optional)
- `review_count` (integer | null, optional): Null: the site shows no review.
- `shipping_price` (number | null, optional): What home delivery adds to price. 0 when it is free with no condition. Null when price reaches the minimum order for free delivery that delivery states, or when the page shows no amount.
- `discount_percent` (number | null, optional)

## FAQ

### What does "Get Galeries Lafayette product" do?

Read one galerieslafayette.com product by its link or code, with its sizes and colours.

### How do I automatically get Galeries Lafayette product on galerieslafayette.com?

Ask an AI agent connected to Reduck to run reduck/galerieslafayette.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galerieslafayette.com/get-product

### Is there a galerieslafayette.com API to get Galeries Lafayette product?

You do not need one. "Get Galeries Lafayette product" drives the real galerieslafayette.com pages in a browser, so it works whether or not galerieslafayette.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, color, price, images, rating, seller, currency, delivery, ships_to, variants, condition, categories, list_price, description, marketplace, availability, offers_count, review_count, shipping_price, discount_percent.

### Do I need to be logged in to galerieslafayette.com?

No. It only uses pages of galerieslafayette.com that are reachable without signing in.

### Does it change anything on galerieslafayette.com, or only read data?

It only reads. It looks things up on galerieslafayette.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/galerieslafayette.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galerieslafayette.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/galerieslafayette.com/get-product
