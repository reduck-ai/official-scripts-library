# Get a Back Market Germany product

Automatically get a Back Market Germany product on backmarket.de. Reads one product of Back Market Germany (backmarket.de) from its link or id, in the grade of the link (l parameter): name, variant, brand, model, colour, category, type, the description (HTML), the price to pay in EUR, the coupon that lowers it (a discount at checkout, or a code of the site's banner for its category), the service fee, the price when new, stock, its deals (price drop with the last lowest price, a discount at checkout with its code and the price after it), and the offer the page shows (offer id, condition, battery health, seller with country and city, warranty, delivery and express delivery dates). Also every picture, what is in the box, the scores of the model, the specifications, the pickers of the page (grade, storage, colour, battery, keyboard...) with the price and product id of each choice, the rating with the ratings by topic, the review count and the reviews the page shows. An unknown id fails with a user error.

- Site: backmarket.de
- Address: `reduck/backmarket.de/get-product`
- Updated: 2026-12-28 (v9)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/backmarket.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/backmarket.de/get-product
```

## Input

- `link` (string, required): A product page link on www.backmarket.de, as search-products or list_deals return it (its l parameter picks the grade), or the product id.

## Output

- `url` (string, required): The product page, with the grade in its l parameter.
- `images` (array, required): Every picture of the gallery, main one first.
- `choices` (array, required): The pickers of the page (grade, battery, storage, colour, SIM...), each with its choices and their price. Open a choice with its productId and gradeValue.
- `reviews` (array, required): The reviews the page shows.
- `dealTypes` (array, required): The deals of the offer, as the site codes them: seller_flash_sales (price drop), flash_sales (discount at checkout with a code), great_price...
- `productId` (string, required)
- `name` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `model` (string | null, optional)
- `offer` (object | null, optional): The offer the page shows for the selected grade and options. Null when the product is out of stock.
- `price` (number | null, optional): The price to pay of the offer the page shows for the grade and options of the link, in EUR, without the coupon and the serviceFee. Null when out of stock.
- `coupon` (string | null, optional): What makes the product cheaper than price, in the site's words with its condition: a discount taken off at checkout, or a code of the site's top banner that is for the product's category. Several are separated by " | ". Null when there is none.
- `rating` (number | null, optional): Average rating out of 5, over all variants of the model. Null when no one rated it.
- `scores` (array, optional): The scores the page gives the model (durability, performance, camera, screen), out of 100.
- `category` (string | null, optional)
- `currency` (string | null, optional): EUR. Null when price is null.
- `delivery` (string | null, optional): The standard delivery line of the offer, in the page's words, with its cost and dates (Kostenlose Lieferung: 24 bis 28. Dez.). Null when the page shows none.
- `fullName` (string | null, optional): The name with storage, colour and contract, as the page title gives it.
- `inTheBox` (array, optional)
- `ships_to` (null, optional): Always null: the page names no delivery place, its delivery is one promise for Germany.
- `subtitle` (string | null, optional): Colour, storage and SIM, as the page shows them under the name.
- `condition` (string | null, optional): The grade of the offer of price, in the site's words (Premium, Hervorragend, Sehr gut, Gut). Null when out of stock.
- `list_price` (null, optional): Always null: the site strikes through no earlier price of an offer. The price it strikes is the one of the item new, in priceWhenNew; the last lowest price of a price drop is in lastLowestPrice.
- `promoCodes` (array, optional): The codes the site ties to this product, with what each takes off.
- `promotions` (array, optional): The promotions of the banner on top of the page, in the site's words. One can be for other products only, as its text says.
- `serviceFee` (string | null, optional): The fee the page adds to price, in its words (+ Servicegebühr (ab 0,49 €)). Null when the page shows none.
- `description` (string | null, optional)
- `productType` (string | null, optional): Refurbished or New.
- `reviewCount` (number | null, optional)
- `availability` (string | null, optional): The delivery line the page shows for the offer, in its words. Null when the page shows none.
- `discountCode` (string | null, optional)
- `isOutOfStock` (boolean | null, optional)
- `priceWhenNew` (number | null, optional): The price of the item new that the page shows struck through (949,00 € neu).
- `review_count` (number | null, optional): The count shown beside the rating. Null when no one rated the product.
- `ratingDetails` (array, optional)
- `shipping_price` (number | null, optional): What the standard delivery adds to price, in EUR: 0 when it is free. Null when out of stock.
- `specifications` (array, optional)
- `discountPercent` (number | null, optional)
- `lastLowestPrice` (number | null, optional): The last lowest price of a price drop (seller_flash_sales), or null.
- `checkoutDiscount` (number | null, optional): The amount in EUR a flash_sales code takes off at checkout, or null.
- `reviewsNextCursor` (string | null, optional): Not null when the product has more reviews than the page shows.
- `priceAfterCheckoutDiscount` (number | null, optional): Price minus the checkout discount, as the page shows it, or null.

## FAQ

### What does "Get a Back Market Germany product" do?

Reads one product of Back Market Germany (backmarket.de) from its link or id, in the grade of the link (l parameter): name, variant, brand, model, colour, category, type, the description (HTML), the price to pay in EUR, the coupon that lowers it (a discount at checkout, or a code of the site's banner for its category), the service fee, the price when new, stock, its deals (price drop with the last lowest price, a discount at checkout with its code and the price after it), and the offer the page shows (offer id, condition, battery health, seller with country and city, warranty, delivery and express delivery dates). Also every picture, what is in the box, the scores of the model, the specifications, the pickers of the page (grade, storage, colour, battery, keyboard...) with the price and product id of each choice, the rating with the ratings by topic, the review count and the reviews the page shows. An unknown id fails with a user error.

### How do I automatically get a Back Market Germany product on backmarket.de?

Ask an AI agent connected to Reduck to run reduck/backmarket.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.de/get-product

### Is there a backmarket.de API to get a Back Market Germany product?

You do not need one. "Get a Back Market Germany product" drives the real backmarket.de pages in a browser, so it works whether or not backmarket.de offers an API for this.

### What information do I need to provide?

Required: link.

### What does it return?

It returns url, name, brand, color, model, offer, price, coupon, images, rating, scores, choices, reviews, category, currency, delivery, fullName, inTheBox, ships_to, subtitle, condition, dealTypes, productId, list_price, promoCodes, promotions, serviceFee, description, productType, reviewCount, availability, discountCode, isOutOfStock, priceWhenNew, review_count, ratingDetails, shipping_price, specifications, discountPercent, lastLowestPrice, checkoutDiscount, reviewsNextCursor, priceAfterCheckoutDiscount.

### Do I need to be logged in to backmarket.de?

No. It only uses pages of backmarket.de that are reachable without signing in.

### Does it change anything on backmarket.de, or only read data?

It only reads. It looks things up on backmarket.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/backmarket.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/backmarket.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/backmarket.de/get-product
