# Get JouéClub product

Automatically get JouéClub product on joueclub.fr. Reads one product of the JouéClub (joueclub.fr) toy shop from its link or its EAN: name, brand, JouéClub reference, price with VAT in EUR, price before a discount with the discount badge, the offers of the page with their conditions, online stock, rating and review count (Avis Vérifiés) with the reviews the page shows, pictures, category path, description, minimum age, dimensions and the warnings of the page. A product with no online price has price null.

- Site: joueclub.fr
- Address: `reduck/joueclub.fr/get-product`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joueclub.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joueclub.fr/get-product
```

## Input

- `url` (string, optional): The product page on www.joueclub.fr, as url of search-products or list_deals: it ends with -<EAN>.html.
- `product_id` (string, optional): The EAN of the product, as product_id of search-products. Give url or product_id.

## Output

- `age` (string | null, required): The minimum age, for example 12 mois.
- `ref` (string | null, required)
- `url` (string, required)
- `name` (string | null, required)
- `brand` (string | null, required)
- `deals` (array, required): The offers the page shows for the product, for example 30% de remise, with their conditions as the site writes them.
- `price` (number | null, required): The price to pay online, with VAT, in currency. Null when the page shows no price.
- `images` (array, required): Every picture of the gallery, main picture first.
- `rating` (number | null, required): Average stars out of 5 (Avis Vérifiés). Null without reviews.
- `reviews` (array, required): The reviews the page shows (the most recent, up to 5).
- `currency` (string | null, required): ISO 4217 code, EUR. Null when the page shows no price.
- `delivery` (string | null, required): The delivery line: the Livraison offerte offer as the page writes it (Livraison offerte sur la marque LEGO), else the row of the product's parcel type, for example Colis Normal : 6,99 € - 2 à 4 jours ouvrés. Null when the page gives none.
- `mentions` (array, required): The warnings of the page, for example Attention : À utiliser sous la surveillance d'un adulte.
- `condition` (null, required): Always null: JouéClub sells new products and its page shows no condition.
- `image_url` (string | null, required): The main picture, at its original size.
- `breadcrumb` (array, required): The category path of the page.
- `list_price` (number | null, required): The struck-through price, with VAT. Null when there is no discount.
- `product_id` (string | null, required): The EAN of the product.
- `description` (string | null, required): The text of Tout savoir sur le produit, without HTML.
- `availability` (string | null, required): The online stock status as the site writes it, for example En stock.
- `review_count` (integer, required): The number of reviews that rating is the average of.
- `dimensions_cm` (object | null, required): Length, width and height of the product in cm. Null when the page gives none.
- `shipping_price` (number | null, required): The price in EUR of delivery in 2 to 4 working days for the product's parcel type, from the table of Voir toutes les options de livraison (Colis Normal 6,99). Null with a Livraison offerte offer (it holds conditions, see delivery), with a supplier's direct delivery, or with no price.
- `available_online` (boolean, required): True when the site can deliver the product.
- `type` (string | null, optional): simple for one product, another value for a product with variants.
- `discount_label` (string | null, optional): For example -30%. Null without a discount.

## FAQ

### What does "Get JouéClub product" do?

Reads one product of the JouéClub (joueclub.fr) toy shop from its link or its EAN: name, brand, JouéClub reference, price with VAT in EUR, price before a discount with the discount badge, the offers of the page with their conditions, online stock, rating and review count (Avis Vérifiés) with the reviews the page shows, pictures, category path, description, minimum age, dimensions and the warnings of the page. A product with no online price has price null.

### How do I automatically get JouéClub product on joueclub.fr?

Ask an AI agent connected to Reduck to run reduck/joueclub.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joueclub.fr/get-product

### Is there a joueclub.fr API to get JouéClub product?

You do not need one. "Get JouéClub product" drives the real joueclub.fr pages in a browser, so it works whether or not joueclub.fr offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns age, ref, url, name, type, brand, deals, price, images, rating, reviews, currency, delivery, mentions, condition, image_url, breadcrumb, list_price, product_id, description, availability, review_count, dimensions_cm, discount_label, shipping_price, available_online.

### Do I need to be logged in to joueclub.fr?

No. It only uses pages of joueclub.fr that are reachable without signing in.

### Does it change anything on joueclub.fr, or only read data?

It only reads. It looks things up on joueclub.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joueclub.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joueclub.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joueclub.fr/get-product
