# List La Redoute deals

Automatically list La Redoute deals on laredoute.fr. List the products of La Redoute's deals pages (laredoute.fr), one page of about 100 at a time, in the order the site shows them. Without a tab, it reads the Outlet; tabs lists the Outlet and the offers of the moment of the Bons plans page, each with its terms as the site writes them (for example Jusqu'à -40% dès 2*): pass an id back as tab to read that page. Each deal gives its product id and link (the link is taken by Get La Redoute product), title, brand, picture, price in euros, the price before the discount, the discount and the offer badge. A deals page also shows products with no price before the discount, often because their offer needs two items (-30% dès 2): their list_price is null. The price is what anyone pays for one item; member_price is the lower price La Redoute shows for members of its paid programme La Redoute +. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the tabs. Texts are in French.

- Site: laredoute.fr
- Address: `reduck/laredoute.fr/list_deals`
- Updated: 2026-12-12 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/laredoute.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/laredoute.fr/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example 85417, the Outlet). Omit for the Outlet.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page that was read.
- `url` (string, required): The page that was read.
- `tabs` (array, required): The Outlet, then the offers of the Bons plans page. They change with the site's events.
- `deals` (array, required)
- `total` (integer | null, required): The number of products of the deals page, as the site counts them. Null past the last page.
- `next_cursor` (integer | null, required): Pass it back as cursor for the next page. Null on the last page.

## FAQ

### What does "List La Redoute deals" do?

List the products of La Redoute's deals pages (laredoute.fr), one page of about 100 at a time, in the order the site shows them. Without a tab, it reads the Outlet; tabs lists the Outlet and the offers of the moment of the Bons plans page, each with its terms as the site writes them (for example Jusqu'à -40% dès 2*): pass an id back as tab to read that page. Each deal gives its product id and link (the link is taken by Get La Redoute product), title, brand, picture, price in euros, the price before the discount, the discount and the offer badge. A deals page also shows products with no price before the discount, often because their offer needs two items (-30% dès 2): their list_price is null. The price is what anyone pays for one item; member_price is the lower price La Redoute shows for members of its paid programme La Redoute +. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the tabs. Texts are in French.

### How do I automatically list La Redoute deals on laredoute.fr?

Ask an AI agent connected to Reduck to run reduck/laredoute.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/laredoute.fr/list_deals

### Is there a laredoute.fr API to list La Redoute deals?

You do not need one. "List La Redoute deals" drives the real laredoute.fr pages in a browser, so it works whether or not laredoute.fr offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, total, next_cursor.

### Do I need to be logged in to laredoute.fr?

No. It only uses pages of laredoute.fr that are reachable without signing in.

### Does it change anything on laredoute.fr, or only read data?

It only reads. It looks things up on laredoute.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/laredoute.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/laredoute.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/laredoute.fr/list_deals
