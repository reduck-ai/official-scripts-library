# List AUTODOC Portugal (auto-doc.pt) deals

Automatically list AUTODOC Portugal (auto-doc.pt) deals on auto-doc.pt. List the products on offer at AUTODOC Portugal (auto-doc.pt), from the promotions of its offers page ("Ofertas %"), 20 at a time. The page is made of promotion banners: each one that leads to a list of products is a tab, with its id and its banner picture. Without a tab, the first one is read. Each deal gives its id and URL (which Get AUTODOC Portugal product takes), name, brand, article number, price in euros with VAT and its unit, the recommended retail price (PVPR) it is compared to and the discount badge, picture, rating on a 10-point scale and review count, condition, seller and specifications. The deals are the products of the promotion as the site lists them: for some, such as those of marketplace sellers, it shows no recommended price, and list_price and discount are then null. The shop gives no delivery date for Portugal: delivery is null. Tabs change with each promotion: read them from tabs, never keep an old id. When the offers page holds no promotion list, tabs and deals are empty.

- Site: auto-doc.pt
- Address: `reduck/auto-doc.pt/list_deals`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/auto-doc.pt/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/auto-doc.pt/list_deals
```

## Input

- `tab` (string, optional): The id of a tab from tabs (a promotion banner of the offers page). Leave it out for the first one.
- `page` (integer, optional): Page of the promotion, 20 products per page.

## Output

- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `tab` (string | null, optional)
- `url` (string | null, optional)

## FAQ

### What does "List AUTODOC Portugal (auto-doc.pt) deals" do?

List the products on offer at AUTODOC Portugal (auto-doc.pt), from the promotions of its offers page ("Ofertas %"), 20 at a time. The page is made of promotion banners: each one that leads to a list of products is a tab, with its id and its banner picture. Without a tab, the first one is read. Each deal gives its id and URL (which Get AUTODOC Portugal product takes), name, brand, article number, price in euros with VAT and its unit, the recommended retail price (PVPR) it is compared to and the discount badge, picture, rating on a 10-point scale and review count, condition, seller and specifications. The deals are the products of the promotion as the site lists them: for some, such as those of marketplace sellers, it shows no recommended price, and list_price and discount are then null. The shop gives no delivery date for Portugal: delivery is null. Tabs change with each promotion: read them from tabs, never keep an old id. When the offers page holds no promotion list, tabs and deals are empty.

### How do I automatically list AUTODOC Portugal (auto-doc.pt) deals on auto-doc.pt?

Ask an AI agent connected to Reduck to run reduck/auto-doc.pt/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.pt/list_deals

### Is there a auto-doc.pt API to list AUTODOC Portugal (auto-doc.pt) deals?

You do not need one. "List AUTODOC Portugal (auto-doc.pt) deals" drives the real auto-doc.pt pages in a browser, so it works whether or not auto-doc.pt offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, has_next_page.

### Do I need to be logged in to auto-doc.pt?

No. It only uses pages of auto-doc.pt that are reachable without signing in.

### Does it change anything on auto-doc.pt, or only read data?

It only reads. It looks things up on auto-doc.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/auto-doc.pt/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.pt/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/auto-doc.pt/list_deals
