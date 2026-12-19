# List AUTODOC France (auto-doc.fr) deals

Automatically list AUTODOC France (auto-doc.fr) deals on auto-doc.fr. List the products on offer at AUTODOC France (auto-doc.fr), from the offers of its "Offres %" page, 20 at a time. The page is made of promotion banners: each one that leads to a list of products is a tab, with its id and its banner picture. Without a tab, the first one is read. Each deal gives its id and URL (which Get AUTODOC France product takes), name, brand, article number, price in euros with VAT, the recommended retail price (PVC) it is compared to and the discount badge, picture, rating on the site's 10-point scale and review count, delivery date line when the page loaded it, condition, seller and specifications. Tabs change with each promotion: read them from tabs, never keep an old id. When the offers page holds no promotion list, deals is empty. When the site refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: auto-doc.fr
- Address: `reduck/auto-doc.fr/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/auto-doc.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/auto-doc.fr/list_deals
```

## Input

- `tab` (string, optional): The id of a tab from tabs (a promotion banner of the offers page). Leave it out for the first one.
- `page` (integer, optional): Page of deals, 20 per page.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `url` (string | null, optional)
- `page` (integer, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List AUTODOC France (auto-doc.fr) deals" do?

List the products on offer at AUTODOC France (auto-doc.fr), from the offers of its "Offres %" page, 20 at a time. The page is made of promotion banners: each one that leads to a list of products is a tab, with its id and its banner picture. Without a tab, the first one is read. Each deal gives its id and URL (which Get AUTODOC France product takes), name, brand, article number, price in euros with VAT, the recommended retail price (PVC) it is compared to and the discount badge, picture, rating on the site's 10-point scale and review count, delivery date line when the page loaded it, condition, seller and specifications. Tabs change with each promotion: read them from tabs, never keep an old id. When the offers page holds no promotion list, deals is empty. When the site refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list AUTODOC France (auto-doc.fr) deals on auto-doc.fr?

Ask an AI agent connected to Reduck to run reduck/auto-doc.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.fr/list_deals

### Is there a auto-doc.fr API to list AUTODOC France (auto-doc.fr) deals?

You do not need one. "List AUTODOC France (auto-doc.fr) deals" drives the real auto-doc.fr pages in a browser, so it works whether or not auto-doc.fr offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, has_next_page.

### Do I need to be logged in to auto-doc.fr?

No. It only uses pages of auto-doc.fr that are reachable without signing in.

### Does it change anything on auto-doc.fr, or only read data?

It only reads. It looks things up on auto-doc.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/auto-doc.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/auto-doc.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/auto-doc.fr/list_deals
