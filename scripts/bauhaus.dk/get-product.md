# Get BAUHAUS Denmark product

Automatically get BAUHAUS Denmark product on bauhaus.dk. Read one bauhaus.dk product page from its URL (as search-products returns it): name, SKU, EAN, brand, price in DKK, the price before a discount (Normalpris, else the lowest price of the last 30 days when it is higher than the price), the cart campaign the page shows (coupon: a multi-buy price or a free accessory, with its condition and end date), pictures, rating on 5 and review count, online stock line ("På lager (11)", "Udsolgt"), Click & Collect line ("I 19 varehuse"), breadcrumb, description, seller and condition. With zipCode, a Danish postcode, it asks the page's delivery panel for that postcode and returns the delivery options it lists with their prices: delivery is the first option with its line, shipping_price its price, ships_to the postcode. Without zipCode the page names no place and lists no delivery price, so ships_to and shipping_price are null. The site delivers in Denmark only, so there is no country arg. A product link that no longer exists fails with a not found error.

- Site: bauhaus.dk
- Address: `reduck/bauhaus.dk/get-product`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.dk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.dk/get-product
```

## Input

- `url` (string, required): The product's page on bauhaus.dk, or its path (/metabo-bore-skruemaskine-bs-18-bl-edition-18v-m-batteri-lader).
- `zipCode` (string, optional): A Danish postcode, for the delivery options and their prices.

## Output

- `url` (string, required)
- `name` (string, required)
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `coupon` (string | null, optional): What the shopper must do in the cart to pay less or get more, in the page's words, with its condition and end date ("Køb 3 for 999,96 kr. Tilføj det nødvendige antal produkter fra kampagnen til kurven for at få rabatten. ..."). Several are joined by " | ". Null when the page shows none.
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `delivery_note` (string | null, optional)
- `regular_price` (number | null, optional)
- `shipping_price` (number | null, optional)
- `delivery_options` (array, optional)
- `store_availability` (string | null, optional)
- `lowest_price_30_days` (number | null, optional)

## FAQ

### What does "Get BAUHAUS Denmark product" do?

Read one bauhaus.dk product page from its URL (as search-products returns it): name, SKU, EAN, brand, price in DKK, the price before a discount (Normalpris, else the lowest price of the last 30 days when it is higher than the price), the cart campaign the page shows (coupon: a multi-buy price or a free accessory, with its condition and end date), pictures, rating on 5 and review count, online stock line ("På lager (11)", "Udsolgt"), Click & Collect line ("I 19 varehuse"), breadcrumb, description, seller and condition. With zipCode, a Danish postcode, it asks the page's delivery panel for that postcode and returns the delivery options it lists with their prices: delivery is the first option with its line, shipping_price its price, ships_to the postcode. Without zipCode the page names no place and lists no delivery price, so ships_to and shipping_price are null. The site delivers in Denmark only, so there is no country arg. A product link that no longer exists fails with a not found error.

### How do I automatically get BAUHAUS Denmark product on bauhaus.dk?

Ask an AI agent connected to Reduck to run reduck/bauhaus.dk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.dk/get-product

### Is there a bauhaus.dk API to get BAUHAUS Denmark product?

You do not need one. "Get BAUHAUS Denmark product" drives the real bauhaus.dk pages in a browser, so it works whether or not bauhaus.dk offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns sku, url, gtin, name, brand, price, coupon, images, rating, seller, currency, delivery, ships_to, condition, breadcrumb, list_price, price_text, description, availability, review_count, delivery_note, regular_price, shipping_price, delivery_options, store_availability, lowest_price_30_days.

### Do I need to be logged in to bauhaus.dk?

No. It only uses pages of bauhaus.dk that are reachable without signing in.

### Does it change anything on bauhaus.dk, or only read data?

It only reads. It looks things up on bauhaus.dk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.dk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.dk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.dk/get-product
