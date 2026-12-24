# Get Leroy Merlin Brazil product

Automatically get Leroy Merlin Brazil product on leroymerlin.com.br. Fetch one leroymerlin.com.br product page from its link or its code (as Search Leroy Merlin Brazil products returns them). Returns the code, name, brand, EAN, description, pictures, breadcrumb, the price and struck-through price in reais of the offer the page selects, its discount percentage and payment condition, installments, seller, every offer of the page (one per seller, with its price), whether the page marks it in stock, rating, review count, the rating distribution, and the first page of reviews. The site prices by region, which it picks from the browser's address and which is returned as region: a product with no offer in that region has a null price and no offers. Delivery needs a CEP on this site, so delivery and shipping_price are null. A link that is not a product page, or a product that no longer exists, fails with an error that says so. Texts are in Portuguese.

- Site: leroymerlin.com.br
- Address: `reduck/leroymerlin.com.br/get-product`
- Updated: 2026-12-20 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/leroymerlin.com.br/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/leroymerlin.com.br/get-product
```

## Input

- `url` (string, required): The product page link (https://www.leroymerlin.com.br/..._92429330) or its code (92429330).

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of the selected offer, in reais.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (null, required): Null: the page gives a delivery line only for a CEP.
- `condition` (null, required): Always null: the site sells new products only.
- `productId` (string, required): The product code ("CÓD. 92429330").
- `availability` (string | null, required): Null: the page shows no stock or delivery line before a CEP is given.
- `review_count` (integer | null, required)
- `shipping_price` (null, required): Null: the page gives a delivery price only for a CEP ("+ frete").
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `offers` (array, optional)
- `region` (string | null, optional): The price region the site picked from the browser's address (grande_sao_paulo, rio_de_janeiro...): prices and offers are those of this region.
- `seller` (string | null, optional): The seller of the selected offer ("Leroy Merlin").
- `reviews` (array, optional)
- `in_stock` (boolean | null, optional): The page's own stock mark (schema.org availability).
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price. Null when none is shown.
- `price_note` (string | null, optional): The payment condition of the price ("à vista no pix").
- `description` (string | null, optional)
- `installments` (string | null, optional): Installments of the selected offer, e.g. "2x de R$ 109,50".
- `review_pages` (integer | null, optional): How many pages of reviews the site has.
- `discount_percentage` (number | null, optional): The percentage of the offer badge ("-10%").
- `rating_distribution` (array, optional)

## FAQ

### What does "Get Leroy Merlin Brazil product" do?

Fetch one leroymerlin.com.br product page from its link or its code (as Search Leroy Merlin Brazil products returns them). Returns the code, name, brand, EAN, description, pictures, breadcrumb, the price and struck-through price in reais of the offer the page selects, its discount percentage and payment condition, installments, seller, every offer of the page (one per seller, with its price), whether the page marks it in stock, rating, review count, the rating distribution, and the first page of reviews. The site prices by region, which it picks from the browser's address and which is returned as region: a product with no offer in that region has a null price and no offers. Delivery needs a CEP on this site, so delivery and shipping_price are null. A link that is not a product page, or a product that no longer exists, fails with an error that says so. Texts are in Portuguese.

### How do I automatically get Leroy Merlin Brazil product on leroymerlin.com.br?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.com.br/get-product

### Is there a leroymerlin.com.br API to get Leroy Merlin Brazil product?

You do not need one. "Get Leroy Merlin Brazil product" drives the real leroymerlin.com.br pages in a browser, so it works whether or not leroymerlin.com.br offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns ean, url, name, brand, price, images, offers, rating, region, seller, reviews, currency, delivery, in_stock, condition, productId, breadcrumb, list_price, price_note, description, availability, installments, review_count, review_pages, shipping_price, discount_percentage, rating_distribution.

### Do I need to be logged in to leroymerlin.com.br?

No. It only uses pages of leroymerlin.com.br that are reachable without signing in.

### Does it change anything on leroymerlin.com.br, or only read data?

It only reads. It looks things up on leroymerlin.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.com.br/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/leroymerlin.com.br/get-product
