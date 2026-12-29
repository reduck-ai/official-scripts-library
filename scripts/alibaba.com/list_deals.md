# List Alibaba.com deals

Automatically list Alibaba.com deals on alibaba.com. The products Alibaba.com sells below their regular price now, from its current sale page: the page the home page's top banner opens (a seasonal sale, such as "Get ready for 2027, up to 20% off"), read at each run. Returns the sale's tabs (each with its id and name) and, for one tab, its products: id, name, link, sale price and its text, crossed-out price, discount, minimum order, picture and the page's tags (views, sold). Without tab, the tab the banner opens. Prices are in the currency the page shows for the place (country).

- Site: alibaba.com
- Address: `reduck/alibaba.com/list_deals`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alibaba.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alibaba.com/list_deals
```

## Input

- `tab` (string, optional): A tab of the sale page, by the id that tabs gives. Without it, the tab the home page's banner opens.
- `country` (string, optional): The country to deliver to, as a two-letter code (CA, US), as the site's Deliver to picker sets it. Without it, the country Alibaba.com picks for this browser.

## Output

- `tab` (string | null, required): The id of the tab read.
- `tabs` (array, required)
- `deals` (array, required)
- `sale_url` (string, required): The sale page the home page's banner opens today. It changes at each sale.
- `currency` (string | null, optional): The currency of the prices, read from their symbol (US$ is USD).
- `sale_title` (string | null, optional): The title of the sale page.

## FAQ

### What does "List Alibaba.com deals" do?

The products Alibaba.com sells below their regular price now, from its current sale page: the page the home page's top banner opens (a seasonal sale, such as "Get ready for 2027, up to 20% off"), read at each run. Returns the sale's tabs (each with its id and name) and, for one tab, its products: id, name, link, sale price and its text, crossed-out price, discount, minimum order, picture and the page's tags (views, sold). Without tab, the tab the banner opens. Prices are in the currency the page shows for the place (country).

### How do I automatically list Alibaba.com deals on alibaba.com?

Ask an AI agent connected to Reduck to run reduck/alibaba.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alibaba.com/list_deals

### Is there a alibaba.com API to list Alibaba.com deals?

You do not need one. "List Alibaba.com deals" drives the real alibaba.com pages in a browser, so it works whether or not alibaba.com offers an API for this.

### What information do I need to provide?

Optional: tab, country.

### What does it return?

It returns tab, tabs, deals, currency, sale_url, sale_title.

### Do I need to be logged in to alibaba.com?

No. It only uses pages of alibaba.com that are reachable without signing in.

### Does it change anything on alibaba.com, or only read data?

It only reads. It looks things up on alibaba.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alibaba.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alibaba.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alibaba.com/list_deals
