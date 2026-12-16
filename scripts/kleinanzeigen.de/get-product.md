# Get Kleinanzeigen ad

Automatically get Kleinanzeigen ad on kleinanzeigen.de. Get one Kleinanzeigen ad from its link or numeric id (as search-products returns them): name, price as a number and as shown (e.g. "900 € VB", VB meaning negotiable), the earlier price when the seller lowered it, the shipping line and its price when the seller ships ("Versand ab 2,49 €"), the ad's state when the site marks it reserved or deleted, condition, all photos, full description, location, posting date, the site's attributes and features, and the seller: private or business (businesses are named, with their shop link) and a link to the seller's other ads. Ads have no product rating: rating and review_count are null. An ad that was removed fails with cause "not_found". When Kleinanzeigen refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: kleinanzeigen.de
- Address: `reduck/kleinanzeigen.de/get-product`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kleinanzeigen.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kleinanzeigen.de/get-product
```

## Input

- `url` (string, required): The ad's Kleinanzeigen link (https://www.kleinanzeigen.de/s-anzeige/...) or its numeric id, as search-products returns them.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): In euros. Null when the ad shows no number ("VB" alone, "Zu verschenken").
- `images` (array, required)
- `rating` (null, required): Always null: the site shows no numeric seller rating on an ad.
- `currency` (string | null, required)
- `delivery` (string | null, required): The shipping line with its price, as shown ("Versand ab 2,49 €"). Null when the ad shows no shipping price.
- `condition` (string | null, required): The ad's Zustand attribute as shown, e.g. "Sehr Gut". Null when the ad has none.
- `availability` (string | null, required): The ad's state when the site marks it ("Reserviert", "Gelöscht"), else its shipping line ("Versand ab 2,49 €", "Nur Abholung"). Null when it shows neither.
- `review_count` (null, required): Always null.
- `shipping_price` (number | null, required): The lowest shipping price the ad shows ("Versand ab 2,49 €" is 2.49), in euros. Null for pickup only or when none is shown.
- `posted` (string | null, optional): Posting date as shown (DD.MM.YYYY).
- `seller` (object | null, optional)
- `features` (array, optional)
- `location` (string | null, optional): Postal code, state and town as shown.
- `shipping` (string | null, optional): The line beside the price as shown, also "Nur Abholung" (pickup only).
- `attributes` (array, optional): As the site labels them (in German), e.g. Zustand (condition), Art, Typ.
- `list_price` (number | null, optional): The struck-through price the seller lowered from. Null when none is shown.
- `price_text` (string | null, optional): e.g. "420 € VB" (VB: negotiable).
- `description` (string | null, optional)

## FAQ

### What does "Get Kleinanzeigen ad" do?

Get one Kleinanzeigen ad from its link or numeric id (as search-products returns them): name, price as a number and as shown (e.g. "900 € VB", VB meaning negotiable), the earlier price when the seller lowered it, the shipping line and its price when the seller ships ("Versand ab 2,49 €"), the ad's state when the site marks it reserved or deleted, condition, all photos, full description, location, posting date, the site's attributes and features, and the seller: private or business (businesses are named, with their shop link) and a link to the seller's other ads. Ads have no product rating: rating and review_count are null. An ad that was removed fails with cause "not_found". When Kleinanzeigen refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get Kleinanzeigen ad on kleinanzeigen.de?

Ask an AI agent connected to Reduck to run reduck/kleinanzeigen.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kleinanzeigen.de/get-product

### Is there a kleinanzeigen.de API to get Kleinanzeigen ad?

You do not need one. "Get Kleinanzeigen ad" drives the real kleinanzeigen.de pages in a browser, so it works whether or not kleinanzeigen.de offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, price, images, posted, rating, seller, currency, delivery, features, location, shipping, condition, attributes, list_price, price_text, description, availability, review_count, shipping_price.

### Do I need to be logged in to kleinanzeigen.de?

No. It only uses pages of kleinanzeigen.de that are reachable without signing in.

### Does it change anything on kleinanzeigen.de, or only read data?

It only reads. It looks things up on kleinanzeigen.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kleinanzeigen.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kleinanzeigen.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kleinanzeigen.de/get-product
