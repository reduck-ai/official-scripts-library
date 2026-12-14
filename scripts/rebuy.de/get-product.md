# Get rebuy.de product

Automatically get rebuy.de product on rebuy.de. Read one product of rebuy.de, the German shop for refurbished and used electronics, from its url or id (from search-products), optionally with a condition grade to select. rebuy sells each item in condition grades (Exzellent, Sehr gut, Gut, Stark genutzt), each with its own price and stock: variants lists every grade with its price, whether it can be bought and the page's words for it, and condition is the selected grade, the one of price. Also returns the price new and discount, availability, the dispatch line, shipping cost (shipping_text, shipping_price), the warranty rebuy states, the other pickers (memory, colour, battery capacity) with their price differences, what is in the box (charging cable, no charger plug), technical data, description, images, rating, review_count and the reviews the page shows. A sold-out product returns price_from true, the "ab" price, every grade unavailable and condition null. A sold-out grade asked for leaves the site's own choice of grade: read condition. Prices are in EUR, for a buyer in Germany.

- Site: rebuy.de
- Address: `reduck/rebuy.de/get-product`
- Updated: 2026-12-10 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/rebuy.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/rebuy.de/get-product
```

## Input

- `id` (string, optional): rebuy.de's product id, the number after /i, in the address (from search-products). Give url or id.
- `url` (string, optional): A rebuy.de product page, for example https://www.rebuy.de/i,15675872/handy/xiaomi-poco-f7-dual-sim-512gb-silver (from search-products). Give url or id.
- `variant` (string, optional): The condition grade to select: A1 Exzellent, A2 Sehr gut, A3 Gut, A4 Stark genutzt. Default: the grade the site selects. A grade that is sold out leaves the site's own choice (condition says which).

## Output

- `id` (string, required): The id of the product the page shows (the number after /i, in its address).
- `url` (string, required): The page read, with ?variant=<grade> when a grade was asked for.
- `name` (string, required)
- `price` (number | null, required): The price of the price box, in EUR: the price of the selected condition grade. When price_from is true (out of stock), the lowest price the product had, and nobody can buy it now.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5 shown under the name. Null when the page says there is no review.
- `options` (array, required): The other pickers of the page (Speichergröße, Farbe, Akku-Kapazität). Each memory or colour value is a product page of its own (get-product reads it); the battery capacity is chosen on this page.
- `reviews` (array, required): The reviews of this model that the page shows (a few; the site has a page of its own for all of them). They cover every colour and memory size of the model: product_name says which product each one is about. Empty when the product has no review; the page then shows reviews of comparable products, which are not returned.
- `currency` (string | null, required): EUR. Null when the page shows no price.
- `delivery` (string | null, required): The dispatch line of the price box, for example "Versandbereit in 1 Werktag". Null when the product is out of stock.
- `variants` (array, required): Every condition grade of the page, in its order, each with its price and whether it can be bought.
- `warranty` (string | null, required): The warranty the page states, in its words, for example "3 Jahre rebuy Garantie".
- `condition` (string | null, required): The condition grade selected on the page, in the site's words ("Exzellent", "Sehr gut", "Gut", "Stark genutzt"): the grade of price. When the requested variant is sold out, the site selects another grade, and this is that one. Null when no grade is in stock.
- `breadcrumb` (array, required)
- `in_the_box` (array, required): The Lieferumfang section: what comes with the product (for a phone: the phone, a charging cable without plug, a SIM tool, the packaging), with the page's note on each, and its note that rebuy ships no charger plug.
- `list_price` (number | null, required): The struck-through "neu" price of the box, in EUR: the manufacturer's recommended price, or the average new price at idealo when there is none. Null when the box shows none.
- `price_from` (boolean, required): True when the price box writes "ab" before the price, which it does when no grade is in stock.
- `availability` (string | null, required): The stock line of the price box: "Auf Lager", "Nur noch 1 verfügbar!", "Derzeit nicht verfügbar".
- `requested_id` (string, required): The product id the caller asked for.
- `review_count` (integer | null, required): The count of reviews shown under the name. Null when none.
- `shipping_price` (number | null, required): What shipping adds to price, in EUR, from the shipping line ("zzgl. 3,99 € Versandkosten" is 3.99). Null when the page shows none.
- `badges` (array, optional): The badges on the picture, for example "-17 %*", "3 Jahre Garantie", "Derzeit nicht verfügbar".
- `discount` (string | null, optional): The saving against the price new, as the box writes it, for example "-17 %*".
- `selection` (string | null, optional): The line of the price box that names the selection, for example "black | 256 GB | Sehr gut".
- `attributes` (object, optional): The rows of the Technische Daten table, all of them, as the page writes them.
- `price_text` (string | null, optional): The price as the box writes it, for example "442,99 €" or "ab 325,99 €".
- `description` (string | null, optional)
- `shipping_text` (string | null, optional): The shipping line of the price box, for example "zzgl. 3,99 € Versandkosten".
- `list_price_text` (string | null, optional): As the box writes it, for example "neu 535,00 €".
- `condition_description` (string | null, optional): What the page says about the selected grade, for example "Leichte Gebrauchsspuren möglich - Voll funktionstüchtig".

## FAQ

### What does "Get rebuy.de product" do?

Read one product of rebuy.de, the German shop for refurbished and used electronics, from its url or id (from search-products), optionally with a condition grade to select. rebuy sells each item in condition grades (Exzellent, Sehr gut, Gut, Stark genutzt), each with its own price and stock: variants lists every grade with its price, whether it can be bought and the page's words for it, and condition is the selected grade, the one of price. Also returns the price new and discount, availability, the dispatch line, shipping cost (shipping_text, shipping_price), the warranty rebuy states, the other pickers (memory, colour, battery capacity) with their price differences, what is in the box (charging cable, no charger plug), technical data, description, images, rating, review_count and the reviews the page shows. A sold-out product returns price_from true, the "ab" price, every grade unavailable and condition null. A sold-out grade asked for leaves the site's own choice of grade: read condition. Prices are in EUR, for a buyer in Germany.

### How do I automatically get rebuy.de product on rebuy.de?

Ask an AI agent connected to Reduck to run reduck/rebuy.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/rebuy.de/get-product

### Is there a rebuy.de API to get rebuy.de product?

You do not need one. "Get rebuy.de product" drives the real rebuy.de pages in a browser, so it works whether or not rebuy.de offers an API for this.

### What information do I need to provide?

Optional: id, url, variant.

### What does it return?

It returns id, url, name, price, badges, images, rating, options, reviews, currency, delivery, discount, variants, warranty, condition, selection, attributes, breadcrumb, in_the_box, list_price, price_from, price_text, description, availability, requested_id, review_count, shipping_text, shipping_price, list_price_text, condition_description.

### Do I need to be logged in to rebuy.de?

No. It only uses pages of rebuy.de that are reachable without signing in.

### Does it change anything on rebuy.de, or only read data?

It only reads. It looks things up on rebuy.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/rebuy.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/rebuy.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/rebuy.de/get-product
