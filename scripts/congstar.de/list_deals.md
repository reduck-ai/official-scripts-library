# List congstar deals

Automatically list congstar deals on congstar.de. List the devices that congstar.de sells below their regular price: the lists of its offers page (smartphones, smartwatches and tablets with a discount), or every reduced device of the shop. The discount comes with a mobile tariff: each deal gives the total price of the device, its price without the discount, the badge in the shop's words, the tariff it depends on, and the monthly price of the device and the tariff together. tabs names the lists; pass the id of one as tab to read that list only. Without tab, the lists of the offers page are read; use the tab geraete for all reduced devices of the shop. The offers page also advertises tariffs without a device, which are not listed. A list with no reduced device returns empty.

- Site: congstar.de
- Address: `reduck/congstar.de/list_deals`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/congstar.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/congstar.de/list_deals
```

## Input

- `tab` (string, optional): A list of deals, by its id from tabs. Omit for the lists of the offers page; geraete is every reduced device of the shop.
- `tariff_id` (integer, optional): The tariff the prices are for, by its id from tariffs. Omit for the one the shop preselects.

## Output

- `tab` (string | null, required): The list that was asked for. Null for the whole offers page.
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tariff` (any, required): The tariff that every price of this answer depends on.
- `tariffs` (array, required): The tariffs the shop offers with its devices.

## FAQ

### What does "List congstar deals" do?

List the devices that congstar.de sells below their regular price: the lists of its offers page (smartphones, smartwatches and tablets with a discount), or every reduced device of the shop. The discount comes with a mobile tariff: each deal gives the total price of the device, its price without the discount, the badge in the shop's words, the tariff it depends on, and the monthly price of the device and the tariff together. tabs names the lists; pass the id of one as tab to read that list only. Without tab, the lists of the offers page are read; use the tab geraete for all reduced devices of the shop. The offers page also advertises tariffs without a device, which are not listed. A list with no reduced device returns empty.

### How do I automatically list congstar deals on congstar.de?

Ask an AI agent connected to Reduck to run reduck/congstar.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/congstar.de/list_deals

### Is there a congstar.de API to list congstar deals?

You do not need one. "List congstar deals" drives the real congstar.de pages in a browser, so it works whether or not congstar.de offers an API for this.

### What information do I need to provide?

Optional: tab, tariff_id.

### What does it return?

It returns tab, url, tabs, deals, tariff, tariffs.

### Do I need to be logged in to congstar.de?

No. It only uses pages of congstar.de that are reachable without signing in.

### Does it change anything on congstar.de, or only read data?

It only reads. It looks things up on congstar.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/congstar.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/congstar.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/congstar.de/list_deals
