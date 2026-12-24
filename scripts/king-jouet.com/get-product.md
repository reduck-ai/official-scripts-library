# Get King Jouet product

Automatically get King Jouet product on king-jouet.com. Get one King Jouet product: name, brand, price, availability and whether you can add it to the cart.

- Site: king-jouet.com
- Address: `reduck/king-jouet.com/get-product`
- Updated: 2026-12-19 (v8)
- Author: Reduck AI (reduck)

## About

Use it to check a toy before you add it with King Jouet add to cart. Give it the product link. You get the reference, name, brand, price in euros, availability, and whether the page lets you add it to the cart or pre-order it. A page without a price gives no price. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/king-jouet.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/king-jouet.com/get-product
```

## Input

- `url` (string, required): Link of a King Jouet product page, as in https://www.king-jouet.com/jeu-jouet/.../ref-1029224-....htm.

## Output

- `ref` (string, required): King Jouet product reference.
- `url` (string, required): The page of the product, as King Jouet links it.
- `name` (string | null, required)
- `price` (number | null, required): Price in euros, taxes included.
- `images` (array, required): The product's pictures, main one first.
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required): The currency of price, as a code: EUR. Null when price is null.
- `condition` (null, required): Always null: King Jouet sells new products and shows no condition.
- `availability` (string | null, required): What the page's store and delivery box says, in the site's words: its stock line, such as "En stock", else its first delivery line. Null when the page could not be read (the site refused it and the product was read from the site's search).
- `review_count` (integer | null, required): Number of votes the rating is the average of. Null when nobody rated it.
- `can_add_to_cart` (boolean | null, required): Whether the page shows a button that adds the product to the cart or pre-orders it. Null when the page could not be read.
- `offer_availability` (string | null, required): The availability the page's product data declares, as a schema.org address such as https://schema.org/InStock. Null when the page could not be read.
- `brand` (string | null, optional)
- `discount` (string | null, optional): Discount as the site writes it, for example 15%.
- `pre_order` (boolean | null, optional)
- `list_price` (number | null, optional): Price before the discount, when the product is on sale.
- `available_online` (boolean | null, optional): Whether the web site sells it, as the site's search says. Null when the product page was read.

## FAQ

### What does "Get King Jouet product" do?

Read one King Jouet product from its link: reference, name, brand, price in euros, price before a discount and the discount, rating and vote count, pictures, whether the web site sells it and whether it is a pre-order. When the product page itself loads, also the stock line of its store and delivery box and whether it offers a button to add it to the cart; when the site refuses the product page, the product is read from the site's search and those two fields are null. A link that is not a King Jouet product page fails with an error.

### How do I automatically get King Jouet product on king-jouet.com?

Ask an AI agent connected to Reduck to run reduck/king-jouet.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/king-jouet.com/get-product

### Is there a king-jouet.com API to get King Jouet product?

You do not need one. "Get King Jouet product" drives the real king-jouet.com pages in a browser, so it works whether or not king-jouet.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns ref, url, name, brand, price, images, rating, currency, discount, condition, pre_order, list_price, availability, review_count, can_add_to_cart, available_online, offer_availability.

### Do I need to be logged in to king-jouet.com?

No. It only uses pages of king-jouet.com that are reachable without signing in.

### Does it change anything on king-jouet.com, or only read data?

It only reads. It looks things up on king-jouet.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/king-jouet.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/king-jouet.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/king-jouet.com/get-product
