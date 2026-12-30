# List AUTODOC Germany deals

Automatically list AUTODOC Germany deals on autodoc.de. The current deals of autodoc.de (AUTODOC Germany, its "Deals %" page): the promotions it lists, in tabs, and the products of one of them, with price, recommended retail price (rrp) and discount in EUR, the smallest quantity sold, the refundable deposit, pictures, rating and seller. discount and rrp are null on a product the shop shows without a reduction: a promotion can hold a few, and one can hold only gift cards. list_price is null when the shop strikes out no price: it compares with the recommended retail price. Without tab, reads the first promotion. The promotions change often, and the shop names them only in their picture (image): take a tab id from tabs. 20 products a page.

- Site: autodoc.de
- Address: `reduck/autodoc.de/list_deals`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autodoc.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autodoc.de/list_deals
```

## Input

- `tab` (string, optional): The id of a promotion from tabs. Default: the first one.
- `page` (integer, optional)

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `page` (integer, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List AUTODOC Germany deals" do?

The current deals of autodoc.de (AUTODOC Germany, its "Deals %" page): the promotions it lists, in tabs, and the products of one of them, with price, recommended retail price (rrp) and discount in EUR, the smallest quantity sold, the refundable deposit, pictures, rating and seller. discount and rrp are null on a product the shop shows without a reduction: a promotion can hold a few, and one can hold only gift cards. list_price is null when the shop strikes out no price: it compares with the recommended retail price. Without tab, reads the first promotion. The promotions change often, and the shop names them only in their picture (image): take a tab id from tabs. 20 products a page.

### How do I automatically list AUTODOC Germany deals on autodoc.de?

Ask an AI agent connected to Reduck to run reduck/autodoc.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.de/list_deals

### Is there a autodoc.de API to list AUTODOC Germany deals?

You do not need one. "List AUTODOC Germany deals" drives the real autodoc.de pages in a browser, so it works whether or not autodoc.de offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to autodoc.de?

No. It only uses pages of autodoc.de that are reachable without signing in.

### Does it change anything on autodoc.de, or only read data?

It only reads. It looks things up on autodoc.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autodoc.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autodoc.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autodoc.de/list_deals
