# List Leboncoin deals (Bons plans)

Automatically list Leboncoin deals (Bons plans) on leboncoin.fr. List the offers of the "Bons plans !" page of leboncoin.fr: gift cards of partner shops sold with a share offered at purchase (for example "4% offerts immédiatement", with where the card is valid), and promo codes of partners. Each deal has its title, link, image, the offer as the page writes it and its percent, and the page section it is in. Returns the sections of the page as tabs; pass a tab id to read one section only. The page shows no price and no price before a discount, so those fields are null. Price drops on single classified ads are not on this page: search-products returns the price before the drop of each ad.

- Site: leboncoin.fr
- Address: `reduck/leboncoin.fr/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/leboncoin.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/leboncoin.fr/list_deals
```

## Input

- `tab` (string, optional): A section of the Bons plans page, by its id from tabs (for example edito_content-1). Omit to read every section.

## Output

- `tab` (string | null, required): The tab read, or null for every section.
- `url` (string, required): The Bons plans page that was read.
- `tabs` (array, required): The sections of the Bons plans page, in the page's order.
- `deals` (array, required)

## FAQ

### What does "List Leboncoin deals (Bons plans)" do?

List the offers of the "Bons plans !" page of leboncoin.fr: gift cards of partner shops sold with a share offered at purchase (for example "4% offerts immédiatement", with where the card is valid), and promo codes of partners. Each deal has its title, link, image, the offer as the page writes it and its percent, and the page section it is in. Returns the sections of the page as tabs; pass a tab id to read one section only. The page shows no price and no price before a discount, so those fields are null. Price drops on single classified ads are not on this page: search-products returns the price before the drop of each ad.

### How do I automatically list Leboncoin deals (Bons plans) on leboncoin.fr?

Ask an AI agent connected to Reduck to run reduck/leboncoin.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leboncoin.fr/list_deals

### Is there a leboncoin.fr API to list Leboncoin deals (Bons plans)?

You do not need one. "List Leboncoin deals (Bons plans)" drives the real leboncoin.fr pages in a browser, so it works whether or not leboncoin.fr offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to leboncoin.fr?

No. It only uses pages of leboncoin.fr that are reachable without signing in.

### Does it change anything on leboncoin.fr, or only read data?

It only reads. It looks things up on leboncoin.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/leboncoin.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leboncoin.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/leboncoin.fr/list_deals
