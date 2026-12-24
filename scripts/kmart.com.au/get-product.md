# Get Kmart Australia product

Automatically get Kmart Australia product on kmart.com.au. Read one product of kmart.com.au from its URL or its keycode (the id search-products returns): name, brand, price and the struck-through was price in Australian dollars, the pictures of its gallery, rating and review count, description, seller and the other sellers' offers (Kmart, Target, marketplace shops), its colour and size variants, badges such as Clearance, and what the page shows for the Sydney 2000 postcode the site picks: each fulfilment option with its status (Delivery, Click & Collect, In-Store), the first delivery option with its price and lines, and its delivery price. A product that is gone fails with the page's error. The reviews' text is not on the page.

- Site: kmart.com.au
- Address: `reduck/kmart.com.au/get-product`
- Updated: 2026-12-20 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kmart.com.au/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kmart.com.au/get-product
```

## Input

- `id` (string, optional): The product's keycode, the id of search-products, e.g. 42922445. Give url or id.
- `url` (string, optional): The product's page on kmart.com.au, e.g. https://www.kmart.com.au/product/1.7l-stainless-steel-kettle-42922445/.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery option, its price and its lines, as the page writes them.
- `condition` (null, required): Null: Kmart states no condition.
- `availability` (string | null, required): The first fulfilment option and its status, as the page writes them ("Delivery: Multiple options available").
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The price of the first delivery option the page lists, 0 when it says Free. Null when it shows none.
- `brand` (string | null, optional)
- `badges` (array, optional)
- `offers` (array, optional)
- `seller` (string | null, optional)
- `postcode` (string | null, optional)
- `variants` (array, optional)
- `clearance` (boolean, optional)
- `fulfilment` (array, optional)
- `list_price` (number | null, optional): The struck-through price the page shows. Null when it shows none.
- `rating_max` (integer, optional)
- `description` (string | null, optional)
- `list_price_label` (string | null, optional)

## FAQ

### What does "Get Kmart Australia product" do?

Read one product of kmart.com.au from its URL or its keycode (the id search-products returns): name, brand, price and the struck-through was price in Australian dollars, the pictures of its gallery, rating and review count, description, seller and the other sellers' offers (Kmart, Target, marketplace shops), its colour and size variants, badges such as Clearance, and what the page shows for the Sydney 2000 postcode the site picks: each fulfilment option with its status (Delivery, Click & Collect, In-Store), the first delivery option with its price and lines, and its delivery price. A product that is gone fails with the page's error. The reviews' text is not on the page.

### How do I automatically get Kmart Australia product on kmart.com.au?

Ask an AI agent connected to Reduck to run reduck/kmart.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kmart.com.au/get-product

### Is there a kmart.com.au API to get Kmart Australia product?

You do not need one. "Get Kmart Australia product" drives the real kmart.com.au pages in a browser, so it works whether or not kmart.com.au offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, badges, images, offers, rating, seller, currency, delivery, postcode, variants, clearance, condition, fulfilment, list_price, rating_max, description, availability, review_count, shipping_price, list_price_label.

### Do I need to be logged in to kmart.com.au?

No. It only uses pages of kmart.com.au that are reachable without signing in.

### Does it change anything on kmart.com.au, or only read data?

It only reads. It looks things up on kmart.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kmart.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kmart.com.au/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kmart.com.au/get-product
