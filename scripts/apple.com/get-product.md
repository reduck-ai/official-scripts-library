# Get Apple Store product

Automatically get Apple Store product on apple.com. Get one Apple Store (US) product with its price, availability and color or size options.

- Site: apple.com
- Address: `reduck/apple.com/get-product`
- Updated: 2026-12-27 (v12)
- Author: Reduck AI (reduck)

## About

Give it a part number or a product link. Use it to check a price or see which options exist. You get the name, price, availability, brand, images, rating and each color or size option with its part number. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/apple.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/apple.com/get-product
```

## Input

- `product` (string, required): Apple part number (for example MW493ZM/A, from Search Apple Store products) or an Apple Store product link: a product page such as https://www.apple.com/fr/shop/product/MW493ZM/A or a configuration page such as https://www.apple.com/de/shop/buy-iphone/iphone-17.
- `country` (string, optional): The Apple Store to read a part number in: us (English, US dollars), fr (French, euros) or de (German, euros). A link is read in the store it belongs to.
- `zipCode` (string, optional): A postcode of the store's country (for example 10001 in the US), set as the store's Delivery Options picker does: the delivery line, its cost and ships_to are then for it. Without it, the store uses the place it guesses from the browser's address.

## Output

- `id` (string, required): Apple part number of the product read. On a configuration page with no configuration chosen, the first choice at the lowest price; on a Mac configuration page, Apple's id of its first model; on an Apple Watch page, the part number of the case.
- `url` (string, required)
- `name` (string | null, required)
- `brand` (string | null, optional): The maker, for example Apple or Belkin.
- `color` (string | null, optional)
- `price` (number | null, optional): Current price in currency. On a configuration page, the price of the configuration asked for, else the lowest price the page shows. Null for a plan billed by month or year, such as AppleCare+: price_text gives its price.
- `badges` (array, optional): The labels next to the product, for example New.
- `coupon` (string | null, optional): What the shopper can do to pay less than price, and what it saves, in the page's words: the trade-in credit line ("Get $35–$855 for your trade-in.") and each carrier deal, named by its carrier ("T-Mobile: Save up to $1099 with an eligible trade-in in any condition."), joined by "; ". price never includes them. Null when the page shows none, as on most product pages.
- `images` (array, optional): The product's pictures as the page shows them, main image first. On a configuration page whose link or part number chooses a color, only the pictures of that color: the picture of the configuration, then the page's gallery for that color. On a configuration page with no color chosen, the page's gallery, which shows every color.
- `rating` (null, optional): Always null: the Apple Store shows no customer ratings.
- `seller` (string, optional): Always Apple.
- `country` (string, optional): The store read: us, fr or de.
- `currency` (string | null, optional): ISO 4217 code of price, for example USD or EUR. Null when price is null.
- `delivery` (string | null, optional): The page's delivery line, in its words, for example Free Shipping, or Di. 15 Dez. — Kostenlos. Null when the page shows none.
- `sections` (array, optional): The product's detail sections as the page shows them, in their order. Empty on a configuration page.
- `ships_to` (string | null, optional): The place the page's delivery line names, in its words: the zip code of "Delivers to 94103". Null when the page draws no delivery line, as on a configuration page.
- `variants` (array, optional): Every choice the page offers (color, size, storage, chip…) with its price. Empty for a product with no options.
- `available` (boolean | null, optional): True when the product page lets you add the product to the bag; null on a configuration page.
- `condition` (string | null, optional): On a refurbished product, the title of the page's section about it, for example Apple Certified Refurbished Products. Null for a new product.
- `exclusive` (string | null, optional): The label of a product sold only by Apple, as the store writes it; null otherwise.
- `financing` (object | null, optional): The monthly payment offer the product page shows; null when it shows none.
- `image_url` (string | null, optional): The product's main image: the first of images.
- `page_type` (string, optional): product for a product page; configuration for a page where the buyer picks options (AirPods, iPhone, iPad, Mac, Apple Watch), whose choices are in variants.
- `breadcrumb` (array, optional): The store's categories above the product, from the top.
- `list_price` (number | null, optional): Struck-through price before a discount, as some refurbished products show. Null when the page shows none.
- `price_text` (string | null, optional): The price as a product page writes it, for example $14.99 /mo. Not given on a configuration page.
- `description` (string | null, optional): The store's short description of the product.
- `refurbished` (boolean, optional): True for an Apple Certified Refurbished product.
- `return_days` (integer | null, optional): Days the buyer has to return the product.
- `availability` (string | null, optional): The stock or delivery date line of a product page, in its words, for example In Stock, Currently unavailable, or Di. 15 Dez. — Kostenlos. Null when the page shows none, as on a configuration page.
- `free_returns` (boolean | null, optional)
- `review_count` (null, optional): Always null: the Apple Store shows no customer reviews.
- `compatibility` (array, optional): The devices the store says the accessory works with.
- `shipping_cost` (number | null, optional): The same value as shipping_price, under the name earlier versions used.
- `shipping_price` (number | null, optional): What delivery adds to price, in currency, as the page's offer gives it: 0 when delivery is free. Null when the page gives no delivery price.
- `offer_availability` (string | null, optional): The availability code of the page's offer data (schema.org), for example InStock.

## FAQ

### What does "Get Apple Store product" do?

Read one product of the Apple Store of the US, France or Germany from its part number or link: name, price and currency, availability, brand, images, labels, breadcrumb, the detail sections (overview, what's in the box, tech specs...), compatible devices, financing offer, delivery cost and return policy, and every choice the product offers (color, size, storage, chip) with its part number and price. Reads product pages and configuration pages (AirPods, iPhone, iPad, Mac, Apple Watch) alike. The Apple Store shows no customer reviews. A part number the store does not sell, and a link to the store of another country, fail with an error that says so.

### How do I automatically get Apple Store product on apple.com?

Ask an AI agent connected to Reduck to run reduck/apple.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/apple.com/get-product

### Is there a apple.com API to get Apple Store product?

You do not need one. "Get Apple Store product" drives the real apple.com pages in a browser, so it works whether or not apple.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country, zipCode.

### What does it return?

It returns id, url, name, brand, color, price, badges, coupon, images, rating, seller, country, currency, delivery, sections, ships_to, variants, available, condition, exclusive, financing, image_url, page_type, breadcrumb, list_price, price_text, description, refurbished, return_days, availability, free_returns, review_count, compatibility, shipping_cost, shipping_price, offer_availability.

### Do I need to be logged in to apple.com?

No. It only uses pages of apple.com that are reachable without signing in.

### Does it change anything on apple.com, or only read data?

It only reads. It looks things up on apple.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/apple.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/apple.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/apple.com/get-product
