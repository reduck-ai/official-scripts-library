# List bonprix.cz deals

Automatically list bonprix.cz deals on bonprix.cz. List the reduced products of the Czech bonprix shop (bonprix.cz) from its SLEVY (sale) section: the first 65 products the page lists, each with its URL, name, sale price in Czech crowns, struck-through price, discount percent, earlier price, colour, other colours and pictures, and the total count of products the section holds. Without tab, the whole sale is read and tabs lists its sections (Žena, Muž, Dítě, Dům and their parts such as "Do 300 Kč"), each with the id to pass back as tab to read that section only; with a tab, tabs lists only the whole sale. The page shows 65 products at a time behind a "show more" button: this script returns the first 65, and has_more says when the section holds more.

- Site: bonprix.cz
- Address: `reduck/bonprix.cz/list_deals`
- Updated: 2026-12-26 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bonprix.cz/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bonprix.cz/list_deals
```

## Input

- `tab` (string, optional): A section of the sale, by its id from tabs (for example 4125 for women's "Do 300 Kč"). Default 3794: the whole sale.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, required)
- `currency` (string, required)
- `has_more` (boolean, required)
- `total_deals` (integer | null, required)

## FAQ

### What does "List bonprix.cz deals" do?

List the reduced products of the Czech bonprix shop (bonprix.cz) from its SLEVY (sale) section: the first 65 products the page lists, each with its URL, name, sale price in Czech crowns, struck-through price, discount percent, earlier price, colour, other colours and pictures, and the total count of products the section holds. Without tab, the whole sale is read and tabs lists its sections (Žena, Muž, Dítě, Dům and their parts such as "Do 300 Kč"), each with the id to pass back as tab to read that section only; with a tab, tabs lists only the whole sale. The page shows 65 products at a time behind a "show more" button: this script returns the first 65, and has_more says when the section holds more.

### How do I automatically list bonprix.cz deals on bonprix.cz?

Ask an AI agent connected to Reduck to run reduck/bonprix.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.cz/list_deals

### Is there a bonprix.cz API to list bonprix.cz deals?

You do not need one. "List bonprix.cz deals" drives the real bonprix.cz pages in a browser, so it works whether or not bonprix.cz offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, title, currency, has_more, total_deals.

### Do I need to be logged in to bonprix.cz?

No. It only uses pages of bonprix.cz that are reachable without signing in.

### Does it change anything on bonprix.cz, or only read data?

It only reads. It looks things up on bonprix.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bonprix.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.cz/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bonprix.cz/list_deals
