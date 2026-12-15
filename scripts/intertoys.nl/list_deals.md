# List Intertoys deals

Automatically list Intertoys deals on intertoys.nl. List the deals of Intertoys.nl's "Acties & folders" page: each section of the page (PLAYMOBIL deals, LEGO deals, spellen, gaming…) with its products, each with its name, URL, article number, deal price, price before the deal, EUR, picture and its label as the page writes it (Actie!, Stuntprijs). Returns the sections in tabs, each with an id; pass one as tab to read that section only. Sections change with Intertoys' campaigns; a section without products returns none.

- Site: intertoys.nl
- Address: `reduck/intertoys.nl/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/intertoys.nl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/intertoys.nl/list_deals
```

## Input

- `tab` (string, optional): The id of a section from tabs. Omit for every section of the page.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `url` (string, optional)
- `currency` (string, optional)

## FAQ

### What does "List Intertoys deals" do?

List the deals of Intertoys.nl's "Acties & folders" page: each section of the page (PLAYMOBIL deals, LEGO deals, spellen, gaming…) with its products, each with its name, URL, article number, deal price, price before the deal, EUR, picture and its label as the page writes it (Actie!, Stuntprijs). Returns the sections in tabs, each with an id; pass one as tab to read that section only. Sections change with Intertoys' campaigns; a section without products returns none.

### How do I automatically list Intertoys deals on intertoys.nl?

Ask an AI agent connected to Reduck to run reduck/intertoys.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/intertoys.nl/list_deals

### Is there a intertoys.nl API to list Intertoys deals?

You do not need one. "List Intertoys deals" drives the real intertoys.nl pages in a browser, so it works whether or not intertoys.nl offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns url, tabs, deals, currency.

### Do I need to be logged in to intertoys.nl?

No. It only uses pages of intertoys.nl that are reachable without signing in.

### Does it change anything on intertoys.nl, or only read data?

It only reads. It looks things up on intertoys.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/intertoys.nl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/intertoys.nl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/intertoys.nl/list_deals
