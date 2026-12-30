# Get a brack.ch product

Automatically get a brack.ch product on brack.ch. Read one product of the Swiss shop brack.ch from its link or its article number: name, brand, subtitle, price in CHF and price before a discount, what to do to pay less (a cashback, bulk prices, Brack Plus membership), pictures, the stock line and count, the delivery date and the shipping line as the page writes them, rating and review count, labels, variants (colour, size...) with their links, key points, manufacturer number, EAN, warranty and breadcrumbs. A link that leads to another product is refused and names it.

- Site: brack.ch
- Address: `reduck/brack.ch/get-product`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brack.ch/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brack.ch/get-product
```

## Input

- `id` (string, optional): The brack.ch article number (Artikel-Nr.), when no url is given.
- `url` (string, optional): The product's link on brack.ch, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of one piece, without the coupon. On a product with bulk prices, the page selects the largest quantity and draws its price first; that one is in coupon.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words: claim a cashback ("Cashback CHF 150"), buy several ("Mengenrabatt: 3 Stück 9.99 / Stk. -10%, 6 Stück 8.88 / Stk. -20%"), or be a member of Brack Plus, the shop's free membership ("Brack Plus: Noch kein Mitglied?"; the site does not say the member price). Several are separated by a semicolon. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The delivery place the page names. Null: brack.ch names none, its delivery is the same for all of Switzerland and Liechtenstein.
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `intro` (string | null, optional)
- `stock` (integer | null, optional)
- `labels` (array, optional)
- `restock` (string | null, optional)
- `shipping` (string | null, optional)
- `subtitle` (string | null, optional)
- `variants` (array, optional)
- `key_points` (array, optional)
- `list_price` (number | null, optional)
- `breadcrumbs` (array, optional)
- `warranty_months` (integer | null, optional)
- `manufacturer_number` (string | null, optional)

## FAQ

### What does "Get a brack.ch product" do?

Read one product of the Swiss shop brack.ch from its link or its article number: name, brand, subtitle, price in CHF and price before a discount, what to do to pay less (a cashback, bulk prices, Brack Plus membership), pictures, the stock line and count, the delivery date and the shipping line as the page writes them, rating and review count, labels, variants (colour, size...) with their links, key points, manufacturer number, EAN, warranty and breadcrumbs. A link that leads to another product is refused and names it.

### How do I automatically get a brack.ch product on brack.ch?

Ask an AI agent connected to Reduck to run reduck/brack.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brack.ch/get-product

### Is there a brack.ch API to get a brack.ch product?

You do not need one. "Get a brack.ch product" drives the real brack.ch pages in a browser, so it works whether or not brack.ch offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, url, name, brand, intro, price, stock, coupon, images, labels, rating, restock, currency, delivery, shipping, ships_to, subtitle, variants, condition, key_points, list_price, breadcrumbs, availability, review_count, shipping_price, warranty_months, manufacturer_number.

### Do I need to be logged in to brack.ch?

No. It only uses pages of brack.ch that are reachable without signing in.

### Does it change anything on brack.ch, or only read data?

It only reads. It looks things up on brack.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brack.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brack.ch/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brack.ch/get-product
