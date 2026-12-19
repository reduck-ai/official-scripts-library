# List Carrefour UAE deals

Automatically list Carrefour UAE deals on carrefouruae.com. List the deals of Carrefour UAE's Deals Zone (carrefouruae.com), one page of 28 products at a time. tabs lists the sections of the Deals Zone (for example Top deals, Dubai's biggest deals, Smartphones deals), each with its id; pass one back as tab to read that section's full list, which the section's See All page shows. Without tab, the first section is read. Each deal has its product id (Get Carrefour UAE product takes it), link, name, price in dirhams and the struck-through price before the discount, discount label, unit price and size lines, images, availability, delivery line, rating, review count, badges, seller and whether it is sponsored. list_price is null when the card shows no struck-through price. The sections change with Carrefour's promotions: an unknown tab is refused with the list of the ones online. When Carrefour refuses this browser, the run fails with cause "blocked": run it again on another browser, from the UAE.

- Site: carrefouruae.com
- Address: `reduck/carrefouruae.com/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefouruae.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefouruae.com/list_deals
```

## Input

- `tab` (string, optional): A tab id from tabs, e.g. promo-bestdeals-18dec. Omit to read the first section of the Deals Zone.
- `page` (integer, optional)

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `url` (string, optional)
- `page` (integer, optional)
- `title` (string | null, optional)
- `currency` (string | null, optional)
- `total_pages` (integer | null, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Carrefour UAE deals" do?

List the deals of Carrefour UAE's Deals Zone (carrefouruae.com), one page of 28 products at a time. tabs lists the sections of the Deals Zone (for example Top deals, Dubai's biggest deals, Smartphones deals), each with its id; pass one back as tab to read that section's full list, which the section's See All page shows. Without tab, the first section is read. Each deal has its product id (Get Carrefour UAE product takes it), link, name, price in dirhams and the struck-through price before the discount, discount label, unit price and size lines, images, availability, delivery line, rating, review count, badges, seller and whether it is sponsored. list_price is null when the card shows no struck-through price. The sections change with Carrefour's promotions: an unknown tab is refused with the list of the ones online. When Carrefour refuses this browser, the run fails with cause "blocked": run it again on another browser, from the UAE.

### How do I automatically list Carrefour UAE deals on carrefouruae.com?

Ask an AI agent connected to Reduck to run reduck/carrefouruae.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefouruae.com/list_deals

### Is there a carrefouruae.com API to list Carrefour UAE deals?

You do not need one. "List Carrefour UAE deals" drives the real carrefouruae.com pages in a browser, so it works whether or not carrefouruae.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to carrefouruae.com?

No. It only uses pages of carrefouruae.com that are reachable without signing in.

### Does it change anything on carrefouruae.com, or only read data?

It only reads. It looks things up on carrefouruae.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefouruae.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefouruae.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefouruae.com/list_deals
