# List Bixoto deals

Automatically list Bixoto deals on bixoto.com. Lists the reduced products of one of Bixoto's stores (bixoto.com/es: home, brico, electro, office, beauty and the others), the ones its page shows with a recommended price struck through beside the price, with both prices, picture, delivery estimate and badges. Bixoto has no deals page of its own, so each store is a tab: pass a tab id from `tabs` to read that store; without it, the home store is read. Prices are in euros, VAT included.

- Site: bixoto.com
- Address: `reduck/bixoto.com/list_deals`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bixoto.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bixoto.com/list_deals
```

## Input

- `tab` (string, optional): The id of a store, from the `tabs` this script returns (home, brico, electro, office, beauty, fashion, pets, games…).

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `url` (string, optional)
- `currency` (string, optional)
- `products_on_page` (integer, optional)

## FAQ

### What does "List Bixoto deals" do?

Lists the reduced products of one of Bixoto's stores (bixoto.com/es: home, brico, electro, office, beauty and the others), the ones its page shows with a recommended price struck through beside the price, with both prices, picture, delivery estimate and badges. Bixoto has no deals page of its own, so each store is a tab: pass a tab id from `tabs` to read that store; without it, the home store is read. Prices are in euros, VAT included.

### How do I automatically list Bixoto deals on bixoto.com?

Ask an AI agent connected to Reduck to run reduck/bixoto.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bixoto.com/list_deals

### Is there a bixoto.com API to list Bixoto deals?

You do not need one. "List Bixoto deals" drives the real bixoto.com pages in a browser, so it works whether or not bixoto.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, currency, products_on_page.

### Do I need to be logged in to bixoto.com?

No. It only uses pages of bixoto.com that are reachable without signing in.

### Does it change anything on bixoto.com, or only read data?

It only reads. It looks things up on bixoto.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bixoto.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bixoto.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bixoto.com/list_deals
