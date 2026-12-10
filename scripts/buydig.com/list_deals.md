# List BuyDig deals

Automatically list BuyDig deals on buydig.com. List the products BuyDig.com sells below their regular price on its deals pages (Blowout Deals by default). tab picks another deals page by its id from tabs, the deals pages the site's menu links now. Each deal has its SKU, URL, title, brand, category, picture, price, the struck-through price before the discount and the saving as the site writes it (for example "You Save $250.00 (22%)"). The deals pages change with the site's sales; an unknown tab is refused with the list.

- Site: buydig.com
- Address: `reduck/buydig.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buydig.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buydig.com/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs of an earlier call (for example 1/Blowout-Deals). Omit for the first deals page of the site's menu.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `heading` (string | null, optional): The page's heading as the site writes it.

## FAQ

### What does "List BuyDig deals" do?

List the products BuyDig.com sells below their regular price on its deals pages (Blowout Deals by default). tab picks another deals page by its id from tabs, the deals pages the site's menu links now. Each deal has its SKU, URL, title, brand, category, picture, price, the struck-through price before the discount and the saving as the site writes it (for example "You Save $250.00 (22%)"). The deals pages change with the site's sales; an unknown tab is refused with the list.

### How do I automatically list BuyDig deals on buydig.com?

Ask an AI agent connected to Reduck to run reduck/buydig.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buydig.com/list_deals

### Is there a buydig.com API to list BuyDig deals?

You do not need one. "List BuyDig deals" drives the real buydig.com pages in a browser, so it works whether or not buydig.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, heading.

### Do I need to be logged in to buydig.com?

No. It only uses pages of buydig.com that are reachable without signing in.

### Does it change anything on buydig.com, or only read data?

It only reads. It looks things up on buydig.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buydig.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buydig.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buydig.com/list_deals
