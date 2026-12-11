# List LG US deals

Automatically list LG US deals on lg.com. List the products of a promotion page of the LG US store (lg.com/us/promotions), with each product's model, title, URL, image, price, price before the discount and the discount the card shows (for example "$200 OFF"), the labels of its card (for example "Top Deal", "48 HR Flash Sale"), the promotions it belongs to, rating, review count and stock. Returns the promotions the store runs now in tabs; pass a tab id to read that promotion, or omit it to read the first promotion of the store's promotions page. Products sold at their regular price on a promotion page are returned with list_price null. A promotion that shows no product grid (an offer page) returns deals empty with a reason.

- Site: lg.com
- Address: `reduck/lg.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lg.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lg.com/list_deals
```

## Input

- `tab` (string, optional): A promotion by its id from tabs of an earlier call (for example top-appliance-deals). Omit to read the first promotion of the store's promotions page.

## Output

- `tab` (string, required): Id of the promotion read.
- `url` (string, required)
- `tabs` (array, required): The promotions the store runs now, in the order of its promotions page.
- `deals` (array, required)
- `reason` (string | null, optional): Why deals is empty, when it is.
- `tab_label` (string | null, optional): The name the promotion page gives its product list.
- `total_results` (integer | null, optional): Number of products the promotion lists.

## FAQ

### What does "List LG US deals" do?

List the products of a promotion page of the LG US store (lg.com/us/promotions), with each product's model, title, URL, image, price, price before the discount and the discount the card shows (for example "$200 OFF"), the labels of its card (for example "Top Deal", "48 HR Flash Sale"), the promotions it belongs to, rating, review count and stock. Returns the promotions the store runs now in tabs; pass a tab id to read that promotion, or omit it to read the first promotion of the store's promotions page. Products sold at their regular price on a promotion page are returned with list_price null. A promotion that shows no product grid (an offer page) returns deals empty with a reason.

### How do I automatically list LG US deals on lg.com?

Ask an AI agent connected to Reduck to run reduck/lg.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lg.com/list_deals

### Is there a lg.com API to list LG US deals?

You do not need one. "List LG US deals" drives the real lg.com pages in a browser, so it works whether or not lg.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, reason, tab_label, total_results.

### Do I need to be logged in to lg.com?

No. It only uses pages of lg.com that are reachable without signing in.

### Does it change anything on lg.com, or only read data?

It only reads. It looks things up on lg.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lg.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lg.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lg.com/list_deals
