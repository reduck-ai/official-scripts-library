# List System76 specials

Automatically list System76 specials on system76.com. List the deals of the System76 US store's Specials page: the current promotion as the page states it (for example a sitewide cart discount and its end date), the banner, the sections of the page as tabs, the category tiles, and each product the page offers with its id, title, link, picture, USD price, price before discount when the card strikes one, the labels on its card (for example "Free Shipping") and its section. When the store runs a cart-wide promotion and no product shows a reduced price, deals lists the products of the page with list_price null, and the promotion says how the discount applies.

- Site: system76.com
- Address: `reduck/system76.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/system76.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/system76.com/list_deals
```

## Input

It takes no input.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required): The product sections of the page.
- `deals` (array, required)
- `banner` (string | null, required): The announcement bar at the top of the store, as it reads.
- `categories` (array, required): The category tiles of the page (for example Laptops), with the link they open.
- `promotions` (array, required): The promotion blocks of the page: their heading and text as the page writes them.

## FAQ

### What does "List System76 specials" do?

List the deals of the System76 US store's Specials page: the current promotion as the page states it (for example a sitewide cart discount and its end date), the banner, the sections of the page as tabs, the category tiles, and each product the page offers with its id, title, link, picture, USD price, price before discount when the card strikes one, the labels on its card (for example "Free Shipping") and its section. When the store runs a cart-wide promotion and no product shows a reduced price, deals lists the products of the page with list_price null, and the promotion says how the discount applies.

### How do I automatically list System76 specials on system76.com?

Ask an AI agent connected to Reduck to run reduck/system76.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/system76.com/list_deals

### Is there a system76.com API to list System76 specials?

You do not need one. "List System76 specials" drives the real system76.com pages in a browser, so it works whether or not system76.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns tab, url, tabs, deals, banner, categories, promotions.

### Do I need to be logged in to system76.com?

No. It only uses pages of system76.com that are reachable without signing in.

### Does it change anything on system76.com, or only read data?

It only reads. It looks things up on system76.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/system76.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/system76.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/system76.com/list_deals
