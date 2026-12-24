# List Leroy Merlin Brazil deals

Automatically list Leroy Merlin Brazil deals on leroymerlin.com.br. List the products of Leroy Merlin Brazil's deals page, Ofertas Imperdíveis (the Ofertas link of the site's menu), in the site's order. tabs lists the department chips the page offers now (Climatização, Ferramentas, Pintura...), each with an id, and tab reads one of them; without it, the script reads the selection the page opens on. Each deal has its code and link (Get Leroy Merlin Brazil product takes either), name, picture, price and struck-through price in reais, the offer badge ("OFERTA -24%"), the payment condition ("à vista") and the installments line. The page mixes reduced products with products at their regular price: list_price is null on the latter. Texts are in Portuguese.

- Site: leroymerlin.com.br
- Address: `reduck/leroymerlin.com.br/list_deals`
- Updated: 2026-12-20 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/leroymerlin.com.br/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/leroymerlin.com.br/list_deals
```

## Input

- `tab` (string, optional): The id of a tab from tabs, for example ferramentas or pintura. Default: ofertas-imperdiveis, the selection the page opens on.

## Output

- `tab` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required): BRL.

## FAQ

### What does "List Leroy Merlin Brazil deals" do?

List the products of Leroy Merlin Brazil's deals page, Ofertas Imperdíveis (the Ofertas link of the site's menu), in the site's order. tabs lists the department chips the page offers now (Climatização, Ferramentas, Pintura...), each with an id, and tab reads one of them; without it, the script reads the selection the page opens on. Each deal has its code and link (Get Leroy Merlin Brazil product takes either), name, picture, price and struck-through price in reais, the offer badge ("OFERTA -24%"), the payment condition ("à vista") and the installments line. The page mixes reduced products with products at their regular price: list_price is null on the latter. Texts are in Portuguese.

### How do I automatically list Leroy Merlin Brazil deals on leroymerlin.com.br?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.com.br/list_deals

### Is there a leroymerlin.com.br API to list Leroy Merlin Brazil deals?

You do not need one. "List Leroy Merlin Brazil deals" drives the real leroymerlin.com.br pages in a browser, so it works whether or not leroymerlin.com.br offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, tabs, deals, currency.

### Do I need to be logged in to leroymerlin.com.br?

No. It only uses pages of leroymerlin.com.br that are reachable without signing in.

### Does it change anything on leroymerlin.com.br, or only read data?

It only reads. It looks things up on leroymerlin.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.com.br/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/leroymerlin.com.br/list_deals
