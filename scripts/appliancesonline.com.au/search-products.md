# Search Appliances Online products

Automatically search Appliances Online products on appliancesonline.com.au. Search Appliances Online (appliancesonline.com.au, Australian home appliances, TVs and electronics) by free text or model number, with the shop's sort orders, its filters (brand, type, size, colour and the others it offers for the search) and a price range. Each product has its id and link (Get Appliances Online product takes either), model number, name, brand, price in Australian dollars, the RRP and the saving when the shop writes them beside the price, badges such as Lowest Price 90 Days, picture, rating and review count. For many words (fridge, bosch washing machine) the shop opens a category or brand page instead of results: its products are returned and redirected_to names it. A few of these pages (oven, air conditioner) offer no sort, filter or price range: a search that asks for one then fails with the cause no_filters and gives more precise words to search. zipCode, an Australian postcode, sets the place that ships_to names: a region lacks a few products of the others, and prices are the same. The cards show no stock, delivery or offer terms: Get Appliances Online product gives them for a postcode. A search with no match returns an empty list.

- Site: appliancesonline.com.au
- Address: `reduck/appliancesonline.com.au/search-products`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/appliancesonline.com.au/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/appliancesonline.com.au/search-products
```

## Input

- `query` (string, required): The words to search, e.g. bosch dishwasher, or a model number.
- `page` (integer, optional)
- `sort` (string, optional): One of the shop's own orders: highest rated (its default), most popular, lowest price, highest price, best deals (highest percentage off RRP), brand A to Z, brand Z to A.
- `limit` (integer, optional): Keep it the same from one page to the next.
- `filters` (array, optional): Filters as id:value, taken from filters of an earlier call, e.g. Brand:Bosch or Finish Colour:White. For a filter with a minimum and a maximum, give a range: Width (mm):500-600. Two values of one filter give the products that have either.
- `zipCode` (string, optional): An Australian postcode (3000), set as the shop's postcode box does, with the first suburb it suggests. Without it, the shop's lists for Sydney.
- `maxPrice` (number, optional)
- `minPrice` (number, optional)

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `filters` (array, required): The filters the shop offers for these products, with their values. Empty for a page that has none.
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `redirected_to` (string | null, optional): The name of the category, brand or other page the shop opens for this search, whose products are then returned. Null for a list of results.

## FAQ

### What does "Search Appliances Online products" do?

Search Appliances Online (appliancesonline.com.au, Australian home appliances, TVs and electronics) by free text or model number, with the shop's sort orders, its filters (brand, type, size, colour and the others it offers for the search) and a price range. Each product has its id and link (Get Appliances Online product takes either), model number, name, brand, price in Australian dollars, the RRP and the saving when the shop writes them beside the price, badges such as Lowest Price 90 Days, picture, rating and review count. For many words (fridge, bosch washing machine) the shop opens a category or brand page instead of results: its products are returned and redirected_to names it. A few of these pages (oven, air conditioner) offer no sort, filter or price range: a search that asks for one then fails with the cause no_filters and gives more precise words to search. zipCode, an Australian postcode, sets the place that ships_to names: a region lacks a few products of the others, and prices are the same. The cards show no stock, delivery or offer terms: Get Appliances Online product gives them for a postcode. A search with no match returns an empty list.

### How do I automatically search Appliances Online products on appliancesonline.com.au?

Ask an AI agent connected to Reduck to run reduck/appliancesonline.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/appliancesonline.com.au/search-products

### Is there a appliancesonline.com.au API to search Appliances Online products?

You do not need one. "Search Appliances Online products" drives the real appliancesonline.com.au pages in a browser, so it works whether or not appliancesonline.com.au offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode, maxPrice, minPrice.

### What does it return?

It returns url, page, items, query, total, filters, currency, has_next_page, redirected_to.

### Do I need to be logged in to appliancesonline.com.au?

No. It only uses pages of appliancesonline.com.au that are reachable without signing in.

### Does it change anything on appliancesonline.com.au, or only read data?

It only reads. It looks things up on appliancesonline.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/appliancesonline.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/appliancesonline.com.au/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/appliancesonline.com.au/search-products
