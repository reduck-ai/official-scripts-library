# List Eneba deals

Automatically list Eneba deals on eneba.com. List the products on the sale and promotion pages of Eneba, a marketplace of game keys, gift cards and other digital goods: name, URL, price, the price before the discount, the discount label, picture, activation region, platform, type and cashback. A product that the page lists without an earlier price has a null list_price: it is promoted, not marked as reduced. tabs lists the sale and promotion pages of the store's menu, which change with its events; pass the id of one as tab to read that page. Without tab, the current sale is read, else the first promotion page. sale gives the title, the terms with the discount code, and the seconds left of a sale. country picks the store's region, which changes the pages and products; currency is separate, and both default to what the store gives the browser. Cards show no delivery line, rating or condition.

- Site: eneba.com
- Address: `reduck/eneba.com/list_deals`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/eneba.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/eneba.com/list_deals
```

## Input

- `tab` (string, optional): A sale or promotion page, by its id from tabs, for example promo/cheap-games.
- `country` (string, optional): Country code (MX) of the store region to browse, from the 54 countries of the store's settings. Any other is refused.
- `currency` (string, optional): Currency code (MXN) to show prices in, from the store's settings.

## Output

- `tab` (string, required)
- `url` (string, required)
- `sale` (object | null, required): What the page of a sale says about it. Null on a promotion page.
- `tabs` (array, required)
- `deals` (array, required): The products of the page, in its order. One whose card shows no earlier price has a null list_price and discount_label.
- `currency` (string, required)

## FAQ

### What does "List Eneba deals" do?

List the products on the sale and promotion pages of Eneba, a marketplace of game keys, gift cards and other digital goods: name, URL, price, the price before the discount, the discount label, picture, activation region, platform, type and cashback. A product that the page lists without an earlier price has a null list_price: it is promoted, not marked as reduced. tabs lists the sale and promotion pages of the store's menu, which change with its events; pass the id of one as tab to read that page. Without tab, the current sale is read, else the first promotion page. sale gives the title, the terms with the discount code, and the seconds left of a sale. country picks the store's region, which changes the pages and products; currency is separate, and both default to what the store gives the browser. Cards show no delivery line, rating or condition.

### How do I automatically list Eneba deals on eneba.com?

Ask an AI agent connected to Reduck to run reduck/eneba.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eneba.com/list_deals

### Is there a eneba.com API to list Eneba deals?

You do not need one. "List Eneba deals" drives the real eneba.com pages in a browser, so it works whether or not eneba.com offers an API for this.

### What information do I need to provide?

Optional: tab, country, currency.

### What does it return?

It returns tab, url, sale, tabs, deals, currency.

### Do I need to be logged in to eneba.com?

No. It only uses pages of eneba.com that are reachable without signing in.

### Does it change anything on eneba.com, or only read data?

It only reads. It looks things up on eneba.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/eneba.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/eneba.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/eneba.com/list_deals
