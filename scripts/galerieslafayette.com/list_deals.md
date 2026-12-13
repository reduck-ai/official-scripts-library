# List Galeries Lafayette deals

Automatically list Galeries Lafayette deals on galerieslafayette.com. List the products that Galeries Lafayette (galerieslafayette.com) sells below their regular price in one department, in the site's recommended order, 48 at a time. tabs lists the departments with reduced products now (for example maison, femme or homme), and tab reads one of them by its id; without it, the first one is read. Each deal has its id and link, which Get Galeries Lafayette product takes, its name, brand, pictures, seller, price and price before the discount in euros, discount percentage and the labels on its card. price is the price everyone pays: a label such as OFFRE FIDÉLITÉ is an offer for members of the loyalty programme and is not in price. Pass next_cursor back as cursor, with the same tab, for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online. Texts are in French.

- Site: galerieslafayette.com
- Address: `reduck/galerieslafayette.com/list_deals`
- Updated: 2026-12-12 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/galerieslafayette.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/galerieslafayette.com/list_deals
```

## Input

- `tab` (string, optional): A department, by its id from tabs, for example homme. Omit for the first one of tabs.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first. Pass it with the tab of that page.

## Output

- `tab` (string, required): The id of the department read.
- `url` (string, required): The listing read.
- `tabs` (array, required): The departments that have reduced products now.
- `deals` (array, required)
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer, required): The number of reduced products in the listing read.

## FAQ

### What does "List Galeries Lafayette deals" do?

List the products that Galeries Lafayette (galerieslafayette.com) sells below their regular price in one department, in the site's recommended order, 48 at a time. tabs lists the departments with reduced products now (for example maison, femme or homme), and tab reads one of them by its id; without it, the first one is read. Each deal has its id and link, which Get Galeries Lafayette product takes, its name, brand, pictures, seller, price and price before the discount in euros, discount percentage and the labels on its card. price is the price everyone pays: a label such as OFFRE FIDÉLITÉ is an offer for members of the loyalty programme and is not in price. Pass next_cursor back as cursor, with the same tab, for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online. Texts are in French.

### How do I automatically list Galeries Lafayette deals on galerieslafayette.com?

Ask an AI agent connected to Reduck to run reduck/galerieslafayette.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galerieslafayette.com/list_deals

### Is there a galerieslafayette.com API to list Galeries Lafayette deals?

You do not need one. "List Galeries Lafayette deals" drives the real galerieslafayette.com pages in a browser, so it works whether or not galerieslafayette.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to galerieslafayette.com?

No. It only uses pages of galerieslafayette.com that are reachable without signing in.

### Does it change anything on galerieslafayette.com, or only read data?

It only reads. It looks things up on galerieslafayette.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/galerieslafayette.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/galerieslafayette.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/galerieslafayette.com/list_deals
