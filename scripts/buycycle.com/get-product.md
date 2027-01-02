# Get buycycle product

Automatically get buycycle product on buycycle.com. Read one product of buycycle.com, the marketplace of used and new bikes and sports gear, from its URL or its slug: name, brand, price, list price, delivery price, condition, pictures, size and fit, every component with the ones the seller replaced, the seller's description, badges, location and seller. price includes the buyer protection that comes with every purchase; item_price is the seller's price without it. list_price is the struck-through recommended retail price (PCP, UVP, RRP). shipping_price is the home delivery to the country. Each product is one article of one seller: rating and review_count are the seller's, null when nobody reviewed them. availability is the label of a product that is not for sale any more, null for one on sale. country sets the country to deliver to, as the site's settings do (Italy by default), and ships_to names it. A product that does not exist is refused with an error.

- Site: buycycle.com
- Address: `reduck/buycycle.com/get-product`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buycycle.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buycycle.com/get-product
```

## Input

- `url` (string, required): The URL of the product (https://buycycle.com/it-it/product/...), or its slug, from Search buycycle products.
- `country` (string, optional): Code of the country to deliver to (IT, DE, FR, NL, US), from the countries of the site's settings. It applies whatever the country in url.
- `language` (string, optional): Language of the store, among those the site offers for the country (it, de, fr, es, en). Default: Italian for Italy, English for another country.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `slug` (string, required)
- `price` (number | null, required): The price with the buyer protection that comes with every purchase, without delivery.
- `coupon` (string | null, required): Null: the page offers none.
- `images` (array, required)
- `rating` (number | null, required): The seller's average rating. Null when nobody reviewed them.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line, the site gives the delivery time at checkout.
- `ships_to` (string | null, required): The country of the store, as the site's settings name it, for example "Italia (Italy)".
- `condition` (string | null, required)
- `list_price` (number | null, required): The recommended retail price that the page strikes through. Null when it strikes none.
- `availability` (string | null, required): The label over the picture of a product that is not for sale any more, for example "Venduto" (sold). Null when the page shows none.
- `review_count` (integer | null, required): The number of reviews of the seller.
- `shipping_price` (number | null, required): The price of home delivery to the country of ships_to, in currency. Null when the page gives none: the site then gives it at checkout.
- `brand` (string | null, optional)
- `badges` (array, optional)
- `seller` (object, optional)
- `can_buy` (boolean | null, optional): Whether the page offers to buy the product.
- `details` (array, optional)
- `location` (string | null, optional): Where the product is: city and country.
- `size_fit` (array, optional)
- `attributes` (array, optional): The tags under the name: size, year, groupset.
- `breadcrumb` (array, optional)
- `components` (array, optional)
- `highlights` (array, optional): The messages about demand, and the tags of the description.
- `item_price` (number | null, optional): The seller's price, without the buyer protection.
- `price_text` (string | null, optional)
- `rating_max` (number, optional)
- `description` (string | null, optional): The seller's description, in the language of the store.
- `listing_age` (string | null, optional): When the seller last updated the product, in the page's words.
- `favorites_count` (integer | null, optional)
- `item_price_text` (string | null, optional)
- `list_price_text` (string | null, optional)
- `original_description` (string | null, optional): The description as the seller wrote it, when the site translated it.

## FAQ

### What does "Get buycycle product" do?

Read one product of buycycle.com, the marketplace of used and new bikes and sports gear, from its URL or its slug: name, brand, price, list price, delivery price, condition, pictures, size and fit, every component with the ones the seller replaced, the seller's description, badges, location and seller. price includes the buyer protection that comes with every purchase; item_price is the seller's price without it. list_price is the struck-through recommended retail price (PCP, UVP, RRP). shipping_price is the home delivery to the country. Each product is one article of one seller: rating and review_count are the seller's, null when nobody reviewed them. availability is the label of a product that is not for sale any more, null for one on sale. country sets the country to deliver to, as the site's settings do (Italy by default), and ships_to names it. A product that does not exist is refused with an error.

### How do I automatically get buycycle product on buycycle.com?

Ask an AI agent connected to Reduck to run reduck/buycycle.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buycycle.com/get-product

### Is there a buycycle.com API to get buycycle product?

You do not need one. "Get buycycle product" drives the real buycycle.com pages in a browser, so it works whether or not buycycle.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country, language.

### What does it return?

It returns id, url, name, slug, brand, price, badges, coupon, images, rating, seller, can_buy, details, currency, delivery, location, ships_to, size_fit, condition, attributes, breadcrumb, components, highlights, item_price, list_price, price_text, rating_max, description, listing_age, availability, review_count, shipping_price, favorites_count, item_price_text, list_price_text, original_description.

### Do I need to be logged in to buycycle.com?

No. It only uses pages of buycycle.com that are reachable without signing in.

### Does it change anything on buycycle.com, or only read data?

It only reads. It looks things up on buycycle.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buycycle.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buycycle.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buycycle.com/get-product
