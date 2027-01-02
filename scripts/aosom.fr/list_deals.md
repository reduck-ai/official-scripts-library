# List Aosom France deals

Automatically list Aosom France deals on aosom.fr. List the products that Aosom France (aosom.fr: furniture, garden, sport, toys, pets) sells below their regular price, 30 at a time, in the shop's order. Without tab, it reads the first long list of the shop's clearance page (Déstockage). tabs gives every list of the page that was read (by price or by department), then the flash sale and the other event pages that the shop's offers page links to now: pass the id of one as tab to read it. Each deal has its id and link (Get Aosom France product takes either), name, reference, brand, price in euros, the price before the discount, the promotion in price with its end, the promotion still to claim with its condition (coupon, never taken off price), picture and rating. Products with neither a lower price nor a promotion are left out, so a page can hold fewer deals than products_read, or none. Pass next_cursor back as cursor, with the same tab, for the next products; it is null on the last page. The events change with the seasons, and a tab that the shop no longer has is refused with cause not_found. Cards show no stock line, delivery, condition or number of reviews: those are null. Texts are in French.

- Site: aosom.fr
- Address: `reduck/aosom.fr/list_deals`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aosom.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aosom.fr/list_deals
```

## Input

- `tab` (string, optional): A list of deals, by its id from tabs. Without it, the first long list of the clearance page.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `products_read` (integer, required): How many products this page of the list holds, deals or not.
- `total_products` (integer | null, required)

## FAQ

### What does "List Aosom France deals" do?

List the products that Aosom France (aosom.fr: furniture, garden, sport, toys, pets) sells below their regular price, 30 at a time, in the shop's order. Without tab, it reads the first long list of the shop's clearance page (Déstockage). tabs gives every list of the page that was read (by price or by department), then the flash sale and the other event pages that the shop's offers page links to now: pass the id of one as tab to read it. Each deal has its id and link (Get Aosom France product takes either), name, reference, brand, price in euros, the price before the discount, the promotion in price with its end, the promotion still to claim with its condition (coupon, never taken off price), picture and rating. Products with neither a lower price nor a promotion are left out, so a page can hold fewer deals than products_read, or none. Pass next_cursor back as cursor, with the same tab, for the next products; it is null on the last page. The events change with the seasons, and a tab that the shop no longer has is refused with cause not_found. Cards show no stock line, delivery, condition or number of reviews: those are null. Texts are in French.

### How do I automatically list Aosom France deals on aosom.fr?

Ask an AI agent connected to Reduck to run reduck/aosom.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aosom.fr/list_deals

### Is there a aosom.fr API to list Aosom France deals?

You do not need one. "List Aosom France deals" drives the real aosom.fr pages in a browser, so it works whether or not aosom.fr offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, products_read, total_products.

### Do I need to be logged in to aosom.fr?

No. It only uses pages of aosom.fr that are reachable without signing in.

### Does it change anything on aosom.fr, or only read data?

It only reads. It looks things up on aosom.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aosom.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aosom.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aosom.fr/list_deals
