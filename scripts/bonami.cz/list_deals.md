# List Bonami.cz deals

Automatically list Bonami.cz deals on bonami.cz. List the products on offer at the Czech home and furniture shop Bonami.cz ("Produkty v akční nabídce", its Slevy page), 48 a page, with the page's sort orders. Each deal gives its id, URL, name, brand, price in CZK, the struck-through regular price when the card shows one, the price with the current discount code when the card shows it ("s kódem"), the card's price text, badges as the card writes them (for example "-45 %" or "-15 % s kódem"), pictures, stock line, rating out of 5 with its count and variants. Returns the deals places of the site in tabs (one per department, for example Nábytek or Svítidla), each with an id to pass back as tab to read that place only; without tab, the whole offer. Returns total_results and has_next_page; deals is empty when the place has no offer.

- Site: bonami.cz
- Address: `reduck/bonami.cz/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bonami.cz/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bonami.cz/list_deals
```

## Input

- `tab` (string, optional): A deals place by its id from tabs (for example "nabytek/akce-a-slevy"). Omit for the whole offer.
- `page` (integer, optional): Result page, 48 deals each.
- `sort` (string, optional): Sort order: default (best sellers), nejvyssi-sleva (biggest discount), levne (cheapest), od-nejdrazsiho (most expensive), nejnovejsi (newest), nejoblibenejsi (by rating).

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `page` (integer, optional)
- `title` (string | null, optional)

## FAQ

### What does "List Bonami.cz deals" do?

List the products on offer at the Czech home and furniture shop Bonami.cz ("Produkty v akční nabídce", its Slevy page), 48 a page, with the page's sort orders. Each deal gives its id, URL, name, brand, price in CZK, the struck-through regular price when the card shows one, the price with the current discount code when the card shows it ("s kódem"), the card's price text, badges as the card writes them (for example "-45 %" or "-15 % s kódem"), pictures, stock line, rating out of 5 with its count and variants. Returns the deals places of the site in tabs (one per department, for example Nábytek or Svítidla), each with an id to pass back as tab to read that place only; without tab, the whole offer. Returns total_results and has_next_page; deals is empty when the place has no offer.

### How do I automatically list Bonami.cz deals on bonami.cz?

Ask an AI agent connected to Reduck to run reduck/bonami.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonami.cz/list_deals

### Is there a bonami.cz API to list Bonami.cz deals?

You do not need one. "List Bonami.cz deals" drives the real bonami.cz pages in a browser, so it works whether or not bonami.cz offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, has_next_page, total_results.

### Do I need to be logged in to bonami.cz?

No. It only uses pages of bonami.cz that are reachable without signing in.

### Does it change anything on bonami.cz, or only read data?

It only reads. It looks things up on bonami.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bonami.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonami.cz/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bonami.cz/list_deals
