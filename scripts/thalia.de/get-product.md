# Get Thalia product

Automatically get Thalia product on thalia.de. Read one product of the Thalia Germany store (thalia.de) from its Thalia product id or product page link: name, authors, series, format, ISBN, barcode number, price and struck-through earlier price in euros, delivery status, stock, condition, whether it can be added to the cart, category and breadcrumb, rating, review count, description, images, the product details table (publisher, pages, release date and more) and the other formats, publishers and editions of the title with their product ids. An id that Thalia does not know fails with a message that says so.

- Site: thalia.de
- Address: `reduck/thalia.de/get-product`
- Updated: 2026-11-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/thalia.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/thalia.de/get-product
```

## Input

- `product` (string, required): Thalia product id (for example A1001406987, the productId of Search Thalia products) or a thalia.de product page link.

## Output

- `gtin` (string | null, required): Barcode number (EAN).
- `isbn` (string | null, required)
- `link` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Price in euros.
- `format` (string | null, required): Format of this product as the site names it, for example Hardcover, Taschenbuch or eBook.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5.
- `series` (string | null, required): Series the title belongs to, when the site names one.
- `authors` (array, required)
- `details` (array, required): Product details table of the page (publisher, pages, release date and more), in German, as the site gives it.
- `inStock` (boolean | null, required)
- `category` (string | null, required): Category path as the site gives it.
- `currency` (string, required)
- `variants` (array, required): Other formats, publishers or editions of the title that the page offers, each with its own product id.
- `condition` (string | null, required): New or used, from the site's structured data (for example NewCondition).
- `listPrice` (number | null, required): Struck-through earlier price in euros, when the site shows one.
- `productId` (string, required)
- `categories` (array, required): Breadcrumb of the page, from the top.
- `description` (string | null, required)
- `reviewCount` (integer | null, required)
- `availability` (string | null, required): Delivery status as the site shows it, for example Sofort lieferbar.
- `canAddToCart` (boolean, required): True when the page offers to add the product to the cart.

## FAQ

### What does "Get Thalia product" do?

Read one product of the Thalia Germany store (thalia.de) from its Thalia product id or product page link: name, authors, series, format, ISBN, barcode number, price and struck-through earlier price in euros, delivery status, stock, condition, whether it can be added to the cart, category and breadcrumb, rating, review count, description, images, the product details table (publisher, pages, release date and more) and the other formats, publishers and editions of the title with their product ids. An id that Thalia does not know fails with a message that says so.

### How do I automatically get Thalia product on thalia.de?

Ask an AI agent connected to Reduck to run reduck/thalia.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thalia.de/get-product

### Is there a thalia.de API to get Thalia product?

You do not need one. "Get Thalia product" drives the real thalia.de pages in a browser, so it works whether or not thalia.de offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns gtin, isbn, link, name, price, format, images, rating, series, authors, details, inStock, category, currency, variants, condition, listPrice, productId, categories, description, reviewCount, availability, canAddToCart.

### Do I need to be logged in to thalia.de?

No. It only uses pages of thalia.de that are reachable without signing in.

### Does it change anything on thalia.de, or only read data?

It only reads. It looks things up on thalia.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/thalia.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/thalia.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/thalia.de/get-product
