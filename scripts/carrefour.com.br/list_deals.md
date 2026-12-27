# List Carrefour Brazil deals

Automatically list Carrefour Brazil deals on carrefour.com.br. List the products of Carrefour Brazil's offers of the week ("Ofertas da Semana", in the main menu of carrefour.com.br), one page of 15 at a time, in the site's order. tabs lists the offers page and its departments (for example Eletrodomésticos, Pneus), each with its id; pass one back as tab to read that section only. Each deal has its SKU id and link (Get Carrefour Brazil product takes either), name, brand, price in reais (the Pix price the card shows first), the struck-through price when the card shows one, the Pix discount and the card price, installments, picture, badges, seller and availability. Many offers only lower the Pix price: list_price is then null, and pix_discount_percent and card_price give the reduction. Pass next_cursor back as cursor for the next page; it is null on the last page. With zipCode, a Brazilian postcode (CEP), the offers are those of that place. The sections change with the store's offers: an unknown tab is refused with the list of the ones online.

- Site: carrefour.com.br
- Address: `reduck/carrefour.com.br/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.com.br/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.com.br/list_deals
```

## Input

- `tab` (string, optional): A section, by its id from tabs. Omit for the whole offers page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `zipCode` (string, optional): A Brazilian postcode (CEP), for example 01310-100: the offers, their price and stock are then those for that place.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `ships_to` (string | null, required): The place the offers are for. Null without zipCode.
- `next_cursor` (integer | null, required)
- `total_count` (integer, required)

## FAQ

### What does "List Carrefour Brazil deals" do?

List the products of Carrefour Brazil's offers of the week ("Ofertas da Semana", in the main menu of carrefour.com.br), one page of 15 at a time, in the site's order. tabs lists the offers page and its departments (for example Eletrodomésticos, Pneus), each with its id; pass one back as tab to read that section only. Each deal has its SKU id and link (Get Carrefour Brazil product takes either), name, brand, price in reais (the Pix price the card shows first), the struck-through price when the card shows one, the Pix discount and the card price, installments, picture, badges, seller and availability. Many offers only lower the Pix price: list_price is then null, and pix_discount_percent and card_price give the reduction. Pass next_cursor back as cursor for the next page; it is null on the last page. With zipCode, a Brazilian postcode (CEP), the offers are those of that place. The sections change with the store's offers: an unknown tab is refused with the list of the ones online.

### How do I automatically list Carrefour Brazil deals on carrefour.com.br?

Ask an AI agent connected to Reduck to run reduck/carrefour.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.com.br/list_deals

### Is there a carrefour.com.br API to list Carrefour Brazil deals?

You do not need one. "List Carrefour Brazil deals" drives the real carrefour.com.br pages in a browser, so it works whether or not carrefour.com.br offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, zipCode.

### What does it return?

It returns tab, url, tabs, deals, currency, ships_to, next_cursor, total_count.

### Do I need to be logged in to carrefour.com.br?

No. It only uses pages of carrefour.com.br that are reachable without signing in.

### Does it change anything on carrefour.com.br, or only read data?

It only reads. It looks things up on carrefour.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.com.br/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.com.br/list_deals
