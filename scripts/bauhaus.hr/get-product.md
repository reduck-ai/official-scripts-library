# Get BAUHAUS Hrvatska product

Automatically get BAUHAUS Hrvatska product on bauhaus.hr. Read one product of bauhaus.hr (BAUHAUS Croatia) from its URL or its product number: name, attributes line, price in EUR, the crossed-out price and its label when reduced, the 30-day best price line, pictures, the online stock line, the parcel delivery line and its cost, average rating and rating count, feature bullets, description and category path. The site has no postcode picker: prices and delivery are the shop's for Croatia. A product number that does not exist is refused.

- Site: bauhaus.hr
- Address: `reduck/bauhaus.hr/get-product`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.hr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.hr/get-product
```

## Input

- `id` (string, optional): The product number (Br. proizvoda), when no URL is given.
- `url` (string, optional): The product's URL on bauhaus.hr (ending in /p/<number>), as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, optional)
- `coupon` (string | null, optional): What the shopper must do to pay less than the price, in the page's words. Null: bauhaus.hr shows none.
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `features` (array, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `attributes` (string | null, optional)
- `list_price` (number | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_label` (string | null, optional)
- `thirty_days_best_price` (string | null, optional)

## FAQ

### What does "Get BAUHAUS Hrvatska product" do?

Read one product of bauhaus.hr (BAUHAUS Croatia) from its URL or its product number: name, attributes line, price in EUR, the crossed-out price and its label when reduced, the 30-day best price line, pictures, the online stock line, the parcel delivery line and its cost, average rating and rating count, feature bullets, description and category path. The site has no postcode picker: prices and delivery are the shop's for Croatia. A product number that does not exist is refused.

### How do I automatically get BAUHAUS Hrvatska product on bauhaus.hr?

Ask an AI agent connected to Reduck to run reduck/bauhaus.hr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.hr/get-product

### Is there a bauhaus.hr API to get BAUHAUS Hrvatska product?

You do not need one. "Get BAUHAUS Hrvatska product" drives the real bauhaus.hr pages in a browser, so it works whether or not bauhaus.hr offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, price, coupon, images, rating, currency, delivery, features, ships_to, condition, attributes, list_price, breadcrumbs, description, availability, review_count, shipping_price, list_price_label, thirty_days_best_price.

### Do I need to be logged in to bauhaus.hr?

No. It only uses pages of bauhaus.hr that are reachable without signing in.

### Does it change anything on bauhaus.hr, or only read data?

It only reads. It looks things up on bauhaus.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.hr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.hr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.hr/get-product
