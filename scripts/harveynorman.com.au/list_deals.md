# List Harvey Norman Australia deals

Automatically list Harvey Norman Australia deals on harveynorman.com.au. List the reduced products of Harvey Norman Australia (harveynorman.com.au), 40 at a time, from the sale pages of its menu. Without tab it reads the main Sale page; tabs lists the sale pages of the menu (computers, mobiles, TV and audio, kitchen and laundry, furniture, bedroom, bathroom, their sections such as Laptop Sale, and the sale event of the moment), whose id goes back as tab. Each deal has its id (Get Harvey Norman Australia product takes it), SKU, link, name, price in Australian dollars, the offer label beside the price as the shop writes it (for example "SAVE $335", "54% OFF" or "HOT DEAL"), the badge, the bonus offer, picture, rating and review count. The shop never shows the price before the discount, so list_price is null, and some reduced products have no offer label. A sale page with no product returns an empty list; a tab the shop does not have is refused.

- Site: harveynorman.com.au
- Address: `reduck/harveynorman.com.au/list_deals`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/harveynorman.com.au/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/harveynorman.com.au/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs, e.g. sale/computers-technology/laptop-sale.
- `page` (integer, optional): The page of products, 40 a page.
- `sort` (string, optional): The order of the products, one of the shop's own.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `name` (string | null, optional)

## FAQ

### What does "List Harvey Norman Australia deals" do?

List the reduced products of Harvey Norman Australia (harveynorman.com.au), 40 at a time, from the sale pages of its menu. Without tab it reads the main Sale page; tabs lists the sale pages of the menu (computers, mobiles, TV and audio, kitchen and laundry, furniture, bedroom, bathroom, their sections such as Laptop Sale, and the sale event of the moment), whose id goes back as tab. Each deal has its id (Get Harvey Norman Australia product takes it), SKU, link, name, price in Australian dollars, the offer label beside the price as the shop writes it (for example "SAVE $335", "54% OFF" or "HOT DEAL"), the badge, the bonus offer, picture, rating and review count. The shop never shows the price before the discount, so list_price is null, and some reduced products have no offer label. A sale page with no product returns an empty list; a tab the shop does not have is refused.

### How do I automatically list Harvey Norman Australia deals on harveynorman.com.au?

Ask an AI agent connected to Reduck to run reduck/harveynorman.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harveynorman.com.au/list_deals

### Is there a harveynorman.com.au API to list Harvey Norman Australia deals?

You do not need one. "List Harvey Norman Australia deals" drives the real harveynorman.com.au pages in a browser, so it works whether or not harveynorman.com.au offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, name, page, tabs, deals, total, currency, has_next_page.

### Do I need to be logged in to harveynorman.com.au?

No. It only uses pages of harveynorman.com.au that are reachable without signing in.

### Does it change anything on harveynorman.com.au, or only read data?

It only reads. It looks things up on harveynorman.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/harveynorman.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harveynorman.com.au/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/harveynorman.com.au/list_deals
