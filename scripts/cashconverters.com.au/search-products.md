# Search Cash Converters Australia products

Automatically search Cash Converters Australia products on cashconverters.com.au. Search the second-hand items that Cash Converters Australia (cashconverters.com.au: phones, jewellery, gaming, tools, instruments and more) sells online, by free text, with the site's sorts and filters: price range, category, state or store that holds the item, on sale, luxury, pictures, certificates, and the attributes of the results (Brand, Colour, Condition, Model Name, Delivery Options...). Returns one page of 24: query, page, total_results, has_next_page, currency (AUD), filter_groups (the attribute filters the site offers for this search), categories (the categories the site suggests for it, with their ids) and items (id, url, name, price, list_price (the "was" price the card strikes through), coupon, currency, images, availability, rating, review_count, condition, condition_grade (1-5 dots, null when not graded), shipping_price, delivery (the card's postage line, such as "+ $9.75 Postage", "Free Postage", or "+ Shipping" when the store quotes it on request), ships_to, item_type, category, brand, store, has_authenticity_certificate). An item that can only be collected in its store has the availability "Pickup Only" and no delivery. Every item is a single used item, so rating and review_count are always null; the card shows no condition words, which Get Cash Converters Australia product gives. An empty list means the site found no match. An attribute filter the site does not offer for the search fails with an error that lists those it offers. Postage is one Australia-wide price per item: the site has no postcode or country picker.

- Site: cashconverters.com.au
- Address: `reduck/cashconverters.com.au/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cashconverters.com.au/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cashconverters.com.au/search-products
```

## Input

- `query` (string, required): Free-text search query. An item number finds that item.
- `page` (integer, optional): Result page, 24 items a page.
- `sort` (string, optional): Sort order: default (best match), newest (newest listed), price (low to high), price,desc (high to low), name (title A-Z), name,desc (title Z-A), condition,desc (best condition first), markdown,desc (biggest markdown first).
- `luxury` (boolean, optional): Keep only the luxury items.
- `states` (array, optional): Keep the items held by the stores of these states.
- `stores` (array, optional): Keep the items held by these stores, each as state:store name, with the name exactly as the site writes it in store, e.g. NSW:Blacktown.
- `filters` (array, optional): Attribute filters, each as group:value, with a group of filter_groups and a value as the site writes it, e.g. "Brand:Apple", "Colour:Black", "Condition:5" (1 to 5 dots), "Item Type:Apple iPhone", "Delivery Options:Free Postage Australia Wide". Values of one group are alternatives; different groups all apply.
- `on_sale` (boolean, optional): Keep only the items on sale (the site's "Is on sale" filter).
- `category` (string, optional): Category id, from categories of an earlier search, e.g. 1073741957 (Apple iPhone).
- `price_max` (integer, optional): Maximum price, in Australian dollars.
- `price_min` (integer, optional): Minimum price, in Australian dollars.
- `has_pictures` (boolean, optional): Keep only the items with pictures.
- `has_valuation_certificate` (boolean, optional): Keep only the items with a valuation certificate.
- `has_authenticity_certificate` (boolean, optional): Keep only the items with an authenticity certificate.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): AUD: the currency of every price.
- `categories` (array, required): The categories the site suggests above the results.
- `filter_groups` (array, required): The attribute filters the site offers for this search, for the filters input.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): The count of results the site gives for the search.

## FAQ

### What does "Search Cash Converters Australia products" do?

Search the second-hand items that Cash Converters Australia (cashconverters.com.au: phones, jewellery, gaming, tools, instruments and more) sells online, by free text, with the site's sorts and filters: price range, category, state or store that holds the item, on sale, luxury, pictures, certificates, and the attributes of the results (Brand, Colour, Condition, Model Name, Delivery Options...). Returns one page of 24: query, page, total_results, has_next_page, currency (AUD), filter_groups (the attribute filters the site offers for this search), categories (the categories the site suggests for it, with their ids) and items (id, url, name, price, list_price (the "was" price the card strikes through), coupon, currency, images, availability, rating, review_count, condition, condition_grade (1-5 dots, null when not graded), shipping_price, delivery (the card's postage line, such as "+ $9.75 Postage", "Free Postage", or "+ Shipping" when the store quotes it on request), ships_to, item_type, category, brand, store, has_authenticity_certificate). An item that can only be collected in its store has the availability "Pickup Only" and no delivery. Every item is a single used item, so rating and review_count are always null; the card shows no condition words, which Get Cash Converters Australia product gives. An empty list means the site found no match. An attribute filter the site does not offer for the search fails with an error that lists those it offers. Postage is one Australia-wide price per item: the site has no postcode or country picker.

### How do I automatically search Cash Converters Australia products on cashconverters.com.au?

Ask an AI agent connected to Reduck to run reduck/cashconverters.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashconverters.com.au/search-products

### Is there a cashconverters.com.au API to search Cash Converters Australia products?

You do not need one. "Search Cash Converters Australia products" drives the real cashconverters.com.au pages in a browser, so it works whether or not cashconverters.com.au offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, luxury, states, stores, filters, on_sale, category, price_max, price_min, has_pictures, has_valuation_certificate, has_authenticity_certificate.

### What does it return?

It returns page, items, query, currency, categories, filter_groups, has_next_page, total_results.

### Do I need to be logged in to cashconverters.com.au?

No. It only uses pages of cashconverters.com.au that are reachable without signing in.

### Does it change anything on cashconverters.com.au, or only read data?

It only reads. It looks things up on cashconverters.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cashconverters.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashconverters.com.au/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cashconverters.com.au/search-products
