# List Baldai1.lt deals

Automatically list Baldai1.lt deals on baldai1.lt. List the products of the outlet of Baldai1.lt, a Lithuanian furniture shop: a limited stock at reduced prices, some with damaged packaging or a small defect that their name states. One page of up to 48 at a time, in Lithuanian or English, for the whole outlet or for one of its rooms given in tabs. Each deal has its product_id, link, name, reduced price, picture, delivery time, rating, review count, badges and dimensions. The shop does not say the price before the reduction: list_price is null unless a card shows one. Pass next_cursor back as cursor for the next page; it is null on the last one. Prices are in euros and delivery in Lithuania is free.

- Site: baldai1.lt
- Address: `reduck/baldai1.lt/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/baldai1.lt/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/baldai1.lt/list_deals
```

## Input

- `tab` (string, optional): The outlet or one of its rooms, by its id from tabs of an earlier call. Omit for the whole outlet.
- `sort` (string, optional): Sort order. Omit for the site's own order, its recommended products first.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.
- `language` (string, optional): Language of the site: lt (Lithuanian) or en (English).

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The outlet and its rooms.
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `title` (string, optional): The heading of the page.
- `total_results` (integer | null, optional)

## FAQ

### What does "List Baldai1.lt deals" do?

List the products of the outlet of Baldai1.lt, a Lithuanian furniture shop: a limited stock at reduced prices, some with damaged packaging or a small defect that their name states. One page of up to 48 at a time, in Lithuanian or English, for the whole outlet or for one of its rooms given in tabs. Each deal has its product_id, link, name, reduced price, picture, delivery time, rating, review count, badges and dimensions. The shop does not say the price before the reduction: list_price is null unless a card shows one. Pass next_cursor back as cursor for the next page; it is null on the last one. Prices are in euros and delivery in Lithuania is free.

### How do I automatically list Baldai1.lt deals on baldai1.lt?

Ask an AI agent connected to Reduck to run reduck/baldai1.lt/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/baldai1.lt/list_deals

### Is there a baldai1.lt API to list Baldai1.lt deals?

You do not need one. "List Baldai1.lt deals" drives the real baldai1.lt pages in a browser, so it works whether or not baldai1.lt offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, language.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to baldai1.lt?

No. It only uses pages of baldai1.lt that are reachable without signing in.

### Does it change anything on baldai1.lt, or only read data?

It only reads. It looks things up on baldai1.lt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/baldai1.lt/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/baldai1.lt/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/baldai1.lt/list_deals
