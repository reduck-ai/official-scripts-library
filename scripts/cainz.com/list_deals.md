# List Cainz deals

Automatically list Cainz deals on cainz.com. List the products on the sale pages of the online shop of Cainz (cainz.com), a Japanese home improvement and household store. Without a tab it reads お値下げ商品, the shop's lasting page of marked-down products. tabs gives the shop's other sale and campaign pages of the moment, and the clearance page of each category, each with an id to pass back as tab. Each deal has its id and URL (Get Cainz product takes both), name, price in yen, sale label, whether the shop marks it as on sale, picture, badges and brand. The shop shows no price before the discount, so list_price is null. A page can also list a product with no sale label: on_sale is then false. Pass next_cursor back as cursor for the next products; it is null at the end. A tab whose page lists no product returns an empty list. Texts are in Japanese.

- Site: cainz.com
- Address: `reduck/cainz.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cainz.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cainz.com/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs, e.g. clearance_t20 or sale_slp. Omit for the marked-down products.
- `limit` (integer, optional): How many products of the page to read at once.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first products.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `total` (integer, optional)
- `tab_name` (string | null, optional)

## FAQ

### What does "List Cainz deals" do?

List the products on the sale pages of the online shop of Cainz (cainz.com), a Japanese home improvement and household store. Without a tab it reads お値下げ商品, the shop's lasting page of marked-down products. tabs gives the shop's other sale and campaign pages of the moment, and the clearance page of each category, each with an id to pass back as tab. Each deal has its id and URL (Get Cainz product takes both), name, price in yen, sale label, whether the shop marks it as on sale, picture, badges and brand. The shop shows no price before the discount, so list_price is null. A page can also list a product with no sale label: on_sale is then false. Pass next_cursor back as cursor for the next products; it is null at the end. A tab whose page lists no product returns an empty list. Texts are in Japanese.

### How do I automatically list Cainz deals on cainz.com?

Ask an AI agent connected to Reduck to run reduck/cainz.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cainz.com/list_deals

### Is there a cainz.com API to list Cainz deals?

You do not need one. "List Cainz deals" drives the real cainz.com pages in a browser, so it works whether or not cainz.com offers an API for this.

### What information do I need to provide?

Optional: tab, limit, cursor.

### What does it return?

It returns tab, url, tabs, deals, total, tab_name, next_cursor.

### Do I need to be logged in to cainz.com?

No. It only uses pages of cainz.com that are reachable without signing in.

### Does it change anything on cainz.com, or only read data?

It only reads. It looks things up on cainz.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cainz.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cainz.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cainz.com/list_deals
