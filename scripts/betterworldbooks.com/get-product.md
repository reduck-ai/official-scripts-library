# Get a Better World Books product

Automatically get a Better World Books product on betterworldbooks.com. Read one book of Better World Books (US store) from its product page URL, as search-products gives it. Returns its name, author, format, publisher, ISBN-13, pictures, rating out of 5 and review count, and the copies its buy box offers (each with its condition such as "Used, Good" or "New", price, struck list price, badge such as "Shelf Steals®" and saving line). price, list_price and condition are those of the copy the page selects. The page shows no delivery line or price before the cart: those fields are null.

- Site: betterworldbooks.com
- Address: `reduck/betterworldbooks.com/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/betterworldbooks.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/betterworldbooks.com/get-product
```

## Input

- `url` (string, required): The product page, e.g. https://www.betterworldbooks.com/product/detail/harry-potter-and-the-order-of-the-phoenix-harry-potter-book-5-9780439358064
- `zipCode` (string, optional): Not used: Better World Books asks for no postcode before checkout; its prices are the same across the US.

## Output

- `url` (string, required): The product page, as get-product takes it.
- `name` (string, required)
- `price` (number | null, required): Price of the copy shown, in USD.
- `coupon` (string | null, required): What the shopper must do to pay less, in the page's words; null when none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required): The condition of the copy, as the page writes it ("Used, Good", "New").
- `list_price` (number | null, required): Struck-through price beside the price; null when none.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `author` (string | null, optional)
- `badges` (array, optional): Badges, such as "Shelf Steals®".
- `copies` (array, optional): The copies the buy box offers, in page order.
- `format` (string | null, optional): Paperback, Hardcover…
- `isbn13` (string | null, optional)
- `publisher` (string | null, optional): Publisher and date, as the page writes them.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `all_copies_count` (integer | null, optional): The count of "See all available copies".

## FAQ

### What does "Get a Better World Books product" do?

Read one book of Better World Books (US store) from its product page URL, as search-products gives it. Returns its name, author, format, publisher, ISBN-13, pictures, rating out of 5 and review count, and the copies its buy box offers (each with its condition such as "Used, Good" or "New", price, struck list price, badge such as "Shelf Steals®" and saving line). price, list_price and condition are those of the copy the page selects. The page shows no delivery line or price before the cart: those fields are null.

### How do I automatically get a Better World Books product on betterworldbooks.com?

Ask an AI agent connected to Reduck to run reduck/betterworldbooks.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/betterworldbooks.com/get-product

### Is there a betterworldbooks.com API to get a Better World Books product?

You do not need one. "Get a Better World Books product" drives the real betterworldbooks.com pages in a browser, so it works whether or not betterworldbooks.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, name, price, author, badges, copies, coupon, format, images, isbn13, rating, currency, delivery, ships_to, condition, publisher, list_price, price_text, description, availability, review_count, shipping_price, all_copies_count.

### Do I need to be logged in to betterworldbooks.com?

No. It only uses pages of betterworldbooks.com that are reachable without signing in.

### Does it change anything on betterworldbooks.com, or only read data?

It only reads. It looks things up on betterworldbooks.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/betterworldbooks.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/betterworldbooks.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/betterworldbooks.com/get-product
