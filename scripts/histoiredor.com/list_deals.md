# List Histoire d'Or deals

Automatically list Histoire d'Or deals on histoiredor.com. List the reduced products of the French store of Histoire d'Or (histoiredor.com) from its sale pages: the Soldes page by default, or the Black Friday page by its id from tabs. Each deal has its id, URL, name, price in euros, price before the discount when the card shows one, pictures and sticker. Outside a sale the site shows no reduced product: deals is then empty, and message gives what the sale page says (for example that the sale has ended). Pass next_start back as start for the next page.

- Site: histoiredor.com
- Address: `reduck/histoiredor.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/histoiredor.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/histoiredor.com/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs.
- `start` (integer, optional): next_start of the previous page; 0 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `message` (string | null, required): What the sale page says when it lists no product.
- `next_start` (integer | null, required)

## FAQ

### What does "List Histoire d'Or deals" do?

List the reduced products of the French store of Histoire d'Or (histoiredor.com) from its sale pages: the Soldes page by default, or the Black Friday page by its id from tabs. Each deal has its id, URL, name, price in euros, price before the discount when the card shows one, pictures and sticker. Outside a sale the site shows no reduced product: deals is then empty, and message gives what the sale page says (for example that the sale has ended). Pass next_start back as start for the next page.

### How do I automatically list Histoire d'Or deals on histoiredor.com?

Ask an AI agent connected to Reduck to run reduck/histoiredor.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/histoiredor.com/list_deals

### Is there a histoiredor.com API to list Histoire d'Or deals?

You do not need one. "List Histoire d'Or deals" drives the real histoiredor.com pages in a browser, so it works whether or not histoiredor.com offers an API for this.

### What information do I need to provide?

Optional: tab, start.

### What does it return?

It returns tab, url, tabs, deals, message, next_start.

### Do I need to be logged in to histoiredor.com?

No. It only uses pages of histoiredor.com that are reachable without signing in.

### Does it change anything on histoiredor.com, or only read data?

It only reads. It looks things up on histoiredor.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/histoiredor.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/histoiredor.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/histoiredor.com/list_deals
