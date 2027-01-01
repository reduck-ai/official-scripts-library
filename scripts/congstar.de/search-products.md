# Search congstar products

Automatically search congstar products on congstar.de. Search the devices that congstar.de sells with a mobile tariff: smartphones, tablets, smartwatches and headphones. The shop has no product search of its own, so the words of the query are looked up in the shop's full device list (name, brand, category, colour, memory); every word must match, and a search with no match returns an empty list. Omit query to get the whole list. Optional: the filters of the device list (category, manufacturer, property), its sort orders, and the tariff the prices are for. Every device is sold with a tariff: price is the total for the device alone, price_condition names the tariff it depends on, and monthly_price is what the shopper pays each month for the device and the tariff together. When the query names a colour or a memory size, the price is the one of that variant; otherwise it is the cheapest variant, as the shop shows it.

- Site: congstar.de
- Address: `reduck/congstar.de/search-products`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/congstar.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/congstar.de/search-products
```

## Input

- `sort` (string, optional): The shop's sort orders: popularity, lowest or highest monthly price.
- `limit` (integer, optional): Maximum number of devices to return.
- `query` (string, optional): Words to look for, for example "iphone 17" or "galaxy s26 ultra 512 gb". Omit for the whole device list.
- `category` (array, optional): Device categories of the shop's filter, for example Handy, Tablet, Wearable, Gadget. The output lists them in filters.
- `property` (array, optional): Properties of the shop's filter, for example "5G-fähig", "eSIM-fähig", "neu" or "neuwertig" (refurbished). A device must have all of them.
- `tariff_id` (integer, optional): The tariff the prices are for, by its id from tariffs. Omit for the one the shop preselects.
- `manufacturer` (array, optional): Manufacturers of the shop's filter, for example Apple or Samsung.

## Output

- `url` (string, required)
- `items` (array, required)
- `tariff` (any, required): The tariff that every price of this answer depends on.
- `filters` (object, required): The values each filter takes.
- `tariffs` (array, required): The tariffs the shop offers with its devices.
- `total_results` (integer, required): Devices that match, before limit.

## FAQ

### What does "Search congstar products" do?

Search the devices that congstar.de sells with a mobile tariff: smartphones, tablets, smartwatches and headphones. The shop has no product search of its own, so the words of the query are looked up in the shop's full device list (name, brand, category, colour, memory); every word must match, and a search with no match returns an empty list. Omit query to get the whole list. Optional: the filters of the device list (category, manufacturer, property), its sort orders, and the tariff the prices are for. Every device is sold with a tariff: price is the total for the device alone, price_condition names the tariff it depends on, and monthly_price is what the shopper pays each month for the device and the tariff together. When the query names a colour or a memory size, the price is the one of that variant; otherwise it is the cheapest variant, as the shop shows it.

### How do I automatically search congstar products on congstar.de?

Ask an AI agent connected to Reduck to run reduck/congstar.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/congstar.de/search-products

### Is there a congstar.de API to search congstar products?

You do not need one. "Search congstar products" drives the real congstar.de pages in a browser, so it works whether or not congstar.de offers an API for this.

### What information do I need to provide?

Optional: sort, limit, query, category, property, tariff_id, manufacturer.

### What does it return?

It returns url, items, tariff, filters, tariffs, total_results.

### Do I need to be logged in to congstar.de?

No. It only uses pages of congstar.de that are reachable without signing in.

### Does it change anything on congstar.de, or only read data?

It only reads. It looks things up on congstar.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/congstar.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/congstar.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/congstar.de/search-products
