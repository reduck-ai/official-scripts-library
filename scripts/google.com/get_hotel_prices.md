# Get Google Hotels prices for a hotel

Automatically get Google Hotels prices for a hotel on google.com. Get one hotel's page on Google Hotels for a stay, by its Google Hotels id (the entityId that google.com/search_hotels returns): a fixed check-in date or a number of days after today (for checks that run on a schedule), the nights, the adults, the children's ages and the price currency. Returns the hotel's name, type and hotel class, address, phone, website, coordinates, guest rating and review count, description, check-in and check-out times, photos and Google place id, and every offer Google lists for the stay, in its order: the booking site, whether it is the hotel's own site, the price per night and for the whole stay, the notes Google shows on the offer, and the link that opens the offer. Google gives prices before taxes and fees, beside the prices with them, to a browser in some countries (such as the US), and only the prices with them in others (such as the EU countries): a price it does not give is null. A stay with no offer returns an empty list. An id that Google Hotels does not know, dates that it does not take (in the past, or more than about 11 months ahead) and a currency it does not show fail with a message that names the problem. Pass placeId to google.com/get_place for opening hours, or to google.com/get_place_reviews for reviews.

- Site: google.com
- Address: `reduck/google.com/get_hotel_prices`
- Updated: 2026-11-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/google.com/get_hotel_prices`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/google.com/get_hotel_prices
```

## Input

- `entityId` (string, required): The hotel's Google Hotels id, as google.com/search_hotels returns it.
- `adults` (integer, optional)
- `nights` (integer, optional)
- `checkIn` (string, optional): Check-in date, YYYY-MM-DD, from today to about 11 months ahead. Give checkIn or daysAhead, not both.
- `currency` (string, optional): ISO 4217 code of the currency for the prices, such as USD or EUR.
- `daysAhead` (integer, optional): Check-in as a number of days after today (UTC), for checks that run on a schedule. Give checkIn or daysAhead, not both.
- `childrenAges` (array, optional): The age of each child, one entry per child.

## Output

- `name` (string, required)
- `type` (string | null, required): The type and class as Google writes them, such as "4-star hotel".
- `phone` (string | null, required)
- `stars` (integer | null, required): The hotel class, 1 to 5. Null when Google gives none.
- `offers` (array, required): Every offer Google lists for the stay, in its order. Prices are in currency. Google shows prices before taxes and fees, beside the prices with them, to a browser in some countries (such as the US), and only the prices with them in others (such as the EU countries): a figure Google does not give is null.
- `photos` (array, required)
- `rating` (number | null, required): Guest rating out of 5.
- `address` (string | null, required)
- `checkIn` (string, required)
- `placeId` (string | null, required): The hotel's Google place id, for google.com/get_place and google.com/get_place_reviews.
- `website` (string | null, required)
- `checkOut` (string, required)
- `currency` (string, required)
- `entityId` (string, required)
- `latitude` (number | null, required)
- `longitude` (number | null, required)
- `checkInTime` (string | null, required): As Google writes it, such as "3:00 PM".
- `description` (string | null, required)
- `reviewCount` (integer | null, required)
- `checkOutTime` (string | null, required)

## FAQ

### What does "Get Google Hotels prices for a hotel" do?

Get one hotel's page on Google Hotels for a stay, by its Google Hotels id (the entityId that google.com/search_hotels returns): a fixed check-in date or a number of days after today (for checks that run on a schedule), the nights, the adults, the children's ages and the price currency. Returns the hotel's name, type and hotel class, address, phone, website, coordinates, guest rating and review count, description, check-in and check-out times, photos and Google place id, and every offer Google lists for the stay, in its order: the booking site, whether it is the hotel's own site, the price per night and for the whole stay, the notes Google shows on the offer, and the link that opens the offer. Google gives prices before taxes and fees, beside the prices with them, to a browser in some countries (such as the US), and only the prices with them in others (such as the EU countries): a price it does not give is null. A stay with no offer returns an empty list. An id that Google Hotels does not know, dates that it does not take (in the past, or more than about 11 months ahead) and a currency it does not show fail with a message that names the problem. Pass placeId to google.com/get_place for opening hours, or to google.com/get_place_reviews for reviews.

### How do I automatically get Google Hotels prices for a hotel on google.com?

Ask an AI agent connected to Reduck to run reduck/google.com/get_hotel_prices, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/google.com/get_hotel_prices

### Is there a google.com API to get Google Hotels prices for a hotel?

You do not need one. "Get Google Hotels prices for a hotel" drives the real google.com pages in a browser, so it works whether or not google.com offers an API for this.

### What information do I need to provide?

Required: entityId. Optional: adults, nights, checkIn, currency, daysAhead, childrenAges.

### What does it return?

It returns name, type, phone, stars, offers, photos, rating, address, checkIn, placeId, website, checkOut, currency, entityId, latitude, longitude, checkInTime, description, reviewCount, checkOutTime.

### Do I need to be logged in to google.com?

No. It only uses pages of google.com that are reachable without signing in.

### Does it change anything on google.com, or only read data?

It only reads. It looks things up on google.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/google.com/get_hotel_prices, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/google.com/get_hotel_prices

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/google.com/get_hotel_prices
