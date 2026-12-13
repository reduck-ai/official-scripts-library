# List PlayStation Direct deals

Automatically list PlayStation Direct deals on direct.playstation.com. Lists the products of a deals page of PlayStation Direct (direct.playstation.com, the US store of Sony for consoles, accessories and games), section by section as the page shows them: product code, name, link, picture, price and the regular price before the deal in USD, the badge (for example DEAL), the start and end of the deal, what the product's tile shows (availability: its stock line, such as Currently Unavailable; button_label: Add to Cart or Sign In to Buy), the condition when the name states one, and whether a shopper who is not signed in can add it to the cart (purchasable). stock_status is the store's own code and can disagree with the tile. Returns the deals pages of the current sale in tabs (for example the whole sale, accessories, games); pass a tab id to read that page. Without a tab, it reads the first deals page of the store's menu. A product of the page without a reduction has a null list_price. Out of a sale, tabs can be empty and deals with them.

- Site: direct.playstation.com
- Address: `reduck/direct.playstation.com/list_deals`
- Updated: 2026-12-12 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/direct.playstation.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page, from tabs of an earlier call (for example holiday-accessories). Omit it to read the first deals page of the store's menu.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first. The store shows a deals page whole, so there is no second page: a later cursor returns no deals.

## Output

- `tab` (string | null, required): The id of the deals page read; null for the deals hub when the store has no deals page.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages of the store's menu.
- `deals` (array, required): The products of the deals page, in its order. Empty past the first page.
- `next_cursor` (integer | null, required): Null: the store shows a deals page whole.

## FAQ

### What does "List PlayStation Direct deals" do?

Lists the products of a deals page of PlayStation Direct (direct.playstation.com, the US store of Sony for consoles, accessories and games), section by section as the page shows them: product code, name, link, picture, price and the regular price before the deal in USD, the badge (for example DEAL), the start and end of the deal, what the product's tile shows (availability: its stock line, such as Currently Unavailable; button_label: Add to Cart or Sign In to Buy), the condition when the name states one, and whether a shopper who is not signed in can add it to the cart (purchasable). stock_status is the store's own code and can disagree with the tile. Returns the deals pages of the current sale in tabs (for example the whole sale, accessories, games); pass a tab id to read that page. Without a tab, it reads the first deals page of the store's menu. A product of the page without a reduction has a null list_price. Out of a sale, tabs can be empty and deals with them.

### How do I automatically list PlayStation Direct deals on direct.playstation.com?

Ask an AI agent connected to Reduck to run reduck/direct.playstation.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/list_deals

### Is there a direct.playstation.com API to list PlayStation Direct deals?

You do not need one. "List PlayStation Direct deals" drives the real direct.playstation.com pages in a browser, so it works whether or not direct.playstation.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor.

### Do I need to be logged in to direct.playstation.com?

No. It only uses pages of direct.playstation.com that are reachable without signing in.

### Does it change anything on direct.playstation.com, or only read data?

It only reads. It looks things up on direct.playstation.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/direct.playstation.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/direct.playstation.com/list_deals
