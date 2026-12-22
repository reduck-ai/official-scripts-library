# Get Expert product

Automatically get Expert product on expert.it. Read one product of the expert.it store (Italy) from its page URL or its code (EXP901518): code, url, name, brand, manufacturer code, EANs, price for home delivery in EUR, the struck-through price with its label (the average price of the last 60 days) and the discount badge, availability ("Disponibile"), whether it can be added to the cart, the shipping date line, the shipping price (the lowest, as the page gives it "from"), rating, images, badges (flyer and sale labels), key specs, energy class, loyalty points and breadcrumb. expert.it shows no review count and no reviews, and no condition: these are null. A product that cannot be bought online shows no stock line: availability is then null and can_add_to_cart false. A code that expert.it does not know fails with cause "not_found".

- Site: expert.it
- Address: `reduck/expert.it/get-product`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/expert.it/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/expert.it/get-product
```

## Input

- `url` (string, optional): The product's page on expert.it, as url of Search Expert products gives it.
- `code` (string, optional): Expert's product code instead of url, for example EXP901518.

## Output

- `url` (string, required): The product's page, in the form this script takes.
- `code` (string, required): Expert's product code (EXP and digits).
- `name` (string, required)
- `price` (number | null, required): Price in euros for home delivery ("Ricevilo a casa"), as the page shows it.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5, as the stars' tooltip gives it. Null when the page shows no stars.
- `currency` (string | null, required): EUR, or null when price is null.
- `delivery` (string | null, required): The shipping date line, for example "Data prevista spedizione: 21/12/2026 - 23/12/2026". Null when the page shows none.
- `ships_to` (string | null, required): Null: expert.it names no place for its delivery line; home delivery is one promise for Italy.
- `condition` (string | null, required): Null: expert.it states no condition, it sells new products.
- `availability` (string | null, required): The stock line for home delivery ("Disponibile"), else the shipping date line. Null when the page shows neither, as on a product that cannot be bought online.
- `review_count` (integer | null, required): Always null: expert.it shows no review count and no reviews.
- `shipping_price` (number | null, required): The delivery price the page gives, in euros: the lowest one, as the page writes "a partire da" (from) before it. Null when the page shows none.
- `eans` (array, optional): The product's barcodes, from the page's own data.
- `brand` (string | null, optional)
- `badges` (array, optional): The labels of the badge images beside the price, for example "Volantino Sottocosto Sottoprezzi" or "Label Sottocosto".
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): Struck-through price, null when the page shows none.
- `price_note` (string | null, optional): The line under the price, for example "Prezzo per la modalità Ricevi a casa".
- `description` (string | null, optional): The key specs beside the picture, one per line.
- `energy_class` (string | null, optional)
- `points_label` (string | null, optional): The loyalty points line, for example "Con questo articolo guadagni 149 punti".
- `discount_label` (string | null, optional): The discount badge, for example "-6%".
- `shipping_label` (string | null, optional): The delivery price line as the page writes it, for example "Spese di spedizione a partire da 6,99€".
- `can_add_to_cart` (boolean, optional): True when the page shows the add-to-cart button for home delivery.
- `list_price_label` (string | null, optional): What the struck-through price is, from its info icon, for example "Prezzo medio degli ultimi 60 giorni applicato nei negozi Expert fisici e online".
- `manufacturer_code` (string | null, optional): The "Id Prodotto" the page shows, for example MYE73QLA.

## FAQ

### What does "Get Expert product" do?

Read one product of the expert.it store (Italy) from its page URL or its code (EXP901518): code, url, name, brand, manufacturer code, EANs, price for home delivery in EUR, the struck-through price with its label (the average price of the last 60 days) and the discount badge, availability ("Disponibile"), whether it can be added to the cart, the shipping date line, the shipping price (the lowest, as the page gives it "from"), rating, images, badges (flyer and sale labels), key specs, energy class, loyalty points and breadcrumb. expert.it shows no review count and no reviews, and no condition: these are null. A product that cannot be bought online shows no stock line: availability is then null and can_add_to_cart false. A code that expert.it does not know fails with cause "not_found".

### How do I automatically get Expert product on expert.it?

Ask an AI agent connected to Reduck to run reduck/expert.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.it/get-product

### Is there a expert.it API to get Expert product?

You do not need one. "Get Expert product" drives the real expert.it pages in a browser, so it works whether or not expert.it offers an API for this.

### What information do I need to provide?

Optional: url, code.

### What does it return?

It returns url, code, eans, name, brand, price, badges, images, rating, currency, delivery, ships_to, condition, breadcrumb, list_price, price_note, description, availability, energy_class, points_label, review_count, discount_label, shipping_label, shipping_price, can_add_to_cart, list_price_label, manufacturer_code.

### Do I need to be logged in to expert.it?

No. It only uses pages of expert.it that are reachable without signing in.

### Does it change anything on expert.it, or only read data?

It only reads. It looks things up on expert.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/expert.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.it/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/expert.it/get-product
