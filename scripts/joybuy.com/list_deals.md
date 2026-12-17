# List Joybuy deals

Automatically list Joybuy deals on joybuy.com. List the products on a deals page of a Joybuy store (Joybuy UK joybuy.co.uk, Joybuy Germany joybuy.de or Joybuy France joybuy.fr), one page at a time: lightning offers, the outlet, or everyday low prices. Each deal has its product id, link, name, brand, picture, price and the struck-through reference price with its label when the card shows one, discount, member price, rating, sales count, stock, deal labels (for example "Lightning Deal"), badges and delivery and seller labels. price is the price the card shows first. It can be the price of a welcome offer, for new customers in the store's app: price_app then gives it too, and is null on the other cards. Also returns, in tabs, the deals pages the opened page links to, and the categories the page offers, whose id narrows the page to one category. Texts are in the store's language and prices in its currency (GBP or EUR). has_next_page says whether a next page exists. A card can show a deal label without a struck-through price: list_price is then null. A store that does not offer the asked deals page (joybuy.de has no everyday low prices page) is refused with an error that says so.

- Site: joybuy.com
- Address: `reduck/joybuy.com/list_deals`
- Updated: 2026-12-16 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joybuy.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joybuy.com/list_deals
```

## Input

- `tab` (string, optional): The deals page to read, by its id from tabs: lightning-offers (lightning offers), outlets (outlet), everyday-low-prices (everyday low prices).
- `page` (integer, optional): Page number, from 1.
- `store` (string, optional): The Joybuy store: joybuy.co.uk (UK, GBP), joybuy.de (Germany, EUR) or joybuy.fr (France, EUR).
- `category` (string, optional): A category id from categories of an earlier call on the same store and tab. Omit for every category.
- `page_size` (integer, optional): Products per page, as the page asks for them (20 by default).

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `store` (string, required)
- `categories` (array, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `title` (string | null, optional): The page's title, as the store writes it.
- `currency` (string | null, optional): Currency code of the prices (GBP, EUR).
- `description` (string | null, optional)

## FAQ

### What does "List Joybuy deals" do?

List the products on a deals page of a Joybuy store (Joybuy UK joybuy.co.uk, Joybuy Germany joybuy.de or Joybuy France joybuy.fr), one page at a time: lightning offers, the outlet, or everyday low prices. Each deal has its product id, link, name, brand, picture, price and the struck-through reference price with its label when the card shows one, discount, member price, rating, sales count, stock, deal labels (for example "Lightning Deal"), badges and delivery and seller labels. price is the price the card shows first. It can be the price of a welcome offer, for new customers in the store's app: price_app then gives it too, and is null on the other cards. Also returns, in tabs, the deals pages the opened page links to, and the categories the page offers, whose id narrows the page to one category. Texts are in the store's language and prices in its currency (GBP or EUR). has_next_page says whether a next page exists. A card can show a deal label without a struck-through price: list_price is then null. A store that does not offer the asked deals page (joybuy.de has no everyday low prices page) is refused with an error that says so.

### How do I automatically list Joybuy deals on joybuy.com?

Ask an AI agent connected to Reduck to run reduck/joybuy.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.com/list_deals

### Is there a joybuy.com API to list Joybuy deals?

You do not need one. "List Joybuy deals" drives the real joybuy.com pages in a browser, so it works whether or not joybuy.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, store, category, page_size.

### What does it return?

It returns tab, url, page, tabs, deals, store, title, currency, categories, description, has_next_page.

### Do I need to be logged in to joybuy.com?

No. It only uses pages of joybuy.com that are reachable without signing in.

### Does it change anything on joybuy.com, or only read data?

It only reads. It looks things up on joybuy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joybuy.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joybuy.com/list_deals
