# Get Nike product

Automatically get Nike product on nike.com. Get one Nike.com (US) product: price, discount, colors, and which sizes are in stock now.

- Site: nike.com
- Address: `reduck/nike.com/get-product`
- Updated: 2026-12-07 (v8)
- Author: Reduck AI (reduck)

## About

Give it the style-color id or the product link. Each colorway comes with its own price, because one color can be on sale while another is not. Use it to watch a size come back in stock or a price drop. Prices are in US dollars. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/nike.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/nike.com/get-product
```

## Input

- `product` (string, required): A style-color id such as CN8490-100, or a nike.com/t/ product link.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `sizes` (array, required)
- `rating` (number | null, required): The average rating the page's stars show, out of 5 (Average Rating 4.8 of 5). Null when nobody rated the product.
- `currency` (string, required)
- `condition` (null, required): Always null: Nike sells new products, and its page shows no condition.
- `availability` (null, required): Always null: with no size chosen, the page draws no stock line and no delivery date (it says only that shipping options show at checkout). Each size's stock is in sizes (available, stock_level). Never a button's words.
- `review_count` (integer | null, required): The number of reviews the page shows beside the stars (Reviews (5641)). Null when nobody rated the product.
- `color` (string | null, optional)
- `images` (array, optional)
- `status` (string | null, optional)
- `subtitle` (string | null, optional)
- `colorways` (array, optional): Every colorway of the product, this one included. Each has its own price: a colorway can be on sale while another is not. Its sizes' stock is in get-product of that colorway.
- `group_key` (string | null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get Nike product" do?

Read one Nike.com (US) product from its style-color id (e.g. CN8490-100, as Search Nike products returns) or its /t/ product link: name, subtitle, description, price and list price in USD, color, buy status, every size with its sku id and whether Nike has it in stock now (with Nike's stock level), every colorway of the product with its own price, list price and discount (one colorway can be on sale while another is not), and the images. An id that Nike US does not sell fails with a user error that quotes Nike's page. Nike removes the page of a product that it no longer sells, so an id of an older colorway (for example DD1391-100) fails this way. Search Nike products gives the ids that Nike sells now.

### How do I automatically get Nike product on nike.com?

Ask an AI agent connected to Reduck to run reduck/nike.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nike.com/get-product

### Is there a nike.com API to get Nike product?

You do not need one. "Get Nike product" drives the real nike.com pages in a browser, so it works whether or not nike.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, color, price, sizes, images, rating, status, currency, subtitle, colorways, condition, group_key, list_price, description, availability, review_count.

### Do I need to be logged in to nike.com?

No. It only uses pages of nike.com that are reachable without signing in.

### Does it change anything on nike.com, or only read data?

It only reads. It looks things up on nike.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/nike.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nike.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/nike.com/get-product
