# List Uber Eats UK offers

Automatically list Uber Eats UK offers on ubereats.com. List the stores on the Offers page of Uber Eats UK for a delivery address, by section (Daily offers, All stores): each store's name, link, picture, offer badges as Uber Eats writes them ("Buy 1, get 1", "£5 off £20+", "Free item on £20+"), delivery time, delivery fee, rating and rating count. Offers apply to a store's order or to some of its items, so a store has no price and no price before discount here; Get Uber Eats UK store and menu gives the item prices. Returns the sections as tabs; pass a tab id to read one section only. Fails with cause "blocked" when Uber Eats refuses the browser.

- Site: ubereats.com
- Address: `reduck/ubereats.com/list_deals`
- Updated: 2026-12-17 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ubereats.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ubereats.com/list_deals
```

## Input

- `tab` (string, optional): A section of the Offers page, by its id from tabs (for example all-stores). Omit for every section.
- `address` (string, optional): The UK delivery address or postcode the offers are for.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `url` (string, optional)
- `address` (string | null, optional)

## FAQ

### What does "List Uber Eats UK offers" do?

List the stores on the Offers page of Uber Eats UK for a delivery address, by section (Daily offers, All stores): each store's name, link, picture, offer badges as Uber Eats writes them ("Buy 1, get 1", "£5 off £20+", "Free item on £20+"), delivery time, delivery fee, rating and rating count. Offers apply to a store's order or to some of its items, so a store has no price and no price before discount here; Get Uber Eats UK store and menu gives the item prices. Returns the sections as tabs; pass a tab id to read one section only. Fails with cause "blocked" when Uber Eats refuses the browser.

### How do I automatically list Uber Eats UK offers on ubereats.com?

Ask an AI agent connected to Reduck to run reduck/ubereats.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ubereats.com/list_deals

### Is there a ubereats.com API to list Uber Eats UK offers?

You do not need one. "List Uber Eats UK offers" drives the real ubereats.com pages in a browser, so it works whether or not ubereats.com offers an API for this.

### What information do I need to provide?

Optional: tab, address.

### What does it return?

It returns tab, url, tabs, deals, address.

### Do I need to be logged in to ubereats.com?

No. It only uses pages of ubereats.com that are reachable without signing in.

### Does it change anything on ubereats.com, or only read data?

It only reads. It looks things up on ubereats.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ubereats.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ubereats.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ubereats.com/list_deals
