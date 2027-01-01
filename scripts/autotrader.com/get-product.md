# Get an Autotrader (US) car

Automatically get an Autotrader (US) car on autotrader.com. Read one car for sale on Autotrader.com (United States) from its URL or its listing id (as search-products gives): name, price in US dollars with the dealer fees it includes, the MSRP of a new car or the previous asking price of a reduced one, price history, Autotrader's price rating and how far it is from the expected price, all pictures and videos, mileage, VIN, specification, features, vehicle history, the seller's description, and the seller (dealer or private) with its rating, address, phone and distance from a US ZIP code. rating and review_count are the dealer's; model_rating is what owners give the model. A car that is no longer on the site fails with cause "not_found".

- Site: autotrader.com
- Address: `reduck/autotrader.com/get-product`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autotrader.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autotrader.com/get-product
```

## Input

- `url` (string, required): The car's URL, e.g. https://www.autotrader.com/cars-for-sale/vehicle/797270669, or its listing id alone (797270669).
- `zipCode` (string, optional): US ZIP code of the shopper, e.g. "60601": the distance to the seller is measured from it. Without it, 10001 (New York).

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows. Null when the seller shows none.
- `coupon` (string | null, required): Always null: Autotrader shows no voucher or code.
- `images` (array, required)
- `rating` (number | null, required): The dealer's rating out of 5. Null for a private seller.
- `currency` (string | null, required)
- `delivery` (string | null, required): Always null: the page shows no delivery line.
- `ships_to` (string | null, required): The ZIP code the page measures the distance to the seller from. Null when it shows no distance.
- `condition` (string | null, required): "New", "Used" or "Certified".
- `list_price` (number | null, required): The MSRP a new car's page shows beside a lower price, else the previous asking price of a car whose seller reduced it. Null otherwise.
- `listing_id` (string, required)
- `availability` (string | null, required): Always null: the page shows no stock line, only a form to ask the seller.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Always null: the page shows no delivery price.
- `vin` (string | null, optional)
- `make` (string | null, optional)
- `msrp` (number | null, optional): The manufacturer's suggested price the page shows, even when it is below the price.
- `trim` (string | null, optional)
- `year` (integer | null, optional)
- `model` (string | null, optional)
- `engine` (string | null, optional)
- `seller` (object, optional)
- `videos` (array, optional)
- `history` (array, optional): Facts of the vehicle history report, e.g. NO_ACCIDENTS_REPORTED, ONE_OWNER.
- `mileage` (number | null, optional)
- `features` (array, optional)
- `mpg_city` (number | null, optional)
- `discounts` (array, optional)
- `fuel_type` (string | null, optional)
- `body_style` (string | null, optional)
- `drive_type` (string | null, optional)
- `price_drop` (string | null, optional): As the page writes it, e.g. "$367 below the previous asking price.".
- `price_note` (string | null, optional): What the page says in place of a price ("Contact Dealer For Price").
- `dealer_fees` (string | null, optional): What the page says of the dealer's fees, e.g. "Dealer fees ($995) included.". Null when it says nothing: the dealer can add fees.
- `description` (string | null, optional)
- `high_demand` (boolean, optional)
- `mpg_highway` (number | null, optional)
- `saving_text` (string | null, optional): What the page says the car saves off its MSRP, e.g. "Save $6,887".
- `days_on_site` (integer | null, optional)
- `model_rating` (number | null, optional): What owners give this model and year, out of 5.
- `newly_listed` (boolean, optional)
- `price_rating` (string | null, optional): "Great Price" or "Good Price".
- `stock_number` (string | null, optional)
- `transmission` (string | null, optional)
- `price_history` (array, optional)
- `special_offer` (string | null, optional)
- `exterior_color` (string | null, optional)
- `interior_color` (string | null, optional)
- `previous_price` (number | null, optional)
- `dealer_fee_items` (array, optional)
- `list_price_label` (string | null, optional): What list_price is: "MSRP", "TSRP" or "Previous asking price".
- `price_comparison` (string | null, optional): As the page writes it, e.g. "$237 below the expected price.".
- `model_review_count` (integer | null, optional)

## FAQ

### What does "Get an Autotrader (US) car" do?

Read one car for sale on Autotrader.com (United States) from its URL or its listing id (as search-products gives): name, price in US dollars with the dealer fees it includes, the MSRP of a new car or the previous asking price of a reduced one, price history, Autotrader's price rating and how far it is from the expected price, all pictures and videos, mileage, VIN, specification, features, vehicle history, the seller's description, and the seller (dealer or private) with its rating, address, phone and distance from a US ZIP code. rating and review_count are the dealer's; model_rating is what owners give the model. A car that is no longer on the site fails with cause "not_found".

### How do I automatically get an Autotrader (US) car on autotrader.com?

Ask an AI agent connected to Reduck to run reduck/autotrader.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autotrader.com/get-product

### Is there a autotrader.com API to get an Autotrader (US) car?

You do not need one. "Get an Autotrader (US) car" drives the real autotrader.com pages in a browser, so it works whether or not autotrader.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, vin, make, msrp, name, trim, year, model, price, coupon, engine, images, rating, seller, videos, history, mileage, currency, delivery, features, mpg_city, ships_to, condition, discounts, fuel_type, body_style, drive_type, list_price, listing_id, price_drop, price_note, dealer_fees, description, high_demand, mpg_highway, saving_text, availability, days_on_site, model_rating, newly_listed, price_rating, review_count, stock_number, transmission, price_history, special_offer, exterior_color, interior_color, previous_price, shipping_price, dealer_fee_items, list_price_label, price_comparison, model_review_count.

### Do I need to be logged in to autotrader.com?

No. It only uses pages of autotrader.com that are reachable without signing in.

### Does it change anything on autotrader.com, or only read data?

It only reads. It looks things up on autotrader.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autotrader.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autotrader.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autotrader.com/get-product
