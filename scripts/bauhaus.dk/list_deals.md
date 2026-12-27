# List BAUHAUS Denmark deals

Automatically list BAUHAUS Denmark deals on bauhaus.dk. List the products on offer at bauhaus.dk, one page of 40 at a time, from the places its "Aktuelle tilbud" page links to: each main category kept to its products on offer (Maskiner, Haven, Bad & VVS…), plus Restsalg (clearance). Returns these places in tabs, each with its name and an id; pass an id back as tab to read that place, else the first place of the offers page is read. Each deal has its name, URL, price in DKK, the price before the discount (Normalpris, or the lowest price of the last 30 days when the card shows a saving), the saving label, the badge (Kampagne, Restsalg, Specialtilbud…), picture, rating on 5 and the online and store stock lines. A product on offer can show no earlier price; then list_price is null. A tab that is not in tabs is refused.

- Site: bauhaus.dk
- Address: `reduck/bauhaus.dk/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.dk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.dk/list_deals
```

## Input

- `tab` (string, optional): The id of a place, from tabs.
- `page` (integer, optional)

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `url` (string, optional)
- `page` (integer, optional)
- `currency` (string, optional)

## FAQ

### What does "List BAUHAUS Denmark deals" do?

List the products on offer at bauhaus.dk, one page of 40 at a time, from the places its "Aktuelle tilbud" page links to: each main category kept to its products on offer (Maskiner, Haven, Bad & VVS…), plus Restsalg (clearance). Returns these places in tabs, each with its name and an id; pass an id back as tab to read that place, else the first place of the offers page is read. Each deal has its name, URL, price in DKK, the price before the discount (Normalpris, or the lowest price of the last 30 days when the card shows a saving), the saving label, the badge (Kampagne, Restsalg, Specialtilbud…), picture, rating on 5 and the online and store stock lines. A product on offer can show no earlier price; then list_price is null. A tab that is not in tabs is refused.

### How do I automatically list BAUHAUS Denmark deals on bauhaus.dk?

Ask an AI agent connected to Reduck to run reduck/bauhaus.dk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.dk/list_deals

### Is there a bauhaus.dk API to list BAUHAUS Denmark deals?

You do not need one. "List BAUHAUS Denmark deals" drives the real bauhaus.dk pages in a browser, so it works whether or not bauhaus.dk offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency.

### Do I need to be logged in to bauhaus.dk?

No. It only uses pages of bauhaus.dk that are reachable without signing in.

### Does it change anything on bauhaus.dk, or only read data?

It only reads. It looks things up on bauhaus.dk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.dk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.dk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.dk/list_deals
