# List Comfrt deals

Automatically list Comfrt deals on comfrt.com. List the products of a deals page of Comfrt (comfrt.com), such as its current sale, Clearance or Never Too Much. Returns every product of the page at once: name, link (which Get Comfrt product takes), price, the struck-through "Comp. Value" price, picture, color and colors, plus the offer the page's banner states (promotion), for example an extra discount applied in the cart. coupon repeats that offer on the products it covers when the page marks them. tabs lists the deals pages the shop's menu links now: pass one id back as tab to read that page. Without tab, it reads the first one. The deals pages change with the shop's sales; a tab the menu does not link is refused. country shows the prices for another country; the shop then may strike no price, and list_price is null. A deals page with no product returns an empty list.

- Site: comfrt.com
- Address: `reduck/comfrt.com/list_deals`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/comfrt.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/comfrt.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example clearance). Omit to read the first one.
- `country` (string, optional): The country code (CA, GB, NL) of the shopper, from the shop's Region picker: prices are those of that country, in its currency.

## Output

- `tab` (string | null, required): The id of the deals page read. Null when the menu links none.
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, optional)
- `country` (string, optional)
- `currency` (string, optional): ISO 4217 code of every price.
- `promotion` (string | null, optional): The offer the banner of the page states, with its conditions.
- `announcements` (array, optional): The lines of the bar at the top of the page.
- `total_results` (integer | null, optional): The number of products the page says it has. It can count a few that the page does not draw.

## FAQ

### What does "List Comfrt deals" do?

List the products of a deals page of Comfrt (comfrt.com), such as its current sale, Clearance or Never Too Much. Returns every product of the page at once: name, link (which Get Comfrt product takes), price, the struck-through "Comp. Value" price, picture, color and colors, plus the offer the page's banner states (promotion), for example an extra discount applied in the cart. coupon repeats that offer on the products it covers when the page marks them. tabs lists the deals pages the shop's menu links now: pass one id back as tab to read that page. Without tab, it reads the first one. The deals pages change with the shop's sales; a tab the menu does not link is refused. country shows the prices for another country; the shop then may strike no price, and list_price is null. A deals page with no product returns an empty list.

### How do I automatically list Comfrt deals on comfrt.com?

Ask an AI agent connected to Reduck to run reduck/comfrt.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/comfrt.com/list_deals

### Is there a comfrt.com API to list Comfrt deals?

You do not need one. "List Comfrt deals" drives the real comfrt.com pages in a browser, so it works whether or not comfrt.com offers an API for this.

### What information do I need to provide?

Optional: tab, country.

### What does it return?

It returns tab, url, tabs, deals, title, country, currency, promotion, announcements, total_results.

### Do I need to be logged in to comfrt.com?

No. It only uses pages of comfrt.com that are reachable without signing in.

### Does it change anything on comfrt.com, or only read data?

It only reads. It looks things up on comfrt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/comfrt.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/comfrt.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/comfrt.com/list_deals
