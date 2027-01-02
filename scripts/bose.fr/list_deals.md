# List Bose France deals

Automatically list Bose France deals on bose.fr. List the products on the deals pages of Bose's French store (bose.fr): the sale pages its menu links (Offres spéciales) and its certified refurbished page (Remis à neuf). Returns the deals pages found in the menu in tabs (pass one id back as tab; without it the first sale page is read), and each product the page shows with its name, product id, variant id and color, URL, price in euros, price before the discount when the store crosses one out, badges, coupon, stock, condition and picture. The store often marks a deal with a badge only, with no price before the discount: list_price is then null. A deals page with no product returns deals empty.

- Site: bose.fr
- Address: `reduck/bose.fr/list_deals`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bose.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bose.fr/list_deals
```

## Input

- `tab` (string, optional): Deals page to read, by its id from tabs (e.g. sale, refurbished). Default: the first sale page of the menu.

## Output

- `tab` (string, required): Id of the deals page read.
- `url` (string, required): URL of the deals page read.
- `tabs` (array, required): The deals pages the store's menu links.
- `deals` (array, required): Products of the page in page order. Empty when it shows none.

## FAQ

### What does "List Bose France deals" do?

List the products on the deals pages of Bose's French store (bose.fr): the sale pages its menu links (Offres spéciales) and its certified refurbished page (Remis à neuf). Returns the deals pages found in the menu in tabs (pass one id back as tab; without it the first sale page is read), and each product the page shows with its name, product id, variant id and color, URL, price in euros, price before the discount when the store crosses one out, badges, coupon, stock, condition and picture. The store often marks a deal with a badge only, with no price before the discount: list_price is then null. A deals page with no product returns deals empty.

### How do I automatically list Bose France deals on bose.fr?

Ask an AI agent connected to Reduck to run reduck/bose.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.fr/list_deals

### Is there a bose.fr API to list Bose France deals?

You do not need one. "List Bose France deals" drives the real bose.fr pages in a browser, so it works whether or not bose.fr offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to bose.fr?

No. It only uses pages of bose.fr that are reachable without signing in.

### Does it change anything on bose.fr, or only read data?

It only reads. It looks things up on bose.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bose.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bose.fr/list_deals
