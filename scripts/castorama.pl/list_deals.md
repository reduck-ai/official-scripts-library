# List Castorama.pl deals

Automatically list Castorama.pl deals on castorama.pl. List the products that castorama.pl (Castorama Poland) sells below their earlier price, one page of 48 at a time: each product's id, name, link, price and struck-through list price in złoty, unit price, badge, rating, review count, seller, delivery line and image. Without a tab it reads the clearance zone (Strefa wyprzedaży). The other place is the promotions zone (Strefa promocji), kept to its products with a struck-through price. tabs gives both zones and the sections of the zone read, each with the id to pass as tab. The sections change with the shop's campaigns: one with no reduced product today returns an empty list, and one that no longer exists is refused. Stop paging when has_next_page is false. Pass a product id to Get Castorama.pl product for its stock and delivery.

- Site: castorama.pl
- Address: `reduck/castorama.pl/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/castorama.pl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/castorama.pl/list_deals
```

## Input

- `tab` (string, optional): A deals zone or section, by its id from tabs, for example /strefa-promocji.cat. Leave it out for the clearance zone.
- `page` (integer, optional): Result page, starting at 1. Stop when has_next_page is false.
- `sort` (string | null, optional): A sort value from the sorts of a previous result, for example product.price for ascending price. Leave empty for the site's own order.

## Output

- `tab` (string, required): The id of the zone or section read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required): The currency of the prices: PLN.
- `has_next_page` (boolean, required)
- `sorts` (array, optional)
- `page_size` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Castorama.pl deals" do?

List the products that castorama.pl (Castorama Poland) sells below their earlier price, one page of 48 at a time: each product's id, name, link, price and struck-through list price in złoty, unit price, badge, rating, review count, seller, delivery line and image. Without a tab it reads the clearance zone (Strefa wyprzedaży). The other place is the promotions zone (Strefa promocji), kept to its products with a struck-through price. tabs gives both zones and the sections of the zone read, each with the id to pass as tab. The sections change with the shop's campaigns: one with no reduced product today returns an empty list, and one that no longer exists is refused. Stop paging when has_next_page is false. Pass a product id to Get Castorama.pl product for its stock and delivery.

### How do I automatically list Castorama.pl deals on castorama.pl?

Ask an AI agent connected to Reduck to run reduck/castorama.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/castorama.pl/list_deals

### Is there a castorama.pl API to list Castorama.pl deals?

You do not need one. "List Castorama.pl deals" drives the real castorama.pl pages in a browser, so it works whether or not castorama.pl offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, sorts, currency, page_size, has_next_page, total_results.

### Do I need to be logged in to castorama.pl?

No. It only uses pages of castorama.pl that are reachable without signing in.

### Does it change anything on castorama.pl, or only read data?

It only reads. It looks things up on castorama.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/castorama.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/castorama.pl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/castorama.pl/list_deals
