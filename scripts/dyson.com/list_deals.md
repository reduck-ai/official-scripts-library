# List Dyson deals (US)

Automatically list Dyson deals (US) on dyson.com. List the products the Dyson US store (dyson.com) sells below their regular price, from its deals page or from one of its other deals pages (hair care, floorcare, air purifiers, upright vacuums, certified refurbished...). For each deal: product code, name, link, picture, price, price before discount, saving, currency, badge, promotion text (for example a promo code), stock line, condition, delivery line, rating, review count, description and the section of the page it is in. tabs lists the deals pages the store links to; pass the id of one as tab to read it. A page gives all its deals at once. A product the page shows at its regular price, for example with a gift or a promo code only, has no price before discount. A deals page Dyson has no campaign for returns an empty list; a tab the store does not have fails with an error that lists those it has. Deals change with Dyson's campaigns.

- Site: dyson.com
- Address: `reduck/dyson.com/list_deals`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dyson.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dyson.com/list_deals
```

## Input

- `tab` (string, optional): A deals page of the store, by its id from tabs, for example floorcare-deals, or outlet for certified refurbished products. Omit for the main deals page.

## Output

- `url` (string, required): The page read: Dyson can send a deals page to another one.
- `tabs` (array, required): The deals pages the store links to.
- `deals` (array, required): The products of the page, in its order.
- `tab` (string | null, optional)

## FAQ

### What does "List Dyson deals (US)" do?

List the products the Dyson US store (dyson.com) sells below their regular price, from its deals page or from one of its other deals pages (hair care, floorcare, air purifiers, upright vacuums, certified refurbished...). For each deal: product code, name, link, picture, price, price before discount, saving, currency, badge, promotion text (for example a promo code), stock line, condition, delivery line, rating, review count, description and the section of the page it is in. tabs lists the deals pages the store links to; pass the id of one as tab to read it. A page gives all its deals at once. A product the page shows at its regular price, for example with a gift or a promo code only, has no price before discount. A deals page Dyson has no campaign for returns an empty list; a tab the store does not have fails with an error that lists those it has. Deals change with Dyson's campaigns.

### How do I automatically list Dyson deals (US) on dyson.com?

Ask an AI agent connected to Reduck to run reduck/dyson.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dyson.com/list_deals

### Is there a dyson.com API to list Dyson deals (US)?

You do not need one. "List Dyson deals (US)" drives the real dyson.com pages in a browser, so it works whether or not dyson.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to dyson.com?

No. It only uses pages of dyson.com that are reachable without signing in.

### Does it change anything on dyson.com, or only read data?

It only reads. It looks things up on dyson.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dyson.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dyson.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dyson.com/list_deals
