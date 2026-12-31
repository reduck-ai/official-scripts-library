# Get a Centauro product

Automatically get a Centauro product on centauro.com.br. Read one product of centauro.com.br, the Brazilian sports store, from its page URL (with its colour, as in ?cor=31) or its model code and colour. Returns its name, brand, the Pix price the page shows first ("a partir de" when sizes differ in price), the card price and installments, the price before the discount, the seller of that offer, pictures, colours, each size with its stock, price and seller, the badges, the product attributes, the rating and review count, and the reviews the page shows. Prices are in Brazilian reais. A product that no longer exists throws an error.

- Site: centauro.com.br
- Address: `reduck/centauro.com.br/get-product`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/centauro.com.br/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/centauro.com.br/get-product
```

## Input

- `url` (string, optional): The product page, e.g. https://www.centauro.com.br/tenis-masculino-nike-revolution-8-995996.html?cor=31, as search-products returns it.
- `color` (string, optional): The colour code (31), with model. Without it, the page's default colour.
- `model` (string, optional): The model code (995996), when url is not given.
- `zipCode` (string, optional): A Brazilian CEP (01310-100), as the page's freight box takes it: the delivery line, its price and the place are then for that CEP. Without it, the page shows no delivery.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `model` (string, optional)
- `price` (number | null, optional): The Pix price the page shows first.
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `coupon` (string | null, optional): The coupon the page names beside the price, in its words. Null when it shows none.
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `reviews` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The home delivery line of the freight box for zipCode, for the size of the price ("Entrega normal 5 dias úteis R$ 9,99"). Null without zipCode.
- `ships_to` (string | null, optional): The address the freight box names for zipCode ("AV. PAULISTA - BELA VISTA, SÃO PAULO - SP"). Null without zipCode.
- `condition` (string | null, optional)
- `attributes` (array, optional)
- `card_price` (number | null, optional)
- `categories` (string | null, optional)
- `from_price` (boolean, optional): True when the page says a partir de: sizes have different prices.
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `price_label` (string | null, optional)
- `availability` (string | null, optional): The page shows no stock line: the home delivery line for zipCode. Null without zipCode.
- `installments` (object | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): What home delivery to zipCode costs, for the size of the price. Null without zipCode.
- `discount_percent` (number | null, optional)

## FAQ

### What does "Get a Centauro product" do?

Read one product of centauro.com.br, the Brazilian sports store, from its page URL (with its colour, as in ?cor=31) or its model code and colour. Returns its name, brand, the Pix price the page shows first ("a partir de" when sizes differ in price), the card price and installments, the price before the discount, the seller of that offer, pictures, colours, each size with its stock, price and seller, the badges, the product attributes, the rating and review count, and the reviews the page shows. Prices are in Brazilian reais. A product that no longer exists throws an error.

### How do I automatically get a Centauro product on centauro.com.br?

Ask an AI agent connected to Reduck to run reduck/centauro.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/centauro.com.br/get-product

### Is there a centauro.com.br API to get a Centauro product?

You do not need one. "Get a Centauro product" drives the real centauro.com.br pages in a browser, so it works whether or not centauro.com.br offers an API for this.

### What information do I need to provide?

Optional: url, color, model, zipCode.

### What does it return?

It returns id, url, name, brand, color, model, price, sizes, badges, colors, coupon, images, rating, seller, reviews, currency, delivery, ships_to, condition, attributes, card_price, categories, from_price, list_price, description, price_label, availability, installments, review_count, shipping_price, discount_percent.

### Do I need to be logged in to centauro.com.br?

No. It only uses pages of centauro.com.br that are reachable without signing in.

### Does it change anything on centauro.com.br, or only read data?

It only reads. It looks things up on centauro.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/centauro.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/centauro.com.br/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/centauro.com.br/get-product
