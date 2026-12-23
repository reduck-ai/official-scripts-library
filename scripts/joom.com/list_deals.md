# List Joom deals

Automatically list Joom deals on joom.com. List the products of a joom.com deals page ("Deals des Monats": Saison-Sale, Outlet, Top-Deals, Bestseller...), the first page of about 24 as Joom shows it. Without a tab, it reads the sale the home page leads with. Each deal gives its id, URL, name, price, the struck-through price and discount badge when shown (-11 %), currency, picture, rating and rating count, delivery dates, the card's other badges and whether it is an ad; a product of the page with no discount has a null list_price. Also returns the deals pages Joom offers now, in tabs, each with its id to pass back as tab. Tabs change with Joom's seasons.

- Site: joom.com
- Address: `reduck/joom.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joom.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joom.com/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs. Omit for the sale the home page leads with.
- `language` (string, optional): Joom store language as in its URLs, e.g. de, fr, en.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string | null, required)
- `title` (string | null, optional)

## FAQ

### What does "List Joom deals" do?

List the products of a joom.com deals page ("Deals des Monats": Saison-Sale, Outlet, Top-Deals, Bestseller...), the first page of about 24 as Joom shows it. Without a tab, it reads the sale the home page leads with. Each deal gives its id, URL, name, price, the struck-through price and discount badge when shown (-11 %), currency, picture, rating and rating count, delivery dates, the card's other badges and whether it is an ad; a product of the page with no discount has a null list_price. Also returns the deals pages Joom offers now, in tabs, each with its id to pass back as tab. Tabs change with Joom's seasons.

### How do I automatically list Joom deals on joom.com?

Ask an AI agent connected to Reduck to run reduck/joom.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joom.com/list_deals

### Is there a joom.com API to list Joom deals?

You do not need one. "List Joom deals" drives the real joom.com pages in a browser, so it works whether or not joom.com offers an API for this.

### What information do I need to provide?

Optional: tab, language.

### What does it return?

It returns tab, url, tabs, deals, title, currency.

### Do I need to be logged in to joom.com?

No. It only uses pages of joom.com that are reachable without signing in.

### Does it change anything on joom.com, or only read data?

It only reads. It looks things up on joom.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joom.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joom.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joom.com/list_deals
