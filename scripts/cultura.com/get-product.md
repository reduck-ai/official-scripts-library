# Get Cultura product

Automatically get Cultura product on cultura.com. Get the details of one Cultura product.

- Site: cultura.com
- Address: `reduck/cultura.com/get-product`
- Updated: 2026-12-28 (v14)
- Author: Reduck AI (reduck)

## About

Give it a product link or id. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cultura.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cultura.com/get-product
```

## Input

- `product` (string, required): A cultura.com product link (https://www.cultura.com/p-....html) or a product id from search-products.

## Output

- `id` (string, required): Cultura product id (sku), used by add_to_cart and get-product-offers.
- `url` (string, required): The product page, in the form get-product takes.
- `name` (string | null, required): The name as the page writes it.
- `price` (number | null, required): The price of the offer the page selects in its buy box: Cultura's own, or a partner seller's. Null when the page shows no price.
- `coupon` (string | null, required): What still comes off price and on what condition, in the page's words: its promotion flag, then its promotion banner ("-20% au panier - CULTUR'ADDICT : profitez d'une remise de 20% au panier Prix réservé … Identifiez-vous avec votre compte client Cultura lors de votre achat."). Null when the page shows none, when price already counts it, and on a partner seller's offer.
- `images` (array, required): Every picture of the product's gallery, main picture first, as https links on cdn.cultura.com.
- `rating` (number | null, required): Average rating out of 5.
- `currency` (string, required): The currency of the prices: EUR.
- `delivery` (string | null, required): The home delivery line of the selected offer, in the page's words ("Livraison 4,00€ à domicile dès le 23/12/26"). Null when the page shows only a delivery to a store ("Livraison en magasin dès le …"), which is a pickup.
- `ships_to` (string | null, required): The place the page names for its delivery line. Null: Cultura's product page names none, its delivery is one promise for France.
- `condition` (string | null, required): The condition line of the selected offer, as the page writes it ("État : Neuf", "Occasion : Très Bon Etat"). Null when the page shows none (an ebook).
- `availability` (string | null, required): The stock line of the selected offer, in the page's words ("en stock cultura", "en stock vendeur", "précommande - sortie le 31/12/27", "ebook").
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The cost of home delivery the page shows for a partner seller's offer ("Livraison 4,00€ à domicile" is 4). Null when the page shows no home delivery cost: Cultura's own offer shows only a delivery to a store, whose cost the page does not state before the basket.
- `ean` (string | null, optional): The product's barcode.
- `seller` (string | null, optional): Who sells and ships the selected offer ("Cultura", or the partner seller's name). Null when the page names none (an ebook).
- `category` (string | null, optional): The category path, from the top level down.
- `in_stock` (boolean, optional): True when Cultura itself has it in stock.
- `list_price` (number | null, optional): The struck price the page shows beside the selected offer's price, before a discount.
- `description` (string | null, optional): The product description as plain text.
- `author_or_brand` (string | null, optional): The line under the name: the author of a book, the brand of other products.
- `marketplace_offers` (integer, optional): How many marketplace sellers offer it.
- `cheapest_marketplace_price` (number | null, optional): The lowest price of a marketplace seller, without shipping.

## FAQ

### What does "Get Cultura product" do?

Read one cultura.com product page by its link or product id: name, the price of the offer the page selects (Cultura's own or a partner seller's), struck price, the promotion that still comes off the price with its condition (coupon), seller, condition, stock line, home delivery line and its cost, every picture, rating, category, description and marketplace offer count. When Cultura's own offer is selected, the page shows only a delivery to a store, so delivery and shipping_price are null.

### How do I automatically get Cultura product on cultura.com?

Ask an AI agent connected to Reduck to run reduck/cultura.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cultura.com/get-product

### Is there a cultura.com API to get Cultura product?

You do not need one. "Get Cultura product" drives the real cultura.com pages in a browser, so it works whether or not cultura.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, ean, url, name, price, coupon, images, rating, seller, category, currency, delivery, in_stock, ships_to, condition, list_price, description, availability, review_count, shipping_price, author_or_brand, marketplace_offers, cheapest_marketplace_price.

### Do I need to be logged in to cultura.com?

No. It only uses pages of cultura.com that are reachable without signing in.

### Does it change anything on cultura.com, or only read data?

It only reads. It looks things up on cultura.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cultura.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cultura.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cultura.com/get-product
