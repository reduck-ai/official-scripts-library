# Get ASUS store product

Automatically get ASUS store product on asus.com. Read one product page of an ASUS country store (www.asus.com or rog.asus.com) from its URL, as returned by search-products or list_deals. It serves the stores of us, uk, de, fr, nl, it, es, be-nl, be-fr, pt, fi, pl, se, dk, cz, hu and ro: the URL names the store, and country reads the same product in another country's store (the shopper's country). Returns product id, name, model name, brand, description, breadcrumbs, store price and regular price with the text the page shows, currency, the saving, in EU stores the lowest price of the 30 days before a promotion, the price label, the store's button and link, the stock status the page declares, every picture by colour, the page's tabs (overview, tech specs, support…), and the awards and video reviews the page shows. The page shows no delivery, condition or rating, and only ROG pages show a stock line: the fields it does not show are null (customer reviews are in get-product-reviews). A product with no store price in that country has price null. It also reads ROG product pages (rog.asus.com): the price, stock line and first picture are those of one configuration, named by part_number or by the end of the URL, and configurations lists the others.

- Site: asus.com
- Address: `reduck/asus.com/get-product`
- Updated: 2026-12-27 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asus.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asus.com/get-product
```

## Input

- `url` (string, required): The product page URL on www.asus.com or rog.asus.com, in any of the country stores below, for example the url of a search-products item. A tab of the page (techspec, gallery…) is read as its product. The part number at the end of a ROG URL (#90NR0PG1-M00850) names the configuration to read.
- `country` (string, optional): The ASUS store to read the product in, by the code of its country site: us (United States), uk (United Kingdom), de (Germany), fr (France), nl (Netherlands), it (Italy), es (Spain), be-nl and be-fr (Belgium, in Dutch or in French), pt (Portugal), fi (Finland), pl (Poland), se (Sweden), dk (Denmark), cz (Czech Republic), hu (Hungary), ro (Romania). Omit it to read the store of the URL. Give it to see the same product in the shopper's country store.
- `part_number` (string, optional): The configuration to read on a rog.asus.com page, by its part number or the product_id of a search-products item (90NR0PG1-M00850, R_90NR0PG1-M00850). Omit it to read the one that the URL names, else the one whose price the page shows first. configurations lists them.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `colors` (array, required)
- `images` (array, required)
- `country` (string, required)
- `product_id` (string, required)
- `awards_and_reviews` (array, required)
- `name` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): ASUS Store price (starting at), null when the store shows none. On a ROG page, the price of part_number.
- `coupon` (string | null, optional): What the shopper must do to pay less than price. The product pages show none, so it is null: the saving in discount_label is already in price.
- `rating` (number | null, optional)
- `buy_url` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional): The delivery place the page names. The product pages name none, so it is null: the price is that of the store of country.
- `condition` (string | null, optional)
- `buy_status` (string | null, optional): The store's button, for example Buy, Notify me or See options.
- `list_price` (number | null, optional): The struck price, when the store shows one above the price.
- `model_name` (string | null, optional)
- `price_text` (string | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `part_number` (string | null, optional): The configuration that the price, stock and first picture are for. Null on a www.asus.com page, which names none.
- `availability` (string | null, optional): The stock line of the configuration on a ROG page, for example In Stock. Null on a www.asus.com page, which shows none.
- `lowest_price` (number | null, optional): The lowest price of the 30 days before the promotion, which EU stores show beside a reduced price.
- `review_count` (integer | null, optional)
- `stock_status` (string | null, optional): As the page's product data declares it, for example InStock.
- `price_wording` (string | null, optional): The label beside the price, for example ASUS Store price starting at.
- `configurations` (array, optional): The configurations a ROG page lists. Empty on a www.asus.com page.
- `discount_label` (string | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_text` (string | null, optional)
- `lowest_price_label` (string | null, optional)

## FAQ

### What does "Get ASUS store product" do?

Read one product page of an ASUS country store (www.asus.com or rog.asus.com) from its URL, as returned by search-products or list_deals. It serves the stores of us, uk, de, fr, nl, it, es, be-nl, be-fr, pt, fi, pl, se, dk, cz, hu and ro: the URL names the store, and country reads the same product in another country's store (the shopper's country). Returns product id, name, model name, brand, description, breadcrumbs, store price and regular price with the text the page shows, currency, the saving, in EU stores the lowest price of the 30 days before a promotion, the price label, the store's button and link, the stock status the page declares, every picture by colour, the page's tabs (overview, tech specs, support…), and the awards and video reviews the page shows. The page shows no delivery, condition or rating, and only ROG pages show a stock line: the fields it does not show are null (customer reviews are in get-product-reviews). A product with no store price in that country has price null. It also reads ROG product pages (rog.asus.com): the price, stock line and first picture are those of one configuration, named by part_number or by the end of the URL, and configurations lists the others.

### How do I automatically get ASUS store product on asus.com?

Ask an AI agent connected to Reduck to run reduck/asus.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asus.com/get-product

### Is there a asus.com API to get ASUS store product?

You do not need one. "Get ASUS store product" drives the real asus.com pages in a browser, so it works whether or not asus.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country, part_number.

### What does it return?

It returns url, name, tabs, brand, price, colors, coupon, images, rating, buy_url, country, currency, delivery, ships_to, condition, buy_status, list_price, model_name, price_text, product_id, breadcrumbs, description, part_number, availability, lowest_price, review_count, stock_status, price_wording, configurations, discount_label, shipping_price, list_price_text, awards_and_reviews, lowest_price_label.

### Do I need to be logged in to asus.com?

No. It only uses pages of asus.com that are reachable without signing in.

### Does it change anything on asus.com, or only read data?

It only reads. It looks things up on asus.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asus.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asus.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asus.com/get-product
