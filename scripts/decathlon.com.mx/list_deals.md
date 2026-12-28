# List Decathlon Mexico deals

Automatically list Decathlon Mexico deals on decathlon.com.mx. List the products of a deals page of Decathlon Mexico (decathlon.com.mx, Spanish site, prices in Mexican pesos), 40 at a time, in the site's order. The default is Fin de temporada, the shop's deals page in its menu. tabs lists the deals pages the site links (for example Descuentos para él, Descuentos para ella, Montaña, Ciclismo), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Mexico product takes the link), title, brand, picture, price and the price before the discount in pesos, the discount, the dates of the promotion and the lowest earlier price as Decathlon writes them, badges, rating, review count, seller, condition, availability and delivery lines. A product the page shows with no price before a discount has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so. Texts are in Spanish.

- Site: decathlon.com.mx
- Address: `reduck/decathlon.com.mx/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.com.mx/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.com.mx/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example fin-de-temporada/ciclismo). Omit for Fin de temporada, the shop's deals page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The page read: the site can open a tab at another address.
- `tabs` (array, required): The deals pages the site links now, the default one first.
- `deals` (array, required): The products of the page, in the site's order.
- `title` (string | null, required): The title of the deals page, as Decathlon writes it.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the deals page, as Decathlon states it.

## FAQ

### What does "List Decathlon Mexico deals" do?

List the products of a deals page of Decathlon Mexico (decathlon.com.mx, Spanish site, prices in Mexican pesos), 40 at a time, in the site's order. The default is Fin de temporada, the shop's deals page in its menu. tabs lists the deals pages the site links (for example Descuentos para él, Descuentos para ella, Montaña, Ciclismo), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Mexico product takes the link), title, brand, picture, price and the price before the discount in pesos, the discount, the dates of the promotion and the lowest earlier price as Decathlon writes them, badges, rating, review count, seller, condition, availability and delivery lines. A product the page shows with no price before a discount has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so. Texts are in Spanish.

### How do I automatically list Decathlon Mexico deals on decathlon.com.mx?

Ask an AI agent connected to Reduck to run reduck/decathlon.com.mx/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.com.mx/list_deals

### Is there a decathlon.com.mx API to list Decathlon Mexico deals?

You do not need one. "List Decathlon Mexico deals" drives the real decathlon.com.mx pages in a browser, so it works whether or not decathlon.com.mx offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to decathlon.com.mx?

No. It only uses pages of decathlon.com.mx that are reachable without signing in.

### Does it change anything on decathlon.com.mx, or only read data?

It only reads. It looks things up on decathlon.com.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.com.mx/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.com.mx/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.com.mx/list_deals
