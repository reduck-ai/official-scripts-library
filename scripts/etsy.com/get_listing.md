# Etsy get listing

Get an Etsy listing's title, description, images, price, availability, rating and shop.

- Site: etsy.com
- Address: `reduck/etsy.com/get_listing`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

Use it to compare products or follow a price. It reads the public product page. On a managed browser, set the country to US, because Etsy blocks managed browsers with no country. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/etsy.com/get_listing`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/etsy.com/get_listing
```

## Input

- `listing` (string, required): An Etsy listing ID (e.g. "993944520") or any Etsy listing URL containing one (e.g. https://www.etsy.com/listing/993944520/some-slug).

## Output

- `found` (boolean, required)
- `id` (string | null, optional)
- `url` (string | null, optional)
- `name` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `shopUrl` (string | null, optional)
- `category` (array, optional)
- `currency` (string | null, optional)
- `material` (string | null, optional)
- `shopName` (string | null, optional)
- `listPrice` (number | null, optional)
- `description` (string | null, optional)
- `reviewCount` (integer | null, optional)
- `availability` (string | null, optional)
- `freeShipping` (boolean | null, optional)
- `shipsFromCountry` (string | null, optional)

## FAQ

### What does "Etsy get listing" do?

Reads an Etsy listing's title, description, images, price, availability, rating and shop from its public product page. On a managed browser, set country to US: Etsy blocks managed browsers that have no country.

### What information do I need to provide?

Required: listing.

### What does it return?

It returns id, url, name, found, price, images, rating, shopUrl, category, currency, material, shopName, listPrice, description, reviewCount, availability, freeShipping, shipsFromCountry.

### Do I need to be logged in to etsy.com?

No. It only uses pages of etsy.com that are reachable without signing in.

### Does it change anything on etsy.com, or only read data?

It only reads. It looks things up on etsy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/etsy.com/get_listing, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/etsy.com/get_listing

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/etsy.com/get_listing
