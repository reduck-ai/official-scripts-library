# Get Arc'teryx product

Automatically get Arc'teryx product on arcteryx.com. Read one product of the Arc'teryx store (arcteryx.com) from its URL or its id: name, price of the selected colour with the price before a discount, the extra discount announced beside the price as coupon, pictures, rating, review count, availability, delivery line, every colour and size with its price and stock, description, features, materials, weight, care, and the latest reviews its page holds. colour selects a colour; without it, the page's own choice is read, which can be sold out while others are in stock: see colours. country sets the shipping region, among those with a store on arcteryx.com; without it, the one in the URL, else Canada. availability is the site's stock line when the selected colour is sold out or its only size is low, else its notice when only professionals can buy the product, else the delivery line. A product that does not exist is refused.

- Site: arcteryx.com
- Address: `reduck/arcteryx.com/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/arcteryx.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/arcteryx.com/get-product
```

## Input

- `id` (string, optional): The product's id, for example X000010868, from Search Arc'teryx products or List Arc'teryx deals. Give url or id.
- `url` (string, optional): The product's URL on arcteryx.com, for example https://arcteryx.com/ca/en/shop/mens/beta-jacket-0868. A colour in it is selected. Give url or id.
- `colour` (string, optional): A colour to select, by its name or its id, from colours.
- `country` (string, optional): The country to ship to, as a code, which sets the store: AT, BE, CA, CH, CZ, DE, DK, ES, FI, FR, GB, IE, IT, NL, NO, PL, SE or US. Default: the one in the URL, else CA.
- `language` (string, optional): Language of the texts. Default: the one in the URL when it is one of these, else en.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of the selected colour.
- `sizes` (array, required): The sizes in the selected colour.
- `colour` (string | null, required)
- `coupon` (string | null, required): The extra discount the page announces under the price, in its words. It is not taken off price. Null when the page shows none.
- `images` (array, required): The pictures of the selected colour, main one first.
- `rating` (number | null, required): Average out of 5. Null when nobody rated it.
- `colours` (array, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The shipping region of the page, as the site names it.
- `variants` (array, required)
- `condition` (string | null, required): Null: the page states no condition.
- `list_price` (number | null, required): The struck-through price of the selected colour. Null when it is not reduced.
- `availability` (string | null, required): The stock line of the selected colour in the site's words when it has one ("Out of stock", "Less than 5 left"), else the delivery line. The stock of each size is in sizes.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says shipping is free. Null when it shows no delivery line.
- `fit` (string | null, optional)
- `badges` (array, optional): The badges of the selected colour, for example Best seller.
- `gender` (string | null, optional)
- `is_new` (boolean, optional): True when the site marks the product as new.
- `weight` (string | null, optional)
- `reviews` (array, optional): The latest reviews, as many as the page holds.
- `category` (string | null, optional)
- `features` (array, optional)
- `materials` (array, optional)
- `activities` (array, optional)
- `breadcrumb` (array, optional)
- `description` (string | null, optional)
- `size_chart_url` (string | null, optional)
- `care_instructions` (array, optional)
- `short_description` (string | null, optional)

## FAQ

### What does "Get Arc'teryx product" do?

Read one product of the Arc'teryx store (arcteryx.com) from its URL or its id: name, price of the selected colour with the price before a discount, the extra discount announced beside the price as coupon, pictures, rating, review count, availability, delivery line, every colour and size with its price and stock, description, features, materials, weight, care, and the latest reviews its page holds. colour selects a colour; without it, the page's own choice is read, which can be sold out while others are in stock: see colours. country sets the shipping region, among those with a store on arcteryx.com; without it, the one in the URL, else Canada. availability is the site's stock line when the selected colour is sold out or its only size is low, else its notice when only professionals can buy the product, else the delivery line. A product that does not exist is refused.

### How do I automatically get Arc'teryx product on arcteryx.com?

Ask an AI agent connected to Reduck to run reduck/arcteryx.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arcteryx.com/get-product

### Is there a arcteryx.com API to get Arc'teryx product?

You do not need one. "Get Arc'teryx product" drives the real arcteryx.com pages in a browser, so it works whether or not arcteryx.com offers an API for this.

### What information do I need to provide?

Optional: id, url, colour, country, language.

### What does it return?

It returns id, fit, url, name, price, sizes, badges, colour, coupon, gender, images, is_new, rating, weight, colours, reviews, category, currency, delivery, features, ships_to, variants, condition, materials, activities, breadcrumb, list_price, description, availability, review_count, shipping_price, size_chart_url, care_instructions, short_description.

### Do I need to be logged in to arcteryx.com?

No. It only uses pages of arcteryx.com that are reachable without signing in.

### Does it change anything on arcteryx.com, or only read data?

It only reads. It looks things up on arcteryx.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/arcteryx.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arcteryx.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/arcteryx.com/get-product
