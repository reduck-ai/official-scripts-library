# List CSL-Computer deals

Automatically list CSL-Computer deals on csl-computer.com. List the reduced products of the CSL-Computer shop (its "Angebote" page, or a seasonal deals page such as the XMas Deals) with price, struck-through UVP and discount, plus the deals pages it links. Prices in EUR for Germany.

- Site: csl-computer.com
- Address: `reduck/csl-computer.com/list_deals`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/csl-computer.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/csl-computer.com/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page from `tabs` (e.g. "angebote", "weihnachtsangebote").

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `title` (string | null, optional)
- `currency` (string, optional)

## FAQ

### What does "List CSL-Computer deals" do?

List the reduced products of the CSL-Computer shop (its "Angebote" page, or a seasonal deals page such as the XMas Deals) with price, struck-through UVP and discount, plus the deals pages it links. Prices in EUR for Germany.

### How do I automatically list CSL-Computer deals on csl-computer.com?

Ask an AI agent connected to Reduck to run reduck/csl-computer.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csl-computer.com/list_deals

### Is there a csl-computer.com API to list CSL-Computer deals?

You do not need one. "List CSL-Computer deals" drives the real csl-computer.com pages in a browser, so it works whether or not csl-computer.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, tabs, deals, title, currency.

### Do I need to be logged in to csl-computer.com?

No. It only uses pages of csl-computer.com that are reachable without signing in.

### Does it change anything on csl-computer.com, or only read data?

It only reads. It looks things up on csl-computer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/csl-computer.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csl-computer.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/csl-computer.com/list_deals
