# List Banana Republic deals

Automatically list Banana Republic deals on bananarepublic.gap.com. List the products on sale at the Banana Republic US store (bananarepublic.gap.com): the first page (up to 30 products) of a Sale section of the site menu, as the page lists them. Each deal has its product id and color id, link, name, color, sale price and list_price (the crossed-out price before the discount) in US dollars, the coupon (what to do to pay less than price, such as "Extra 20% off applied at checkout"), percent off, rating, review count, stock status, pictures, and the offer lines and badges shown on the card. price never includes the coupon. Also returns the Sale sections of the menu in tabs (women, petites, men, home and the current multi-buy offers), each with its name and id, and the number of results and pages of the section: pass an id as tab to read that section. Without tab, it reads the women's Sale section. In a multi-buy section, a product can be at its regular price: list_price is then null and coupon says what to buy. A section with no product today returns an empty list. Pass a productId or url to Get Banana Republic product to see the sizes.

- Site: bananarepublic.gap.com
- Address: `reduck/bananarepublic.gap.com/list_deals`
- Updated: 2026-12-28 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bananarepublic.gap.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bananarepublic.gap.com/list_deals
```

## Input

- `tab` (string, optional): Id of a Sale section, from tabs of an earlier run, for example 26219 for men. Default: the women's Sale section.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array | null, required): The Sale sections of the site menu. Null when the page did not draw its menu.
- `deals` (array, required)
- `name` (string | null, optional)
- `currency` (string, optional): The currency of the prices: USD.
- `totalPages` (integer | null, optional)
- `totalResults` (integer | null, optional)

## FAQ

### What does "List Banana Republic deals" do?

List the products on sale at the Banana Republic US store (bananarepublic.gap.com): the first page (up to 30 products) of a Sale section of the site menu, as the page lists them. Each deal has its product id and color id, link, name, color, sale price and list_price (the crossed-out price before the discount) in US dollars, the coupon (what to do to pay less than price, such as "Extra 20% off applied at checkout"), percent off, rating, review count, stock status, pictures, and the offer lines and badges shown on the card. price never includes the coupon. Also returns the Sale sections of the menu in tabs (women, petites, men, home and the current multi-buy offers), each with its name and id, and the number of results and pages of the section: pass an id as tab to read that section. Without tab, it reads the women's Sale section. In a multi-buy section, a product can be at its regular price: list_price is then null and coupon says what to buy. A section with no product today returns an empty list. Pass a productId or url to Get Banana Republic product to see the sizes.

### How do I automatically list Banana Republic deals on bananarepublic.gap.com?

Ask an AI agent connected to Reduck to run reduck/bananarepublic.gap.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bananarepublic.gap.com/list_deals

### Is there a bananarepublic.gap.com API to list Banana Republic deals?

You do not need one. "List Banana Republic deals" drives the real bananarepublic.gap.com pages in a browser, so it works whether or not bananarepublic.gap.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, name, tabs, deals, currency, totalPages, totalResults.

### Do I need to be logged in to bananarepublic.gap.com?

No. It only uses pages of bananarepublic.gap.com that are reachable without signing in.

### Does it change anything on bananarepublic.gap.com, or only read data?

It only reads. It looks things up on bananarepublic.gap.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bananarepublic.gap.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bananarepublic.gap.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bananarepublic.gap.com/list_deals
