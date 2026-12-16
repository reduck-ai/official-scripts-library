# List Mercado Livre deals

Automatically list Mercado Livre deals on mercadolivre.com.br. List the deals of Mercado Livre Brazil's Ofertas page (mercadolivre.com.br/ofertas), 48 a page: each deal's listing id, catalog product id, url (the link Get Mercado Livre product takes), name, price, price before the discount, discount label ("38% OFF"), price note ("no Pix"), installments line, deal badges ("OFERTA IMPERDÍVEL", "OFERTA RELÂMPAGO"), images, seller, rating, delivery line, shipping price, condition and sponsored flag. tabs lists the page's sections (Todas as ofertas, Ofertas relâmpago, Preços Imbatíveis, Outlet, Celulares…) with an id; pass one back as tab to read that section only. Without tab, the default section (Todas as ofertas). The sections change with Mercado Livre's campaigns. Returns the total as the page states it and has_next_page; Mercado Livre serves at most its first 1000 deals of a section. When Mercado Livre refuses this browser, the run fails with cause "blocked": run it again on a different browser, from Brazil.

- Site: mercadolivre.com.br
- Address: `reduck/mercadolivre.com.br/list_deals`
- Updated: 2026-12-15 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mercadolivre.com.br/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mercadolivre.com.br/list_deals
```

## Input

- `tab` (string, optional): A section of the Ofertas page, by its id from tabs (e.g. promotion_type=lightning&container_id=MLB1599405-1 for Ofertas relâmpago). Omit for the default section.
- `page` (integer, optional): Page of 48 deals. has_next_page says when to stop.

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `tab` (string | null, optional): The id of the section read.
- `total_results` (integer | null, optional)

## FAQ

### What does "List Mercado Livre deals" do?

List the deals of Mercado Livre Brazil's Ofertas page (mercadolivre.com.br/ofertas), 48 a page: each deal's listing id, catalog product id, url (the link Get Mercado Livre product takes), name, price, price before the discount, discount label ("38% OFF"), price note ("no Pix"), installments line, deal badges ("OFERTA IMPERDÍVEL", "OFERTA RELÂMPAGO"), images, seller, rating, delivery line, shipping price, condition and sponsored flag. tabs lists the page's sections (Todas as ofertas, Ofertas relâmpago, Preços Imbatíveis, Outlet, Celulares…) with an id; pass one back as tab to read that section only. Without tab, the default section (Todas as ofertas). The sections change with Mercado Livre's campaigns. Returns the total as the page states it and has_next_page; Mercado Livre serves at most its first 1000 deals of a section. When Mercado Livre refuses this browser, the run fails with cause "blocked": run it again on a different browser, from Brazil.

### How do I automatically list Mercado Livre deals on mercadolivre.com.br?

Ask an AI agent connected to Reduck to run reduck/mercadolivre.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercadolivre.com.br/list_deals

### Is there a mercadolivre.com.br API to list Mercado Livre deals?

You do not need one. "List Mercado Livre deals" drives the real mercadolivre.com.br pages in a browser, so it works whether or not mercadolivre.com.br offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, has_next_page, total_results.

### Do I need to be logged in to mercadolivre.com.br?

No. It only uses pages of mercadolivre.com.br that are reachable without signing in.

### Does it change anything on mercadolivre.com.br, or only read data?

It only reads. It looks things up on mercadolivre.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mercadolivre.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mercadolivre.com.br/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mercadolivre.com.br/list_deals
