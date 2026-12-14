# List Shure USA deals

Automatically list Shure USA deals on shure.com. List the products on the Special Offers page of the Shure US store (shure.com/en-US). Each product has its SKU, title, subheading, URL, image, price, the price before discount when the card shows one, the saving label of the card (for example "Save $120"), the rating and the number of ratings, and the sections of the page it is in (for example "Last Chance", "Bundles"). Without tab it reads every section of the page. Pass tab with an id from tabs to read one section only.

- Site: shure.com
- Address: `reduck/shure.com/list_deals`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shure.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shure.com/list_deals
```

## Input

- `tab` (string, optional): The id of a section of the Special Offers page, from tabs of an earlier call (for example bundles). Omit it to read every section.

## Output

- `url` (string, required): The page read.
- `tabs` (array, required): The sections of the Special Offers page that hold products.
- `deals` (array, required): The products of the Special Offers page, once each, in page order.

## FAQ

### What does "List Shure USA deals" do?

List the products on the Special Offers page of the Shure US store (shure.com/en-US). Each product has its SKU, title, subheading, URL, image, price, the price before discount when the card shows one, the saving label of the card (for example "Save $120"), the rating and the number of ratings, and the sections of the page it is in (for example "Last Chance", "Bundles"). Without tab it reads every section of the page. Pass tab with an id from tabs to read one section only.

### How do I automatically list Shure USA deals on shure.com?

Ask an AI agent connected to Reduck to run reduck/shure.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shure.com/list_deals

### Is there a shure.com API to list Shure USA deals?

You do not need one. "List Shure USA deals" drives the real shure.com pages in a browser, so it works whether or not shure.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns url, tabs, deals.

### Do I need to be logged in to shure.com?

No. It only uses pages of shure.com that are reachable without signing in.

### Does it change anything on shure.com, or only read data?

It only reads. It looks things up on shure.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shure.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shure.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shure.com/list_deals
