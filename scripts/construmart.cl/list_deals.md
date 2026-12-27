# List Construmart deals

Automatically list Construmart deals on construmart.cl. List the products of a deals page of construmart.cl (Chile, building materials and tools), 20 at a time: SKU, name, link, brand, price, price before the discount, discount label and pictures. By default it reads Precios Imperdibles, the main deals page; tabs gives the other deals and selection pages that the home page links now, and tab reads one of them by its id. The site also puts some products at their regular price on its deals pages: list_price is null for them, and set for each reduced one. Prices and stock depend on the Construmart shop: store picks one (LA FLORIDA, in Santiago, by default), and ships_to names it. Prices are in Chilean pesos. A page past the last one returns no deals.

- Site: construmart.cl
- Address: `reduck/construmart.cl/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/construmart.cl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/construmart.cl/list_deals
```

## Input

- `tab` (string, optional): The deals page to read, by its id from tabs. Omit for Precios Imperdibles, the main one.
- `page` (integer, optional): The page of the deals page, from 1. A page has 20 products.
- `store` (string, optional): The Construmart shop whose prices and stock to show, by its name in the site's shop picker. Construmart shows no price without one. One of: LAS REJAS, LAS CONDES, LA FLORIDA, BUIN ERRAZURIZ, BUIN RODRIGUEZ, MELIPILLA, CAMINO MELIPILLA, COLINA, DEPARTAMENTAL, PEÑAFLOR (Santiago region), ARICA, IQUIQUE, ANTOFAGASTA, CALAMA, COPIAPO, OVALLE, LA SERENA, EL BELLOTO, LLO-LLEO, RANCAGUA, LINARES, CURICO, MOLINA, TALCA, CHILLAN, LOS ANGELES, TALCAHUANO, HUALPÉN, SAN PEDRO DE LA PAZ, TEMUCO, OSORNO, PUERTO MONTT.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The deals and selection pages that the home page links now.
- `deals` (array, required): The products of the deals page, in its order. The site also puts some at their regular price there: their list_price is null.
- `store` (string, required)
- `heading` (string, required)
- `has_next_page` (boolean, required)
- `total_products` (integer | null, required): The number of products the deals page counts.

## FAQ

### What does "List Construmart deals" do?

List the products of a deals page of construmart.cl (Chile, building materials and tools), 20 at a time: SKU, name, link, brand, price, price before the discount, discount label and pictures. By default it reads Precios Imperdibles, the main deals page; tabs gives the other deals and selection pages that the home page links now, and tab reads one of them by its id. The site also puts some products at their regular price on its deals pages: list_price is null for them, and set for each reduced one. Prices and stock depend on the Construmart shop: store picks one (LA FLORIDA, in Santiago, by default), and ships_to names it. Prices are in Chilean pesos. A page past the last one returns no deals.

### How do I automatically list Construmart deals on construmart.cl?

Ask an AI agent connected to Reduck to run reduck/construmart.cl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/construmart.cl/list_deals

### Is there a construmart.cl API to list Construmart deals?

You do not need one. "List Construmart deals" drives the real construmart.cl pages in a browser, so it works whether or not construmart.cl offers an API for this.

### What information do I need to provide?

Optional: tab, page, store.

### What does it return?

It returns tab, url, page, tabs, deals, store, heading, has_next_page, total_products.

### Do I need to be logged in to construmart.cl?

No. It only uses pages of construmart.cl that are reachable without signing in.

### Does it change anything on construmart.cl, or only read data?

It only reads. It looks things up on construmart.cl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/construmart.cl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/construmart.cl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/construmart.cl/list_deals
