# List Joybuy UK deals

Automatically list Joybuy UK deals on joybuy.co.uk. List the products of a deals page of Joybuy UK (joybuy.co.uk), one page of 20 at a time, in the site's order: the lightning offers (Lightning Offers) by default, or the outlet (Outlet). tabs lists these deals pages, and tab reads one of them by its id. categories lists the categories of the page, and category narrows the list to one of them by its id. Each deal has its product id and link (Get Joybuy UK product takes the id), title, picture, brand, price and the reference price with its label in pounds sterling, discount, deal label, JoyPlus member price, rating, stock or delivery line, badges and labels. A product with no reference price has list_price null. price is the price the card shows first. It can be the price of a welcome offer (Welcome Offer), for new customers in the store's app: price_app then gives it too, and is null on the other cards. Without category, the outlet gives the products at the top of its page, then those of its first category only. Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab or category is refused. Texts are in English.

- Site: joybuy.co.uk
- Address: `reduck/joybuy.co.uk/list_deals`
- Updated: 2026-12-16 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joybuy.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joybuy.co.uk/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs: lightning-offers (lightning offers) or outlets (outlet).
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `category` (string, optional): A category id from categories of an earlier call on the same tab. Omit for the page as the store opens it.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages that the store's home page links to now.
- `deals` (array, required): The products of the page, in the site's order.
- `title` (string | null, required): The title of the deals page, as the store writes it.
- `categories` (array, required): The categories of the deals page.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.

## FAQ

### What does "List Joybuy UK deals" do?

List the products of a deals page of Joybuy UK (joybuy.co.uk), one page of 20 at a time, in the site's order: the lightning offers (Lightning Offers) by default, or the outlet (Outlet). tabs lists these deals pages, and tab reads one of them by its id. categories lists the categories of the page, and category narrows the list to one of them by its id. Each deal has its product id and link (Get Joybuy UK product takes the id), title, picture, brand, price and the reference price with its label in pounds sterling, discount, deal label, JoyPlus member price, rating, stock or delivery line, badges and labels. A product with no reference price has list_price null. price is the price the card shows first. It can be the price of a welcome offer (Welcome Offer), for new customers in the store's app: price_app then gives it too, and is null on the other cards. Without category, the outlet gives the products at the top of its page, then those of its first category only. Pass next_cursor back as cursor for the next page; it is null on the last page. An unknown tab or category is refused. Texts are in English.

### How do I automatically list Joybuy UK deals on joybuy.co.uk?

Ask an AI agent connected to Reduck to run reduck/joybuy.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.co.uk/list_deals

### Is there a joybuy.co.uk API to list Joybuy UK deals?

You do not need one. "List Joybuy UK deals" drives the real joybuy.co.uk pages in a browser, so it works whether or not joybuy.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, category.

### What does it return?

It returns tab, url, tabs, deals, title, categories, next_cursor.

### Do I need to be logged in to joybuy.co.uk?

No. It only uses pages of joybuy.co.uk that are reachable without signing in.

### Does it change anything on joybuy.co.uk, or only read data?

It only reads. It looks things up on joybuy.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joybuy.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joybuy.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joybuy.co.uk/list_deals
