# List Huawei Mexico store deals

Automatically list Huawei Mexico store deals on consumer.huawei.com. Lists the products that the Huawei Mexico online store (consumer.huawei.com/mx/offer) shows below their regular price: each product's link, product id, SKU, name, subtitle, badge (for example "Nuevo"), price and crossed-out regular price in Mexican pesos, the installment line and the card picture. Without a tab it reads the store's home page; with a tab id from tabs (telefonos, wearables, tablets, audio, routers) it reads that category of the store. Callers run it on a cloud browser that browses from the Americas. deals is empty when the page shows no reduced product.

- Site: consumer.huawei.com
- Address: `reduck/consumer.huawei.com/list_deals`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/consumer.huawei.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/consumer.huawei.com/list_deals
```

## Input

- `tab` (string, optional): A category of the store, by its id from tabs (telefonos, wearables, tablets, audio, routers). Omit for the store's home page.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)

## FAQ

### What does "List Huawei Mexico store deals" do?

Lists the products that the Huawei Mexico online store (consumer.huawei.com/mx/offer) shows below their regular price: each product's link, product id, SKU, name, subtitle, badge (for example "Nuevo"), price and crossed-out regular price in Mexican pesos, the installment line and the card picture. Without a tab it reads the store's home page; with a tab id from tabs (telefonos, wearables, tablets, audio, routers) it reads that category of the store. Callers run it on a cloud browser that browses from the Americas. deals is empty when the page shows no reduced product.

### How do I automatically list Huawei Mexico store deals on consumer.huawei.com?

Ask an AI agent connected to Reduck to run reduck/consumer.huawei.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumer.huawei.com/list_deals

### Is there a consumer.huawei.com API to list Huawei Mexico store deals?

You do not need one. "List Huawei Mexico store deals" drives the real consumer.huawei.com pages in a browser, so it works whether or not consumer.huawei.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, currency.

### Do I need to be logged in to consumer.huawei.com?

No. It only uses pages of consumer.huawei.com that are reachable without signing in.

### Does it change anything on consumer.huawei.com, or only read data?

It only reads. It looks things up on consumer.huawei.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/consumer.huawei.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumer.huawei.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/consumer.huawei.com/list_deals
