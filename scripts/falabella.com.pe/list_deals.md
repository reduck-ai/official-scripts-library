# List Falabella Peru deals

Automatically list Falabella Peru deals on falabella.com.pe. List the reduced products of falabella.com.pe (Falabella's Peruvian store, prices in soles), 48 a page: by default those of its Descuentos CMR collection (the "oportunidades únicas" the home page leads with), or those of another collection the home page links to, by its id from tabs. Each deal gives its product id and URL (for Get Falabella Peru product), name, brand, seller, the price any shopper pays, the struck-through normal price, the price with Falabella's CMR card, every price as the card shows it, the discount badge, pictures, rating and review count, the delivery and pickup stickers and badges. tabs lists the collections the home page links to (its promotions and campaigns), each with its label and id. A tab that is not a list of products is refused. When Falabella refuses the browser, the run fails as blocked: run it again on another browser.

- Site: falabella.com.pe
- Address: `reduck/falabella.com.pe/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/falabella.com.pe/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/falabella.com.pe/list_deals
```

## Input

- `tab` (string, optional): A deals place, by its id from tabs. Default: collection/descuentos-cmr, the Descuentos CMR collection.
- `page` (integer, optional): Result page, 48 deals a page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The collections the home page links to (its promotions and campaigns), in page order, with the label of the link or its picture.
- `deals` (array, required)
- `currency` (string, required): PEN: falabella.com.pe is Falabella's Peruvian store, in soles (S/).
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Falabella Peru deals" do?

List the reduced products of falabella.com.pe (Falabella's Peruvian store, prices in soles), 48 a page: by default those of its Descuentos CMR collection (the "oportunidades únicas" the home page leads with), or those of another collection the home page links to, by its id from tabs. Each deal gives its product id and URL (for Get Falabella Peru product), name, brand, seller, the price any shopper pays, the struck-through normal price, the price with Falabella's CMR card, every price as the card shows it, the discount badge, pictures, rating and review count, the delivery and pickup stickers and badges. tabs lists the collections the home page links to (its promotions and campaigns), each with its label and id. A tab that is not a list of products is refused. When Falabella refuses the browser, the run fails as blocked: run it again on another browser.

### How do I automatically list Falabella Peru deals on falabella.com.pe?

Ask an AI agent connected to Reduck to run reduck/falabella.com.pe/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/falabella.com.pe/list_deals

### Is there a falabella.com.pe API to list Falabella Peru deals?

You do not need one. "List Falabella Peru deals" drives the real falabella.com.pe pages in a browser, so it works whether or not falabella.com.pe offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to falabella.com.pe?

No. It only uses pages of falabella.com.pe that are reachable without signing in.

### Does it change anything on falabella.com.pe, or only read data?

It only reads. It looks things up on falabella.com.pe and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/falabella.com.pe/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/falabella.com.pe/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/falabella.com.pe/list_deals
