# Get Karwei product

Automatically get Karwei product on karwei.nl. Read one product of the Karwei (karwei.nl) DIY store from its URL or its id (for example B581742): name, brand, EAN, description, price in euros, the Club Karwei loyalty price, discount badge and offer end when shown, pictures, rating and review count, the online stock line, the home delivery line and its price, the store delivery line and the store stock line, and the breadcrumb. A product that no longer exists fails with a clear error.

- Site: karwei.nl
- Address: `reduck/karwei.nl/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/karwei.nl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/karwei.nl/get-product
```

## Input

- `id` (string, optional): The product id, as Search Karwei products returns it (for example B581742). Used when url is not given.
- `url` (string, optional): The product page URL, as Search Karwei products returns it.

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The home delivery line, with its price and date, as the page writes it.
- `condition` (string | null, optional): Null: the page states no condition.
- `club_price` (number | null, optional)
- `deal_label` (string | null, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The online stock line, as the page writes it (for example Online bijna uitverkocht).
- `review_count` (integer | null, optional)
- `discount_label` (string | null, optional)
- `shipping_price` (number | null, optional)
- `store_delivery` (string | null, optional)
- `club_price_label` (string | null, optional)
- `store_availability` (string | null, optional)

## FAQ

### What does "Get Karwei product" do?

Read one product of the Karwei (karwei.nl) DIY store from its URL or its id (for example B581742): name, brand, EAN, description, price in euros, the Club Karwei loyalty price, discount badge and offer end when shown, pictures, rating and review count, the online stock line, the home delivery line and its price, the store delivery line and the store stock line, and the breadcrumb. A product that no longer exists fails with a clear error.

### How do I automatically get Karwei product on karwei.nl?

Ask an AI agent connected to Reduck to run reduck/karwei.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/karwei.nl/get-product

### Is there a karwei.nl API to get Karwei product?

You do not need one. "Get Karwei product" drives the real karwei.nl pages in a browser, so it works whether or not karwei.nl offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, gtin, name, brand, price, images, rating, currency, delivery, condition, club_price, deal_label, highlights, list_price, breadcrumbs, description, availability, review_count, discount_label, shipping_price, store_delivery, club_price_label, store_availability.

### Do I need to be logged in to karwei.nl?

No. It only uses pages of karwei.nl that are reachable without signing in.

### Does it change anything on karwei.nl, or only read data?

It only reads. It looks things up on karwei.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/karwei.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/karwei.nl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/karwei.nl/get-product
