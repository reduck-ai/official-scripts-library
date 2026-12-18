# Get Discogs marketplace item

Automatically get Discogs marketplace item on discogs.com. Read one item for sale on the Discogs marketplace, from its URL or its id (as Search Discogs marketplace items returns them): release title, artists, the price in the seller's currency, shipping price to the browser's country, media and sleeve condition, seller with feedback rating and where it ships from, deal mark, whether it accepts offers, seller notes, format, labels and catalog numbers, barcodes, release and master release, copies for sale, and pictures. An item that is sold or withdrawn says why in availability; an id with no item fails with cause "not_found". Run it from the United States: Discogs leaves its pages empty for some browsers. When Discogs refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: discogs.com
- Address: `reduck/discogs.com/get-product`
- Updated: 2026-12-17 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/discogs.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/discogs.com/get-product
```

## Input

- `id` (string, optional): The item's id, as Search Discogs marketplace items returns it. Give url or id.
- `url` (string, optional): The item's URL, https://www.discogs.com/shop/item/<id> (or the older /sell/item/<id>).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required): The release title, as the page writes it.
- `price` (number | null, required): The price the seller asks, in the seller's currency, as the page shows it.
- `images` (array, required): The seller's own photos first when there are any, then the release's pictures, main one first.
- `rating` (number | null, required): Null: the item page rates the seller, not the item (see seller_rating).
- `currency` (string | null, required): Currency of price, ISO 4217 (the seller's own).
- `delivery` (string | null, required): Null: the page shows no delivery line, only the shipping price and where it ships from.
- `condition` (string | null, required): Media and sleeve grades as Discogs names them, e.g. "Media: Mint (M), Sleeve: Very Good Plus (VG+)".
- `availability` (string | null, required): Why the item cannot be bought (sold, withdrawn), when the site says so; null for an item on sale: the page shows no stock line.
- `review_count` (integer | null, required): Null: see seller_rating_count.
- `shipping_price` (number | null, required): Shipping to the browser's country, in currency. Null when the page shows none, or one in another currency.
- `notes` (string | null, optional)
- `format` (string | null, optional): Formats as the page lists them, e.g. "2 x Vinyl, LP, Album, Reissue, 180 Gram, Gatefold".
- `labels` (array, optional)
- `seller` (string | null, optional)
- `artists` (array, optional)
- `is_deal` (boolean, optional)
- `barcodes` (array, optional)
- `released` (string | null, optional)
- `master_id` (integer | null, optional)
- `release_id` (integer | null, optional)
- `ships_from` (string | null, optional)
- `listed_date` (string | null, optional)
- `release_url` (string | null, optional)
- `allows_offers` (boolean, optional)
- `seller_rating` (number | null, optional): Percent of positive feedback.
- `copies_for_sale` (integer | null, optional): How many copies of this release are for sale on the marketplace.
- `media_condition` (string | null, optional)
- `release_country` (string | null, optional)
- `sleeve_condition` (string | null, optional)
- `shipping_currency` (string | null, optional)
- `seller_rating_count` (integer | null, optional)
- `free_shipping_minimum` (number | null, optional)

## FAQ

### What does "Get Discogs marketplace item" do?

Read one item for sale on the Discogs marketplace, from its URL or its id (as Search Discogs marketplace items returns them): release title, artists, the price in the seller's currency, shipping price to the browser's country, media and sleeve condition, seller with feedback rating and where it ships from, deal mark, whether it accepts offers, seller notes, format, labels and catalog numbers, barcodes, release and master release, copies for sale, and pictures. An item that is sold or withdrawn says why in availability; an id with no item fails with cause "not_found". Run it from the United States: Discogs leaves its pages empty for some browsers. When Discogs refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get Discogs marketplace item on discogs.com?

Ask an AI agent connected to Reduck to run reduck/discogs.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/discogs.com/get-product

### Is there a discogs.com API to get Discogs marketplace item?

You do not need one. "Get Discogs marketplace item" drives the real discogs.com pages in a browser, so it works whether or not discogs.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, notes, price, format, images, labels, rating, seller, artists, is_deal, barcodes, currency, delivery, released, condition, master_id, release_id, ships_from, listed_date, release_url, availability, review_count, allows_offers, seller_rating, shipping_price, copies_for_sale, media_condition, release_country, sleeve_condition, shipping_currency, seller_rating_count, free_shipping_minimum.

### Do I need to be logged in to discogs.com?

No. It only uses pages of discogs.com that are reachable without signing in.

### Does it change anything on discogs.com, or only read data?

It only reads. It looks things up on discogs.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/discogs.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/discogs.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/discogs.com/get-product
