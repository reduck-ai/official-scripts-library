# List BigBadToyStore deals

Automatically list BigBadToyStore deals on bigbadtoystore.com. List the products BigBadToyStore sells on sale, from its Sale Items page. Without tab, reads all sale items, biggest discount first; tabs lists the sections of the sale page (Products 80%-90% Off!, Transformers Deals!, ...) each with an id to pass back as tab to read that section only. Each deal has url (for get-product), name, maker, price in US dollars, its status (IN STOCK, PRE-ORDER), whether the card shows ON SALE and its discount (SAVE 85%), and its picture. Cards strike no price, so list_price is null: get-product gives it. One page of up to 100 deals; page and has_next_page page through.

- Site: bigbadtoystore.com
- Address: `reduck/bigbadtoystore.com/list_deals`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bigbadtoystore.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bigbadtoystore.com/list_deals
```

## Input

- `tab` (string, optional): The id of a section from tabs. Leave it out for all sale items.
- `page` (integer, optional): Result page.

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `tab` (string | null, optional)
- `empty_message` (string | null, optional)

## FAQ

### What does "List BigBadToyStore deals" do?

List the products BigBadToyStore sells on sale, from its Sale Items page. Without tab, reads all sale items, biggest discount first; tabs lists the sections of the sale page (Products 80%-90% Off!, Transformers Deals!, ...) each with an id to pass back as tab to read that section only. Each deal has url (for get-product), name, maker, price in US dollars, its status (IN STOCK, PRE-ORDER), whether the card shows ON SALE and its discount (SAVE 85%), and its picture. Cards strike no price, so list_price is null: get-product gives it. One page of up to 100 deals; page and has_next_page page through.

### How do I automatically list BigBadToyStore deals on bigbadtoystore.com?

Ask an AI agent connected to Reduck to run reduck/bigbadtoystore.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bigbadtoystore.com/list_deals

### Is there a bigbadtoystore.com API to list BigBadToyStore deals?

You do not need one. "List BigBadToyStore deals" drives the real bigbadtoystore.com pages in a browser, so it works whether or not bigbadtoystore.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, empty_message, has_next_page.

### Do I need to be logged in to bigbadtoystore.com?

No. It only uses pages of bigbadtoystore.com that are reachable without signing in.

### Does it change anything on bigbadtoystore.com, or only read data?

It only reads. It looks things up on bigbadtoystore.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bigbadtoystore.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bigbadtoystore.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bigbadtoystore.com/list_deals
