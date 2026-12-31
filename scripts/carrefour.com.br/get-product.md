# Get Carrefour Brazil product

Automatically get Carrefour Brazil product on carrefour.com.br. Read one product of Carrefour Brazil (carrefour.com.br, the Shopping store) from its link or its SKU id, as Search Carrefour Brazil products returns them. Returns the name, brand, codes, price in reais (the Pix price the page shows first), the struck-through price, the Pix discount, the card price and its installments, the store's coupons for the product (the code to type in the cart and what it saves, such as "Cupom TV100: R$100 OFF nas suas compras"), seller and other sellers' offers, pictures, badges, options (voltage, colour, size) with the link of each, category path, description and specifications. With zipCode, a Brazilian postcode (CEP), the price and stock are those of that place, and it also returns the delivery line with its cost, every pickup and delivery option there, and ships_to, the place the page names; without it the page shows no delivery, so these are null. A product out of stock has the store's line as availability, and a null price when the page shows none. The site shows no rating or review. A postcode the store does not know is refused, and a link to a product that no longer exists fails with cause "not_found". Texts are in Portuguese.

- Site: carrefour.com.br
- Address: `reduck/carrefour.com.br/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.com.br/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.com.br/get-product
```

## Input

- `url` (string, required): The product's link, for example https://www.carrefour.com.br/produto/air-fryer-mondial-forno-oven-afon-12l-bi-preto-e-inox-12-litros-220v-328460361, or its SKU id, for example 328460361.
- `zipCode` (string, optional): A Brazilian postcode (CEP), for example 01310-100: the price, the stock and the delivery are then those for that place. Without it the page names no place and shows no delivery.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The first price of the page, "à vista no Pix", without the coupon. Null when the page shows none.
- `coupon` (string | null, required): The store's coupons for this product, with the code to type in the cart and what it saves, in the words of the store's coupon page: "Cupom TV100: R$100 OFF nas suas compras". The product page draws the coupon as a stamp ("R$ 100 OFF"). Several are separated by "; ". Null when none applies, or when the product is out of stock.
- `images` (array, required)
- `rating` (number | null, required): Null: the site shows no rating.
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery option of the page, with its date and cost.
- `ships_to` (string | null, required): The place the page names, for example "Avenida Paulista, Bela Vista - São Paulo - SP". Null without zipCode.
- `condition` (string | null, required): The condition the page's specifications state, for example "Novo". Null when they state none; the name of a display product then often says "Vitrine".
- `availability` (string | null, required): The page's out-of-stock line, else the first pickup or delivery line for the postcode, else the store's refusal to deliver there. Null when the page shows none.
- `review_count` (integer | null, required): Null: the site shows no review.
- `shipping_price` (number | null, required): The cost of the first delivery option of the page, 0 when it is free. Null without zipCode, or when the store does not deliver there.
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `seller` (string | null, optional)
- `options` (array, optional)
- `in_stock` (boolean, optional)
- `reference` (string | null, optional)
- `breadcrumb` (array, optional)
- `card_price` (number | null, optional): The price with any other means of payment than Pix.
- `list_price` (number | null, optional): The struck-through price ("De:"), null when the page shows none.
- `product_id` (string, optional)
- `description` (string | null, optional)
- `installments` (object | null, optional): The longest interest-free installments with any credit card.
- `other_offers` (array, optional)
- `specifications` (array, optional)
- `delivery_options` (array, optional): Every pickup and delivery option for the postcode, in the page's order.
- `pix_discount_percent` (number | null, optional): The badge beside the Pix price, "12% OFF" the card price. Null when there is none.
- `store_card_installments` (object | null, optional): The longest interest-free installments with Carrefour's own cards.

## FAQ

### What does "Get Carrefour Brazil product" do?

Read one product of Carrefour Brazil (carrefour.com.br, the Shopping store) from its link or its SKU id, as Search Carrefour Brazil products returns them. Returns the name, brand, codes, price in reais (the Pix price the page shows first), the struck-through price, the Pix discount, the card price and its installments, the store's coupons for the product (the code to type in the cart and what it saves, such as "Cupom TV100: R$100 OFF nas suas compras"), seller and other sellers' offers, pictures, badges, options (voltage, colour, size) with the link of each, category path, description and specifications. With zipCode, a Brazilian postcode (CEP), the price and stock are those of that place, and it also returns the delivery line with its cost, every pickup and delivery option there, and ships_to, the place the page names; without it the page shows no delivery, so these are null. A product out of stock has the store's line as availability, and a null price when the page shows none. The site shows no rating or review. A postcode the store does not know is refused, and a link to a product that no longer exists fails with cause "not_found". Texts are in Portuguese.

### How do I automatically get Carrefour Brazil product on carrefour.com.br?

Ask an AI agent connected to Reduck to run reduck/carrefour.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.com.br/get-product

### Is there a carrefour.com.br API to get Carrefour Brazil product?

You do not need one. "Get Carrefour Brazil product" drives the real carrefour.com.br pages in a browser, so it works whether or not carrefour.com.br offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, url, gtin, name, brand, price, badges, coupon, images, rating, seller, options, currency, delivery, in_stock, ships_to, condition, reference, breadcrumb, card_price, list_price, product_id, description, availability, installments, other_offers, review_count, shipping_price, specifications, delivery_options, pix_discount_percent, store_card_installments.

### Do I need to be logged in to carrefour.com.br?

No. It only uses pages of carrefour.com.br that are reachable without signing in.

### Does it change anything on carrefour.com.br, or only read data?

It only reads. It looks things up on carrefour.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.com.br/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.com.br/get-product
