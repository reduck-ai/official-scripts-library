# Get Clas Ohlson product

Automatically get Clas Ohlson product on clasohlson.com. Read one product of Clas Ohlson (clasohlson.com) from its URL or its article number (for example 31-2193): name, brand, category path, description, pictures, price, the struck-through price before a discount and the discount badge, the online stock line as the page writes it (for example "I lager (63)") with its quantity, the delivery line, and the star rating and review count the page shows. country chooses the store that delivers: Sweden (SE, the default), Norway (NO) or Finland (FI), each with its own language, prices and currency (SEK, NOK, EUR). zipCode is a Norwegian postcode: the Norwegian store shows the stock near it for a product its central warehouse lacks, and no stock line without it; the other two stores have one stock for the whole country. ships_to is the place the page is for. A product or a country the shop does not have fails with an error.

- Site: clasohlson.com
- Address: `reduck/clasohlson.com/get-product`
- Updated: 2026-12-27 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/clasohlson.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/clasohlson.com/get-product
```

## Input

- `id` (string, optional): The article number, e.g. 31-2193. Give url or id.
- `url` (string, optional): The product's URL on clasohlson.com, as Search Clas Ohlson products returns it.
- `country` (string, optional): The country to deliver to, among those of the site's country picker: SE (Sweden), NO (Norway) or FI (Finland). The product is then read in that country's store, in its language and currency. Without it, the store of url, else Sweden.
- `zipCode` (string, optional): A Norwegian postcode of 4 digits, e.g. 0150. Only the Norwegian store asks for one: it shows the online stock near that postcode for a product its central warehouse lacks. The Swedish and Finnish stores show one stock for the whole country, so it changes nothing there: ships_to says which place the page is for.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): What a shopper who is not a Club Clas member pays.
- `coupon` (string | null, required): What the shopper can do to pay less than price, in the page's words, several separated by |: the Club Clas member price (Klubbpris 299,00 (Club Clas)), and the code offer of the page's campaign banner with its condition (Mellandagserbjudande! Köp 2 få 15% på nästan allt* Erbjudandet gäller enbart online t.o.m. 30/12 2026 med koden SALE15). Null when the page shows none.
- `images` (array, required): Every picture of the page's gallery, main one first.
- `rating` (number | null, required): The average the page shows, out of 5. Null when no one rated it.
- `currency` (string | null, required): SEK, NOK or EUR, by store.
- `delivery` (string | null, required): The delivery line of the page, in its words, with its condition, e.g. Fri frakt Från 599 kr*. Null when the page shows none.
- `ships_to` (string | null, required): The place the page is for, in its words: the country its header names (Sweden, Norway, Finland), followed by the postcode when the stock shown is for one (Norway, 0150).
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The online stock line, as the page writes it, e.g. I lager (63). Null when the page shows none: the Norwegian store asks for a postcode (zipCode) for a product its central warehouse lacks.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows delivery free from a minimum basket, or from a starting price, never one for this product.
- `brand` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional): The struck-through price of the page. Null when it shows none, or when it is only the price above a Klubbpris (then equal to price).
- `description` (string | null, optional)
- `discount_label` (string | null, optional): The badge on the picture, e.g. -44%.
- `stock_quantity` (integer | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Clas Ohlson product" do?

Read one product of Clas Ohlson (clasohlson.com) from its URL or its article number (for example 31-2193): name, brand, category path, description, pictures, price, the struck-through price before a discount and the discount badge, the online stock line as the page writes it (for example "I lager (63)") with its quantity, the delivery line, and the star rating and review count the page shows. country chooses the store that delivers: Sweden (SE, the default), Norway (NO) or Finland (FI), each with its own language, prices and currency (SEK, NOK, EUR). zipCode is a Norwegian postcode: the Norwegian store shows the stock near it for a product its central warehouse lacks, and no stock line without it; the other two stores have one stock for the whole country. ships_to is the place the page is for. A product or a country the shop does not have fails with an error.

### How do I automatically get Clas Ohlson product on clasohlson.com?

Ask an AI agent connected to Reduck to run reduck/clasohlson.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/clasohlson.com/get-product

### Is there a clasohlson.com API to get Clas Ohlson product?

You do not need one. "Get Clas Ohlson product" drives the real clasohlson.com pages in a browser, so it works whether or not clasohlson.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country, zipCode.

### What does it return?

It returns id, url, name, brand, price, coupon, images, rating, currency, delivery, ships_to, condition, categories, list_price, description, availability, review_count, discount_label, shipping_price, stock_quantity, list_price_text.

### Do I need to be logged in to clasohlson.com?

No. It only uses pages of clasohlson.com that are reachable without signing in.

### Does it change anything on clasohlson.com, or only read data?

It only reads. It looks things up on clasohlson.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/clasohlson.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/clasohlson.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/clasohlson.com/get-product
