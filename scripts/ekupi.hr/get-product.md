# Get eKupi.hr product

Automatically get eKupi.hr product on ekupi.hr. Read one product of eKupi.hr, the Croatian online shop, from its URL or its product code (EK…): name, code, price in euros, the lowest price of the previous 30 days that the page strikes through, the card-payment offer, its pictures, rating and review count, the delivery line, warranty and return lines, its short description, its stickers and its breadcrumb. The reviews themselves load on a tab of their own and are not returned. A code that matches no product fails with cause "not_found". When eKupi refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: ekupi.hr
- Address: `reduck/ekupi.hr/get-product`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ekupi.hr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ekupi.hr/get-product
```

## Input

- `id` (string, optional): The product code (for example EK000742984), as Search eKupi products returns it in id. Give url or id.
- `url` (string, optional): The product's page on www.ekupi.hr, as Search eKupi products returns it.

## Output

- `id` (string, required)
- `url` (string, required): The page the browser ended on.
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The page's delivery line ("Dostavljamo već od 21.12.2026").
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The page's delivery line ("Dostavljamo već od 21.12.2026"). Null when it shows none.
- `review_count` (integer | null, required): The count beside the stars ("(3)"). Null when the page shows none.
- `shipping_price` (number | null, required): Null: the page shows no delivery price for the product.
- `badges` (array, optional): The stickers on the picture, for example "Isporuka odmah".
- `returns` (string | null, optional)
- `warranty` (string | null, optional)
- `breadcrumb` (array, optional)
- `card_price` (number | null, optional)
- `list_price` (number | null, optional): The struck-through price beside the price. Null when the page shows none.
- `description` (string | null, optional)
- `card_price_label` (string | null, optional): For example "10% uz MASTER".
- `list_price_label` (string | null, optional): Its label, as the page writes it ("Najniža cijena u prethodnih 30 dana").
- `lowest_price_note` (string | null, optional): The page's line on an earlier price ("Cijena na 10.09.2026 : 1.449,00 €").

## FAQ

### What does "Get eKupi.hr product" do?

Read one product of eKupi.hr, the Croatian online shop, from its URL or its product code (EK…): name, code, price in euros, the lowest price of the previous 30 days that the page strikes through, the card-payment offer, its pictures, rating and review count, the delivery line, warranty and return lines, its short description, its stickers and its breadcrumb. The reviews themselves load on a tab of their own and are not returned. A code that matches no product fails with cause "not_found". When eKupi refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get eKupi.hr product on ekupi.hr?

Ask an AI agent connected to Reduck to run reduck/ekupi.hr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ekupi.hr/get-product

### Is there a ekupi.hr API to get eKupi.hr product?

You do not need one. "Get eKupi.hr product" drives the real ekupi.hr pages in a browser, so it works whether or not ekupi.hr offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, price, badges, images, rating, returns, currency, delivery, warranty, condition, breadcrumb, card_price, list_price, description, availability, review_count, shipping_price, card_price_label, list_price_label, lowest_price_note.

### Do I need to be logged in to ekupi.hr?

No. It only uses pages of ekupi.hr that are reachable without signing in.

### Does it change anything on ekupi.hr, or only read data?

It only reads. It looks things up on ekupi.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ekupi.hr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ekupi.hr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ekupi.hr/get-product
