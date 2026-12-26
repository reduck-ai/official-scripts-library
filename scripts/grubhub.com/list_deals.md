# List Grubhub offers

Automatically list Grubhub offers on grubhub.com. List the restaurants and stores with an offer on Grubhub for delivery to a US ZIP code or address, as the site's Offers filter shows them, one page at a time. Each deal gives the store's name, link, picture, offers ("$10 off $50+", "BOGO 6 pc. McNuggets", "Earn $5") with the amount off, the order minimum and the terms, its delivery time (or Closed), rating, rating count, cuisines, distance and delivery fee line. Offers apply to an order or to some dishes, so a store has no price and no price before a discount: both are null. tabs gives the cuisines the site lists: pass an id back as tab to read the offers of that cuisine only; without it, every offer is read. Without zipCode or address, it reads New York 10001. A place with no offer now, or a page past the last one, returns an empty list. A place outside the United States is refused.

- Site: grubhub.com
- Address: `reduck/grubhub.com/list_deals`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/grubhub.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/grubhub.com/list_deals
```

## Input

- `tab` (string, optional): A cuisine, by its id from tabs (Pizza, Hamburgers). Omit it for every offer.
- `page` (integer, optional): The page of stores, from 1.
- `sort` (string, optional): The order of the stores: default (Recommended), distance, delivery_estimate (Fastest), avg_rating (Rating), price (low to high) or price_desc (high to low).
- `address` (string, optional): A full US address to deliver to (350 5th Ave, New York, NY 10118). Not used when zipCode is given.
- `zipCode` (string, optional): The US ZIP code to deliver to (94103). Default: 10001, New York.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `ships_to` (string, required)
- `tab` (string | null, optional)
- `page` (integer, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Grubhub offers" do?

List the restaurants and stores with an offer on Grubhub for delivery to a US ZIP code or address, as the site's Offers filter shows them, one page at a time. Each deal gives the store's name, link, picture, offers ("$10 off $50+", "BOGO 6 pc. McNuggets", "Earn $5") with the amount off, the order minimum and the terms, its delivery time (or Closed), rating, rating count, cuisines, distance and delivery fee line. Offers apply to an order or to some dishes, so a store has no price and no price before a discount: both are null. tabs gives the cuisines the site lists: pass an id back as tab to read the offers of that cuisine only; without it, every offer is read. Without zipCode or address, it reads New York 10001. A place with no offer now, or a page past the last one, returns an empty list. A place outside the United States is refused.

### How do I automatically list Grubhub offers on grubhub.com?

Ask an AI agent connected to Reduck to run reduck/grubhub.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/grubhub.com/list_deals

### Is there a grubhub.com API to list Grubhub offers?

You do not need one. "List Grubhub offers" drives the real grubhub.com pages in a browser, so it works whether or not grubhub.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, address, zipCode.

### What does it return?

It returns tab, page, tabs, deals, ships_to, has_next_page, total_results.

### Do I need to be logged in to grubhub.com?

No. It only uses pages of grubhub.com that are reachable without signing in.

### Does it change anything on grubhub.com, or only read data?

It only reads. It looks things up on grubhub.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/grubhub.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/grubhub.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/grubhub.com/list_deals
