# List Appliances Online deals

Automatically list Appliances Online deals on appliancesonline.com.au. List the products Appliances Online (appliancesonline.com.au, Australia) sells now below their RRP, from its deals pages, 24 a page by default: each product's id and link, model number, name, brand, price in Australian dollars, the RRP and the saving the shop writes beside the price, badges such as Lowest Price 90 Days, picture, rating and review count. Without a tab, it reads the shop's Deals page, which covers up to 1,000 products. tabs lists the deals pages of the moment (the current sale, TV deals, fridge deals, the lowest prices in 30 days): pass the id of one as tab to read it alone. Optional: the shop's sort orders (bestdeals gives the highest percentage off first), its filters (brand, category and the others it offers for the page) and a price range. The products of a deals page that show no RRP are left out. A page of a sale that is over fails with the cause bad_tab, or returns an empty list. The cards show no stock, delivery or offer terms: Get Appliances Online product gives them for a postcode.

- Site: appliancesonline.com.au
- Address: `reduck/appliancesonline.com.au/list_deals`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/appliancesonline.com.au/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/appliancesonline.com.au/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, e.g. category/deals/tv-deals. Omit it for the shop's Deals page.
- `page` (integer, optional)
- `sort` (string, optional): One of the shop's own orders: highest rated (its default), most popular, lowest price, highest price, best deals (highest percentage off RRP), brand A to Z, brand Z to A.
- `limit` (integer, optional): Keep it the same from one page to the next.
- `filters` (array, optional): Filters as id:value, taken from filters of an earlier call, e.g. Brand:Bosch or Finish Colour:White. For a filter with a minimum and a maximum, give a range: Width (mm):500-600. Two values of one filter give the products that have either.
- `maxPrice` (number, optional)
- `minPrice` (number, optional)

## Output

- `tab` (string | null, required): The name of the deals page read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `filters` (array, optional): The filters the shop offers for these products, with their values.

## FAQ

### What does "List Appliances Online deals" do?

List the products Appliances Online (appliancesonline.com.au, Australia) sells now below their RRP, from its deals pages, 24 a page by default: each product's id and link, model number, name, brand, price in Australian dollars, the RRP and the saving the shop writes beside the price, badges such as Lowest Price 90 Days, picture, rating and review count. Without a tab, it reads the shop's Deals page, which covers up to 1,000 products. tabs lists the deals pages of the moment (the current sale, TV deals, fridge deals, the lowest prices in 30 days): pass the id of one as tab to read it alone. Optional: the shop's sort orders (bestdeals gives the highest percentage off first), its filters (brand, category and the others it offers for the page) and a price range. The products of a deals page that show no RRP are left out. A page of a sale that is over fails with the cause bad_tab, or returns an empty list. The cards show no stock, delivery or offer terms: Get Appliances Online product gives them for a postcode.

### How do I automatically list Appliances Online deals on appliancesonline.com.au?

Ask an AI agent connected to Reduck to run reduck/appliancesonline.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/appliancesonline.com.au/list_deals

### Is there a appliancesonline.com.au API to list Appliances Online deals?

You do not need one. "List Appliances Online deals" drives the real appliancesonline.com.au pages in a browser, so it works whether or not appliancesonline.com.au offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit, filters, maxPrice, minPrice.

### What does it return?

It returns tab, url, page, tabs, deals, total, filters, currency, has_next_page.

### Do I need to be logged in to appliancesonline.com.au?

No. It only uses pages of appliancesonline.com.au that are reachable without signing in.

### Does it change anything on appliancesonline.com.au, or only read data?

It only reads. It looks things up on appliancesonline.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/appliancesonline.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/appliancesonline.com.au/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/appliancesonline.com.au/list_deals
