# List Orange shop deals

Automatically list Orange shop deals on orange.fr. List the deals of the Orange shop's phones (boutique.orange.fr): the products of one of its "Notre sélection" filters (seasonal promotions, flash sales, promo codes), returned in deals with the cash price shown, the price before the discount, the promotion banner, the monthly payment, the seller, the rating and the picture. tabs lists these filters as the site shows them today, each with its name and id; pass an id as tab to read that one. Without tab, the script reads the first filter. One page of about 50 products; has_next_page says when to ask for the next. Prices are in euros for a shopper without a plan from Orange. When Orange refuses the browser, the run fails with cause "blocked".

- Site: orange.fr
- Address: `reduck/orange.fr/list_deals`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/orange.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/orange.fr/list_deals
```

## Input

- `tab` (string, optional): The id of a deals filter, from tabs of an earlier run (e.g. "noel"). Default: the first filter the site lists.
- `page` (integer, optional): Result page, about 50 products each.

## Output

- `tab` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `currency` (string, optional)

## FAQ

### What does "List Orange shop deals" do?

List the deals of the Orange shop's phones (boutique.orange.fr): the products of one of its "Notre sélection" filters (seasonal promotions, flash sales, promo codes), returned in deals with the cash price shown, the price before the discount, the promotion banner, the monthly payment, the seller, the rating and the picture. tabs lists these filters as the site shows them today, each with its name and id; pass an id as tab to read that one. Without tab, the script reads the first filter. One page of about 50 products; has_next_page says when to ask for the next. Prices are in euros for a shopper without a plan from Orange. When Orange refuses the browser, the run fails with cause "blocked".

### How do I automatically list Orange shop deals on orange.fr?

Ask an AI agent connected to Reduck to run reduck/orange.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/orange.fr/list_deals

### Is there a orange.fr API to list Orange shop deals?

You do not need one. "List Orange shop deals" drives the real orange.fr pages in a browser, so it works whether or not orange.fr offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to orange.fr?

No. It only uses pages of orange.fr that are reachable without signing in.

### Does it change anything on orange.fr, or only read data?

It only reads. It looks things up on orange.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/orange.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/orange.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/orange.fr/list_deals
