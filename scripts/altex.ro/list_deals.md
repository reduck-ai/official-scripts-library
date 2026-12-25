# List Altex Romania deals

Automatically list Altex Romania deals on altex.ro. List the products of altex.ro's promotions page (Promotii), one section at a time, 60 a page in the page's order: each product's code, link, name, price in lei, price before the discount with its badge, picture, stock line, rating, review count, seller and labels. tabs lists the page's sections with their ids; pass one as tab, or leave it out for the first section the page opens on. Pass next_cursor back as cursor for the next page. The page also shows a few products whose offer is a voucher instead of a lower price: their list_price is null and labels names the voucher (Voucher 100 Lei). The cards show no delivery line: Get Altex Romania product gives it. A section the page does not have is refused, with the sections it has.

- Site: altex.ro
- Address: `reduck/altex.ro/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/altex.ro/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/altex.ro/list_deals
```

## Input

- `tab` (string, optional): A section of the promotions page, by its id from tabs, for example gaming-jocuri. Leave it out for the section the page opens on.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required): The number of products in the section.
- `next_cursor` (integer | null, required): Null on the last page.

## FAQ

### What does "List Altex Romania deals" do?

List the products of altex.ro's promotions page (Promotii), one section at a time, 60 a page in the page's order: each product's code, link, name, price in lei, price before the discount with its badge, picture, stock line, rating, review count, seller and labels. tabs lists the page's sections with their ids; pass one as tab, or leave it out for the first section the page opens on. Pass next_cursor back as cursor for the next page. The page also shows a few products whose offer is a voucher instead of a lower price: their list_price is null and labels names the voucher (Voucher 100 Lei). The cards show no delivery line: Get Altex Romania product gives it. A section the page does not have is refused, with the sections it has.

### How do I automatically list Altex Romania deals on altex.ro?

Ask an AI agent connected to Reduck to run reduck/altex.ro/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/altex.ro/list_deals

### Is there a altex.ro API to list Altex Romania deals?

You do not need one. "List Altex Romania deals" drives the real altex.ro pages in a browser, so it works whether or not altex.ro offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, total, next_cursor.

### Do I need to be logged in to altex.ro?

No. It only uses pages of altex.ro that are reachable without signing in.

### Does it change anything on altex.ro, or only read data?

It only reads. It looks things up on altex.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/altex.ro/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/altex.ro/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/altex.ro/list_deals
