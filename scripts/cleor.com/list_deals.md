# List Cleor deals

Automatically list Cleor deals on cleor.com. List the products of Cleor's (cleor.com, France) deals pages: its sale page ("Soldes") by default, or another deals page of its menu by its id in tabs, such as the members' sale ("Ventes Privées", whose reduced prices Cleor shows only to signed-in members). Returns tab, url, currency, total_results, has_next_page, deals (id, url, name, price, price_text, list_price, currency, images, badges) and tabs (id, name, url), one page of up to 96 products at a time. list_price is the struck-through price when the card shows one, else null. Outside the sale season the sale page can hold few products or none: deals is then short or empty.

- Site: cleor.com
- Address: `reduck/cleor.com/list_deals`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cleor.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cleor.com/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page, from tabs of an earlier run (soldes-T2263 for the sale page, ventes-privees-T2265 for the members' sale). Default: the sale page.
- `page` (integer, optional): Result page, 96 products a page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `currency` (string | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Cleor deals" do?

List the products of Cleor's (cleor.com, France) deals pages: its sale page ("Soldes") by default, or another deals page of its menu by its id in tabs, such as the members' sale ("Ventes Privées", whose reduced prices Cleor shows only to signed-in members). Returns tab, url, currency, total_results, has_next_page, deals (id, url, name, price, price_text, list_price, currency, images, badges) and tabs (id, name, url), one page of up to 96 products at a time. list_price is the struck-through price when the card shows one, else null. Outside the sale season the sale page can hold few products or none: deals is then short or empty.

### How do I automatically list Cleor deals on cleor.com?

Ask an AI agent connected to Reduck to run reduck/cleor.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cleor.com/list_deals

### Is there a cleor.com API to list Cleor deals?

You do not need one. "List Cleor deals" drives the real cleor.com pages in a browser, so it works whether or not cleor.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to cleor.com?

No. It only uses pages of cleor.com that are reachable without signing in.

### Does it change anything on cleor.com, or only read data?

It only reads. It looks things up on cleor.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cleor.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cleor.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cleor.com/list_deals
