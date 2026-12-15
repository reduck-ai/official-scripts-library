# List Fnac deals

Automatically list Fnac deals on fnac.com. List the products of a deals page of Fnac (fnac.com), in the site's order. The default is Bons Plans Informatique, the computer deals; tabs lists the deals pages that Fnac's menu links to now, by department (for example books, video games, toys, photo, TV or kitchen), and the narrower deals pages of the page read (for example Bons Plans MacBook). tab reads one of them by its id. A department page shows its products in sections, all in one answer; a narrower page is a list of 20 products a page: pass next_cursor back as cursor for the next one, null on the last page. A cursor past the last page returns an empty list. Each deal has its id and link (Get Fnac product takes the id), title, picture, price and struck-through price in euros, discount, badges, rating, review count, brand, seller and delivery line. Fnac also puts products with no struck-through price on these pages: their list_price is null. When Fnac shows a price for the holders of its card, it is in member_price, and price is the price without the card. A page that is not one of Fnac's deals pages is refused. Texts are in French. When Fnac refuses the browser, the run fails at once with the cause blocked: run it again from another browser.

- Site: fnac.com
- Address: `reduck/fnac.com/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fnac.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fnac.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example shi164702. Omit for Bons Plans Informatique, the computer deals.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages of Fnac's menu, by department, then the narrower ones that the page read links to.
- `deals` (array, required): The products of the page, in the site's order, each one once.
- `title` (string | null, required): The title of the deals page, as Fnac writes it.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the list, as Fnac states it. Null on a department page, which states none.

## FAQ

### What does "List Fnac deals" do?

List the products of a deals page of Fnac (fnac.com), in the site's order. The default is Bons Plans Informatique, the computer deals; tabs lists the deals pages that Fnac's menu links to now, by department (for example books, video games, toys, photo, TV or kitchen), and the narrower deals pages of the page read (for example Bons Plans MacBook). tab reads one of them by its id. A department page shows its products in sections, all in one answer; a narrower page is a list of 20 products a page: pass next_cursor back as cursor for the next one, null on the last page. A cursor past the last page returns an empty list. Each deal has its id and link (Get Fnac product takes the id), title, picture, price and struck-through price in euros, discount, badges, rating, review count, brand, seller and delivery line. Fnac also puts products with no struck-through price on these pages: their list_price is null. When Fnac shows a price for the holders of its card, it is in member_price, and price is the price without the card. A page that is not one of Fnac's deals pages is refused. Texts are in French. When Fnac refuses the browser, the run fails at once with the cause blocked: run it again from another browser.

### How do I automatically list Fnac deals on fnac.com?

Ask an AI agent connected to Reduck to run reduck/fnac.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fnac.com/list_deals

### Is there a fnac.com API to list Fnac deals?

You do not need one. "List Fnac deals" drives the real fnac.com pages in a browser, so it works whether or not fnac.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to fnac.com?

No. It only uses pages of fnac.com that are reachable without signing in.

### Does it change anything on fnac.com, or only read data?

It only reads. It looks things up on fnac.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fnac.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fnac.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fnac.com/list_deals
