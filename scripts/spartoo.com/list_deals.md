# List Spartoo deals

Automatically list Spartoo deals on spartoo.com. Lists the products of a deals page of Spartoo France (spartoo.com), 144 at a time: by default the Bons plans entry of the store menu (chaussures-pas-cher), or another deals page by its id from tabs (a section such as chaussures-pas-cher-femme-chaussures, or the sales page soldes and its sections). Each product has its id, link, brand, name, picture, price in euros and the price before the discount that the card strikes out, the discount badge as the card writes it (for example "-25%") and the label of the offer (for example "Bons plans"). The Bons plans pages also show low-price products with no reduction: their price before the discount and badge are null. Also returns the page title, its product count and the deals pages found on the site (tabs). Pass next_cursor back as cursor for the next 144; it is null at the end of the list. Outside the sales period, the sales page shows no product and deals is empty.

- Site: spartoo.com
- Address: `reduck/spartoo.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/spartoo.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/spartoo.com/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page, from tabs of an earlier call. Default: chaussures-pas-cher, the Bons plans page of the store menu.
- `cursor` (integer, optional): next_cursor of the previous call with the same tab; 0 for the first 144 products.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The deals pages linked from this page (Bons plans and its sections, the sales). Pass an id as tab.
- `deals` (array, required): Up to 144 products, in the order of the page.
- `title` (string | null, required): The title of the page, as it writes it.
- `total` (integer | null, required): The number of products the page says it holds.
- `next_cursor` (integer | null, required): Pass it as cursor for the next 144 products. Null at the end of the list.

## FAQ

### What does "List Spartoo deals" do?

Lists the products of a deals page of Spartoo France (spartoo.com), 144 at a time: by default the Bons plans entry of the store menu (chaussures-pas-cher), or another deals page by its id from tabs (a section such as chaussures-pas-cher-femme-chaussures, or the sales page soldes and its sections). Each product has its id, link, brand, name, picture, price in euros and the price before the discount that the card strikes out, the discount badge as the card writes it (for example "-25%") and the label of the offer (for example "Bons plans"). The Bons plans pages also show low-price products with no reduction: their price before the discount and badge are null. Also returns the page title, its product count and the deals pages found on the site (tabs). Pass next_cursor back as cursor for the next 144; it is null at the end of the list. Outside the sales period, the sales page shows no product and deals is empty.

### How do I automatically list Spartoo deals on spartoo.com?

Ask an AI agent connected to Reduck to run reduck/spartoo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/spartoo.com/list_deals

### Is there a spartoo.com API to list Spartoo deals?

You do not need one. "List Spartoo deals" drives the real spartoo.com pages in a browser, so it works whether or not spartoo.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, total, next_cursor.

### Do I need to be logged in to spartoo.com?

No. It only uses pages of spartoo.com that are reachable without signing in.

### Does it change anything on spartoo.com, or only read data?

It only reads. It looks things up on spartoo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/spartoo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/spartoo.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/spartoo.com/list_deals
