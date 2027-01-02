# List ADT deals

Automatically list ADT deals on adt.com. List the products that ADT's online shop (ADT Blu) sells now below their regular price: those with a struck-through price, in the shop's order, each with its price, its price before the discount, pictures, rating and the shipping line. tab reads one category of the shop, by its id from tabs; without it, the whole shop is read. The list is empty when nothing is reduced, which is common outside sales. products_checked says how many products were looked at. announcements gives the offers in the bar at the top of the shop, such as a free month of monitoring. The phone-only offers on professionally installed systems are not products of the shop and are not listed.

- Site: adt.com
- Address: `reduck/adt.com/list_deals`
- Updated: 2027-01-02 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adt.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adt.com/list_deals
```

## Input

- `tab` (string, optional): A category of the shop, by its id from tabs (for example cameras). Omit for the whole shop.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `announcements` (array, optional)
- `products_checked` (integer, optional)

## FAQ

### What does "List ADT deals" do?

List the products that ADT's online shop (ADT Blu) sells now below their regular price: those with a struck-through price, in the shop's order, each with its price, its price before the discount, pictures, rating and the shipping line. tab reads one category of the shop, by its id from tabs; without it, the whole shop is read. The list is empty when nothing is reduced, which is common outside sales. products_checked says how many products were looked at. announcements gives the offers in the bar at the top of the shop, such as a free month of monitoring. The phone-only offers on professionally installed systems are not products of the shop and are not listed.

### How do I automatically list ADT deals on adt.com?

Ask an AI agent connected to Reduck to run reduck/adt.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adt.com/list_deals

### Is there a adt.com API to list ADT deals?

You do not need one. "List ADT deals" drives the real adt.com pages in a browser, so it works whether or not adt.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, announcements, products_checked.

### Do I need to be logged in to adt.com?

No. It only uses pages of adt.com that are reachable without signing in.

### Does it change anything on adt.com, or only read data?

It only reads. It looks things up on adt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adt.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adt.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adt.com/list_deals
