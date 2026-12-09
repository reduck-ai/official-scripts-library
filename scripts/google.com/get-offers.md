# Get Google Shopping offers

Automatically get Google Shopping offers on google.com. Get one Google Shopping product with the offer of each store that sells it, its price history and its reviews.

- Site: google.com
- Address: `reduck/google.com/get-offers`
- Updated: 2026-12-08 (v11)
- Author: Reduck AI (reduck)

## About

Use it to find the best offer for a product and to see if its price is high or low. You get the offer of each store with price, shipping, condition, delivery and returns, plus Google's typical price range and the reviews. First search for the product with Search Google Shopping products, then pass the same search. Google can change the results between two loads: if the product is gone, search again. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/google.com/get-offers`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/google.com/get-offers
```

## Input

- `query` (string, required): The query of the Google Shopping search that gave the product_id.
- `product_id` (string, required): items[].product_id of Search Google Shopping offers.
- `gl` (string, optional): The country of that search.
- `hl` (string, optional): The language of that search.
- `shoprs` (string, optional): The shoprs of that search, when it had one.
- `catalog_id` (string, optional): items[].catalog_id of the same card, when it has one. When Google shows the product under another card, that card is opened.
- `max_offers` (integer, optional): The most offers to read. Google lists the big stores first, then marketplace sellers, 10 a page, and a product can have hundreds of offers.

## Output

- `name` (string | null, required)
- `price` (number | null, required): The price Google shows for the product: the price of its first offer, the one the panel lists first and the search card shows. It is not always the lowest: compare the prices in offers for that. Null when that offer shows no price.
- `specs` (array, required)
- `images` (array, required): The product pictures, full size.
- `offers` (array, required): The offers of the stores, in the panel's order: the stores the panel shows first, then each page of More stores, up to max_offers. Google can list, under More stores, offers of a related product (another model, a spare part) or a rental: their title says so.
- `reviews` (array, required): The reviews the panel shows, with their whole text. Empty when it shows none.
- `currency` (string | null, required): The currency of price, as a code. Null when price is null.
- `product_id` (string, required)
- `offers_complete` (boolean, required): True when offers holds every offer Google lists for the product. False when the run stopped at max_offers and Google lists more.
- `brand` (string | null, optional)
- `rating` (number | null, optional): Average rating out of 5.
- `catalog_id` (string | null, optional)
- `description` (string | null, optional)
- `review_count` (number | null, optional)
- `rating_counts` (object | null, optional): The number of reviews with each star rating, 1 to 5.
- `price_insights` (object | null, optional): Google's price range and price history for the product. Null when the panel shows neither: Google does not show them on every panel, nor to every browser.

## FAQ

### What does "Get Google Shopping offers" do?

Get the offers of one Google Shopping product, as its panel shows it: its name, brand, rating and the count of each star, description, specifications, pictures, its price, the offers of the stores that sell it (the stores the panel shows first, then each page that "More stores" adds, up to max_offers, with offers_complete false when Google lists more: seller, price, currency, direct link to the store's page, the offer's own title, shipping, tax note, condition, stock, delivery and returns labels, payment methods), its price history (the daily price of each store Google charts) and Google's typical price range, and the reviews the panel shows. Google has no product page that a link opens: the product is opened from its search, so pass the product_id and catalog_id of a card of Search Google Shopping offers, with the same query and shoprs. Google does not show every browser the same cards for a search: a new browser often does not show a card that another browser showed (December 2026: about 1 run in 3, more for products with many stores). For a reliable result, run this script in the browser of that search: open_browser, run Search Google Shopping offers, then this script, with the same browserId. The card is then opened on the page the search left, with no new load. In a new browser, the search is loaded up to 3 times until it shows the card, and when it does not, the run fails with a user error that says so. Prices depend on where the browser is: on a cloud browser, set country to the country you search. From a datacenter address (no country), Google can show wrong prices and unrelated products (a PS5 Slim at $1,178 where stores ask $649, December 2026). price is the price Google shows for the product: that of its first offer, which the search card also shows. It is not always the lowest offer. Under "More stores", Google can list offers of a related product (another model, a spare part) or a rental: read each offer's title. price_insights is null when the panel shows no price history and no price range. Google does not show them on every panel, nor to every browser: in December 2026, a device in Germany got the history for AirPods Pro 3 and Sony WH-1000XM6, with no range, and two managed browsers in Germany got neither.

### How do I automatically get Google Shopping offers on google.com?

Ask an AI agent connected to Reduck to run reduck/google.com/get-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/google.com/get-offers

### Is there a google.com API to get Google Shopping offers?

You do not need one. "Get Google Shopping offers" drives the real google.com pages in a browser, so it works whether or not google.com offers an API for this.

### What information do I need to provide?

Required: query, product_id. Optional: gl, hl, shoprs, catalog_id, max_offers.

### What does it return?

It returns name, brand, price, specs, images, offers, rating, reviews, currency, catalog_id, product_id, description, review_count, rating_counts, price_insights, offers_complete.

### Do I need to be logged in to google.com?

No. It only uses pages of google.com that are reachable without signing in.

### Does it change anything on google.com, or only read data?

It only reads. It looks things up on google.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/google.com/get-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/google.com/get-offers

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/google.com/get-offers
