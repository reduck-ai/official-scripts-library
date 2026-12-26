# List Casa del Libro deals

Automatically list Casa del Libro deals on casadellibro.com. List the products that casadellibro.com (Spain) sells below their regular price, from its offers page ("Libros en promoción y con descuento") and the deals pages it links to: foreign-language books, special editions with a gift, ebooks on offer, and others as the site changes them. Without tab, reads the offers page itself; with a tab id from tabs, reads that deals page only. Each deal gives its id, URL, name, authors, format, price and the price before the discount in euros, the discount as the site writes it, picture, rating out of 5 and review count, badges, and the section of the page it is in. tabs lists the deals pages the offers page links to, with their names and ids. deals is empty when the page shows no reduced product.

- Site: casadellibro.com
- Address: `reduck/casadellibro.com/list_deals`
- Updated: 2026-12-25 (v7)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/casadellibro.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/casadellibro.com/list_deals
```

## Input

- `tab` (string, optional): A deals page to read, by its id from tabs (e.g. libros-en-otros-idiomas). Default: the offers page.
- `limit` (integer, optional): The most deals to return, in page order. A higher limit takes longer: the page loads each card's prices as it comes into view.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `total_deals` (integer, required): Reduced products on the page, before limit.
- `title` (string | null, optional)
- `complete` (boolean, optional): False when limit cut the list.

## FAQ

### What does "List Casa del Libro deals" do?

List the products that casadellibro.com (Spain) sells below their regular price, from its offers page ("Libros en promoción y con descuento") and the deals pages it links to: foreign-language books, special editions with a gift, ebooks on offer, and others as the site changes them. Without tab, reads the offers page itself; with a tab id from tabs, reads that deals page only. Each deal gives its id, URL, name, authors, format, price and the price before the discount in euros, the discount as the site writes it, picture, rating out of 5 and review count, badges, and the section of the page it is in. tabs lists the deals pages the offers page links to, with their names and ids. deals is empty when the page shows no reduced product.

### How do I automatically list Casa del Libro deals on casadellibro.com?

Ask an AI agent connected to Reduck to run reduck/casadellibro.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casadellibro.com/list_deals

### Is there a casadellibro.com API to list Casa del Libro deals?

You do not need one. "List Casa del Libro deals" drives the real casadellibro.com pages in a browser, so it works whether or not casadellibro.com offers an API for this.

### What information do I need to provide?

Optional: tab, limit.

### What does it return?

It returns tab, url, tabs, deals, title, complete, currency, total_deals.

### Do I need to be logged in to casadellibro.com?

No. It only uses pages of casadellibro.com that are reachable without signing in.

### Does it change anything on casadellibro.com, or only read data?

It only reads. It looks things up on casadellibro.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/casadellibro.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/casadellibro.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/casadellibro.com/list_deals
