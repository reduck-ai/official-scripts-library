# List Argos deals

Automatically list Argos deals on argos.co.uk. List the products Argos (argos.co.uk) sells on offer, one page of 60 at a time: by default its list of all offers, or one of its current deals lists (sale, top deals, clearance) by the id from tabs. Each product has its product number, name, link, brand, price and regular price in pounds sterling, offer text, rating, review count, image, and the collection and delivery line of its card with the delivery cost. Takes the site's sort orders and the filters it offers for the list (category, seller, offers and clearance, brand, price range, customer rating). Returns the deals lists in tabs and the filters in facets. Stock and delivery dates need a postcode, so they are not given. The lists of the menu change with Argos's sales: take a tab id from a recent call.

- Site: argos.co.uk
- Address: `reduck/argos.co.uk/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/argos.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/argos.co.uk/list_deals
```

## Input

- `tab` (string, optional): The id of a deals list from tabs of an earlier call. Omit for all offers.
- `page` (integer, optional): Result page, 60 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (the default), price_asc, price_desc, rating (customer rating), newest (new in).
- `filters` (array, optional): Filters, each as field:value exactly as the filter of a value in facets gives it, for example "offers and clearance:specialoffer" or "category:798595". Values of one field are alternatives; different fields all apply.

## Output

- `tab` (string, required): The id of the deals list read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The deals lists of the site: all offers first, then the lists of the header's Trending menu. Pass an id back as tab.
- `deals` (array, required): Products of this page of the list, in the site's order. Empty when the list has none.
- `facets` (array, required): The filters the site offers for this list (category, seller, offers and clearance, brand, price ranges, customer rating), with the filter string to pass back in filters.
- `currency` (string, required): The currency of price, as a code: GBP.
- `page_count` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "List Argos deals" do?

List the products Argos (argos.co.uk) sells on offer, one page of 60 at a time: by default its list of all offers, or one of its current deals lists (sale, top deals, clearance) by the id from tabs. Each product has its product number, name, link, brand, price and regular price in pounds sterling, offer text, rating, review count, image, and the collection and delivery line of its card with the delivery cost. Takes the site's sort orders and the filters it offers for the list (category, seller, offers and clearance, brand, price range, customer rating). Returns the deals lists in tabs and the filters in facets. Stock and delivery dates need a postcode, so they are not given. The lists of the menu change with Argos's sales: take a tab id from a recent call.

### How do I automatically list Argos deals on argos.co.uk?

Ask an AI agent connected to Reduck to run reduck/argos.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/argos.co.uk/list_deals

### Is there a argos.co.uk API to list Argos deals?

You do not need one. "List Argos deals" drives the real argos.co.uk pages in a browser, so it works whether or not argos.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, page, tabs, deals, facets, currency, page_count, has_next_page, total_results.

### Do I need to be logged in to argos.co.uk?

No. It only uses pages of argos.co.uk that are reachable without signing in.

### Does it change anything on argos.co.uk, or only read data?

It only reads. It looks things up on argos.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/argos.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/argos.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/argos.co.uk/list_deals
