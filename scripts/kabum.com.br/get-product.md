# Get KaBuM! product

Automatically get KaBuM! product on kabum.com.br. Read one product of KaBuM! (kabum.com.br, Brazil) from its URL or its code: name, the PIX price and its label, the struck price before a discount, installments, the running offer and its end, stock line, seller (KaBuM! or a marketplace partner), brand, category, pictures, rating and rating count, free shipping, warranty, the text About the product and the technical information. Prices are in Brazilian reais. A code that KaBuM! does not know throws an error.

- Site: kabum.com.br
- Address: `reduck/kabum.com.br/get-product`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kabum.com.br/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kabum.com.br/get-product
```

## Input

- `id` (string, optional): The product's code (Código), as Search KaBuM! products returns it. Give url or id.
- `url` (string, optional): The product's page, https://www.kabum.com.br/produto/<code>/..., as Search KaBuM! products returns it.
- `zipCode` (string, optional): A Brazilian CEP (01310-100) to deliver to: the delivery line, its price and ships_to are then for that place.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows in large type: the PIX (cash) price.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when no one rated it.
- `currency` (string, required)
- `delivery` (string | null, required): With a zipCode, the delivery line the page draws for it ("Chegará até segunda-feira, 28/12 - Frete grátis*"). Without, Frete grátis* when the page marks free shipping, else null.
- `ships_to` (string | null, required): The place the header names ("Avenida Paulista, 01310100") once zipCode is set. Null without a zipCode: the page then names no place.
- `condition` (string | null, required): Open Box when the page marks it so, else null.
- `availability` (string | null, required): The stock line the page shows ("Restam 5 Unid."). Null when it shows none.
- `review_count` (integer | null, required): The count beside the rating. Null when no one rated it.
- `shipping_price` (number | null, required): With a zipCode, the price of the delivery option the page shows first for it (0 when free). Null without one: the page gives a delivery price only for a CEP.
- `deal` (object | null, optional)
- `brand` (string | null, optional)
- `seller` (string | null, optional): Vendido e entregue por: the seller's name.
- `category` (string | null, optional)
- `warranty` (string | null, optional)
- `available` (boolean, optional)
- `about_html` (string | null, optional)
- `card_price` (number | null, optional): The price in installments on a card.
- `list_price` (number | null, optional): The struck-through price. Null when the page shows none.
- `installment` (string | null, optional): The installment line ("10x R$ 441,05 s/ juros").
- `marketplace` (boolean, optional)
- `price_label` (string | null, optional): The line beside the price ("-15% à vista no PIX").
- `technical_information_html` (string | null, optional)

## FAQ

### What does "Get KaBuM! product" do?

Read one product of KaBuM! (kabum.com.br, Brazil) from its URL or its code: name, the PIX price and its label, the struck price before a discount, installments, the running offer and its end, stock line, seller (KaBuM! or a marketplace partner), brand, category, pictures, rating and rating count, free shipping, warranty, the text About the product and the technical information. Prices are in Brazilian reais. A code that KaBuM! does not know throws an error.

### How do I automatically get KaBuM! product on kabum.com.br?

Ask an AI agent connected to Reduck to run reduck/kabum.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kabum.com.br/get-product

### Is there a kabum.com.br API to get KaBuM! product?

You do not need one. "Get KaBuM! product" drives the real kabum.com.br pages in a browser, so it works whether or not kabum.com.br offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, deal, name, brand, price, images, rating, seller, category, currency, delivery, ships_to, warranty, available, condition, about_html, card_price, list_price, installment, marketplace, price_label, availability, review_count, shipping_price, technical_information_html.

### Do I need to be logged in to kabum.com.br?

No. It only uses pages of kabum.com.br that are reachable without signing in.

### Does it change anything on kabum.com.br, or only read data?

It only reads. It looks things up on kabum.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kabum.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kabum.com.br/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kabum.com.br/get-product
