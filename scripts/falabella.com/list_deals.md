# List Falabella deals

Automatically list Falabella deals on falabella.com. List the reduced products of falabella.com (Falabella's Chilean store, prices in Chilean pesos), 48 a page: by default those of its Ofertas Flash collection, or those of another deals place the home page links to (Outlet, seasonal sales), by its id from tabs. Each deal gives its product id and URL (for Get Falabella product), name, brand, seller, the price any shopper pays, the struck-through normal price, the price with Falabella's CMR card, every price as the card shows it, pictures, rating and review count, the free-delivery sticker and badges. tabs lists the deals places of the home page, each with its label and id; a place that is a content page rather than a list of products cannot be read and is refused. When Falabella refuses the browser, the run fails as blocked: run it again on another browser.

- Site: falabella.com
- Address: `reduck/falabella.com/list_deals`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/falabella.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/falabella.com/list_deals
```

## Input

- `tab` (string, optional): A deals place, by its id from tabs (for example collection/falabella-flash). Omit for the Ofertas Flash collection.
- `page` (integer, optional): Result page, 48 deals a page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The deals places the home page links to. Only those whose id starts with collection/ or category/ are lists this script reads.
- `deals` (array, required)
- `currency` (string, required): CLP: Falabella's store at falabella.com is the Chilean one.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Falabella deals" do?

List the reduced products of falabella.com (Falabella's Chilean store, prices in Chilean pesos), 48 a page: by default those of its Ofertas Flash collection, or those of another deals place the home page links to (Outlet, seasonal sales), by its id from tabs. Each deal gives its product id and URL (for Get Falabella product), name, brand, seller, the price any shopper pays, the struck-through normal price, the price with Falabella's CMR card, every price as the card shows it, pictures, rating and review count, the free-delivery sticker and badges. tabs lists the deals places of the home page, each with its label and id; a place that is a content page rather than a list of products cannot be read and is refused. When Falabella refuses the browser, the run fails as blocked: run it again on another browser.

### How do I automatically list Falabella deals on falabella.com?

Ask an AI agent connected to Reduck to run reduck/falabella.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/falabella.com/list_deals

### Is there a falabella.com API to list Falabella deals?

You do not need one. "List Falabella deals" drives the real falabella.com pages in a browser, so it works whether or not falabella.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to falabella.com?

No. It only uses pages of falabella.com that are reachable without signing in.

### Does it change anything on falabella.com, or only read data?

It only reads. It looks things up on falabella.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/falabella.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/falabella.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/falabella.com/list_deals
