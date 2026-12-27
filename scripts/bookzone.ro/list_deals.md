# List Bookzone.ro deals

Automatically list Bookzone.ro deals on bookzone.ro. List the products that bookzone.ro, the Romanian online bookshop, sells below the producer's recommended price (PRP): each one's id, link, name, price and recommended price in lei, picture, badges and, when the list shows them, its rating and the label "Stoc epuizat" when sold out. tabs lists the places with deals: while the shop runs a campaign on its home page, each section of the campaign (for example Lichidare de stoc, the stock clearance), then the shop's categories, whose products come with the biggest discount first. Pass a tab's id as tab to read that place; without it, the first tab is read. Pass next_page back as page for more; it is null at the end. The few products a place shows without a reduction, such as the campaign's gift vouchers, have a null list_price. A tab the shop does not have today is refused: the sections change with each campaign, the categories stay. Texts are in Romanian.

- Site: bookzone.ro
- Address: `reduck/bookzone.ro/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bookzone.ro/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bookzone.ro/list_deals
```

## Input

- `tab` (string, optional): The place to read, by its id from tabs (for example category:carti). Omit for the first one.
- `page` (integer, optional): next_page of the previous call; 1 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `next_page` (integer | null, required)
- `campaign` (string | null, optional)
- `campaign_ends_at` (string | null, optional)

## FAQ

### What does "List Bookzone.ro deals" do?

List the products that bookzone.ro, the Romanian online bookshop, sells below the producer's recommended price (PRP): each one's id, link, name, price and recommended price in lei, picture, badges and, when the list shows them, its rating and the label "Stoc epuizat" when sold out. tabs lists the places with deals: while the shop runs a campaign on its home page, each section of the campaign (for example Lichidare de stoc, the stock clearance), then the shop's categories, whose products come with the biggest discount first. Pass a tab's id as tab to read that place; without it, the first tab is read. Pass next_page back as page for more; it is null at the end. The few products a place shows without a reduction, such as the campaign's gift vouchers, have a null list_price. A tab the shop does not have today is refused: the sections change with each campaign, the categories stay. Texts are in Romanian.

### How do I automatically list Bookzone.ro deals on bookzone.ro?

Ask an AI agent connected to Reduck to run reduck/bookzone.ro/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bookzone.ro/list_deals

### Is there a bookzone.ro API to list Bookzone.ro deals?

You do not need one. "List Bookzone.ro deals" drives the real bookzone.ro pages in a browser, so it works whether or not bookzone.ro offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, campaign, currency, next_page, campaign_ends_at.

### Do I need to be logged in to bookzone.ro?

No. It only uses pages of bookzone.ro that are reachable without signing in.

### Does it change anything on bookzone.ro, or only read data?

It only reads. It looks things up on bookzone.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bookzone.ro/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bookzone.ro/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bookzone.ro/list_deals
