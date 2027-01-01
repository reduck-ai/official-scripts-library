# List CompraGamer deals

Automatically list CompraGamer deals on compragamer.com. List the products of a CompraGamer (Argentina) sale, in page order up to limit: by default the sale the site promotes now (for example Ofertas Reyes Magos), or the sale given as tab, by an id from tabs. Each deal has its id, url, name, brand, its price in Argentine pesos (paid by bank deposit or transfer), the struck-through price and the discount label as the card shows them, the sale logo and its picture. condition is Outlet on a used or open-box product. tabs lists the sales running now, each with its name and end date. Sort by featured, higher or lower price. complete is true when the list ended before limit. A tab that is not a current sale is refused with the list of sales.

- Site: compragamer.com
- Address: `reduck/compragamer.com/list_deals`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/compragamer.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/compragamer.com/list_deals
```

## Input

- `tab` (string, optional): A sale, by its id from tabs (e.g. descuentos). Omit for the sale the site promotes now.
- `sort` (string, optional): Sort order of the site: featured (Destacados), higher_price (Mayor precio), lower_price (Menor precio). Omit for the sale's own order.
- `limit` (integer, optional): Maximum number of deals. The page shows 20 and loads more as it scrolls.

## Output

- `tab` (string | null, required): The id of the sale read. Null when CompraGamer runs no sale now.
- `url` (string | null, required)
- `tabs` (array, required)
- `deals` (array, required)
- `complete` (boolean, required): True when the list ended before limit.
- `currency` (string, required): ARS: Argentine pesos.
- `tab_label` (string | null, optional)

## FAQ

### What does "List CompraGamer deals" do?

List the products of a CompraGamer (Argentina) sale, in page order up to limit: by default the sale the site promotes now (for example Ofertas Reyes Magos), or the sale given as tab, by an id from tabs. Each deal has its id, url, name, brand, its price in Argentine pesos (paid by bank deposit or transfer), the struck-through price and the discount label as the card shows them, the sale logo and its picture. condition is Outlet on a used or open-box product. tabs lists the sales running now, each with its name and end date. Sort by featured, higher or lower price. complete is true when the list ended before limit. A tab that is not a current sale is refused with the list of sales.

### How do I automatically list CompraGamer deals on compragamer.com?

Ask an AI agent connected to Reduck to run reduck/compragamer.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/compragamer.com/list_deals

### Is there a compragamer.com API to list CompraGamer deals?

You do not need one. "List CompraGamer deals" drives the real compragamer.com pages in a browser, so it works whether or not compragamer.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit.

### What does it return?

It returns tab, url, tabs, deals, complete, currency, tab_label.

### Do I need to be logged in to compragamer.com?

No. It only uses pages of compragamer.com that are reachable without signing in.

### Does it change anything on compragamer.com, or only read data?

It only reads. It looks things up on compragamer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/compragamer.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/compragamer.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/compragamer.com/list_deals
