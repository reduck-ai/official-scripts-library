# Get Slickdeals frontpage deals

Automatically get Slickdeals frontpage deals on slickdeals.net. Get the deals on the Slickdeals front page, newest first, with their price, store, votes and comments.

- Site: slickdeals.net
- Address: `reduck/slickdeals.net/get-deals`
- Updated: 2026-12-02 (v1)
- Author: Reduck AI (reduck)

## About

Use it to follow the deals that the Slickdeals editors and community put forward. Each deal has its title, price, list price, discount, store and link, and says if it is a fire or popular deal. You also get the popular deals of the sidebar. The front page keeps expired deals, and each deal says if it has expired. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slickdeals.net/get-deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slickdeals.net/get-deals
```

## Input

- `page` (integer, optional): Front page page number.

## Output

- `page` (integer, required)
- `items` (array, required)
- `popular` (array, required): The popular deals of the sidebar.
- `has_next_page` (boolean, required)

## FAQ

### What does "Get Slickdeals frontpage deals" do?

Get the deals on the Slickdeals front page (the deals its editors and community put forward, newest first), one page at a time, and the popular deals of its sidebar. Each deal has its id (the input of Get Slickdeals deal), title, extra info such as shipping, link, picture, price and list price as posted, discount, store, votes, comment and view counts, dates, author, and whether it is a fire, frontpage or popular deal, expired, or has a rebate. The front page keeps expired deals in place: check is_expired. Pass page for older deals; has_next_page is false on the last page.

### How do I automatically get Slickdeals frontpage deals on slickdeals.net?

Ask an AI agent connected to Reduck to run reduck/slickdeals.net/get-deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slickdeals.net/get-deals

### Is there a slickdeals.net API to get Slickdeals frontpage deals?

You do not need one. "Get Slickdeals frontpage deals" drives the real slickdeals.net pages in a browser, so it works whether or not slickdeals.net offers an API for this.

### What information do I need to provide?

Optional: page.

### What does it return?

It returns page, items, popular, has_next_page.

### Do I need to be logged in to slickdeals.net?

No. It only uses pages of slickdeals.net that are reachable without signing in.

### Does it change anything on slickdeals.net, or only read data?

It only reads. It looks things up on slickdeals.net and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slickdeals.net/get-deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slickdeals.net/get-deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slickdeals.net/get-deals
