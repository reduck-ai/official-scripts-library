# Get a TechBBS marketplace ad

Automatically get a TechBBS marketplace ad on bbs.io-tech.fi. Read one classified ad of TechBBS (bbs.io-tech.fi), the marketplace of the Finnish tech forum io-tech, from its link or its id, as Search TechBBS marketplace ads returns them: title, type as the forum writes it (Myydään for sale, Ostetaan wanted, Vaihdetaan swap, Myyty sold), price in euros and as the seller wrote it, the price struck through beside it when the seller lowered it, all pictures, the full text, when and where it was bought, receipt and warranty, place, delivery and payment, category, keywords, dates, the seller with the date they joined and their number of messages, and the replies of the first page, where a seller can give a new price or say that the item is gone. A wanted ad has a null price, and so has an ad with a price range or several prices: price_text gives the words. The forum shows no condition, rating, coupon or delivery place: those fields are null. An ad that was removed or never existed fails with cause "not_found", and a thread that is not an ad is refused. Texts are in Finnish.

- Site: bbs.io-tech.fi
- Address: `reduck/bbs.io-tech.fi/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bbs.io-tech.fi/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bbs.io-tech.fi/get-product
```

## Input

- `url` (string, required): The ad's link (https://bbs.io-tech.fi/threads/msi-geforce-gtx-970-4gb-jyvaskyla.692639/) or its number (692639), as search-products returns them.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `tags` (array, optional)
- `price` (number | null, optional): In euros, as the seller wrote it. Null for a wanted ad, an ad with no amount, a price range or several prices.
- `bought` (string | null, optional)
- `coupon` (null, optional): Always null: the forum has no coupon.
- `images` (array, optional)
- `rating` (null, optional): Always null: the forum shows no rating.
- `seller` (object, optional)
- `ad_type` (string | null, optional): The word the forum puts before the title: Myydään (for sale), Ostetaan (wanted), Vaihdetaan (swap), Huutokauppa (auction), Myyty (sold), Ostettu (bought), Vaihdettu (swapped).
- `payment` (string | null, optional)
- `replies` (array, optional): The replies on the first page of the ad, oldest first.
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The seller's delivery line (Toimitustapa) when it names shipping. Null for pickup only.
- `location` (string | null, optional)
- `ships_to` (null, optional): Always null: the forum names no delivery place.
- `condition` (null, optional): Always null: the ad form has no condition. The seller can write it in the text.
- `edited_at` (string | null, optional)
- `posted_at` (string | null, optional)
- `list_price` (number | null, optional): In euros: the price the seller struck through beside the price. Null when none is.
- `price_text` (string | null, optional): The seller's words, e.g. "375+pk" (pk: postage). For a wanted ad, what the buyer offers.
- `description` (string | null, optional)
- `reply_pages` (integer, optional): The number of pages the ad has with its replies. replies holds those of the first.
- `availability` (string | null, optional): The forum's word when the ad is over (Myyty: sold), else how the seller hands the item over (Toimitustapa).
- `review_count` (null, optional): Always null.
- `shipping_price` (number | null, optional): In euros, when the seller's delivery line gives one amount.
- `receipt_warranty` (string | null, optional)

## FAQ

### What does "Get a TechBBS marketplace ad" do?

Read one classified ad of TechBBS (bbs.io-tech.fi), the marketplace of the Finnish tech forum io-tech, from its link or its id, as Search TechBBS marketplace ads returns them: title, type as the forum writes it (Myydään for sale, Ostetaan wanted, Vaihdetaan swap, Myyty sold), price in euros and as the seller wrote it, the price struck through beside it when the seller lowered it, all pictures, the full text, when and where it was bought, receipt and warranty, place, delivery and payment, category, keywords, dates, the seller with the date they joined and their number of messages, and the replies of the first page, where a seller can give a new price or say that the item is gone. A wanted ad has a null price, and so has an ad with a price range or several prices: price_text gives the words. The forum shows no condition, rating, coupon or delivery place: those fields are null. An ad that was removed or never existed fails with cause "not_found", and a thread that is not an ad is refused. Texts are in Finnish.

### How do I automatically get a TechBBS marketplace ad on bbs.io-tech.fi?

Ask an AI agent connected to Reduck to run reduck/bbs.io-tech.fi/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bbs.io-tech.fi/get-product

### Is there a bbs.io-tech.fi API to get a TechBBS marketplace ad?

You do not need one. "Get a TechBBS marketplace ad" drives the real bbs.io-tech.fi pages in a browser, so it works whether or not bbs.io-tech.fi offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, tags, price, bought, coupon, images, rating, seller, ad_type, payment, replies, category, currency, delivery, location, ships_to, condition, edited_at, posted_at, list_price, price_text, description, reply_pages, availability, review_count, shipping_price, receipt_warranty.

### Do I need to be logged in to bbs.io-tech.fi?

No. It only uses pages of bbs.io-tech.fi that are reachable without signing in.

### Does it change anything on bbs.io-tech.fi, or only read data?

It only reads. It looks things up on bbs.io-tech.fi and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bbs.io-tech.fi/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bbs.io-tech.fi/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bbs.io-tech.fi/get-product
