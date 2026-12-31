# List CertiDeal deals

Automatically list CertiDeal deals on certideal.com. List the reduced products of CertiDeal France (certideal.com), a shop of refurbished phones, laptops and accessories: those whose price before the discount the site strikes through. Without tab, reads the shop's Outlet. tabs gives the sale pages of the menu (Outlet, Les imparfaits and its sections of worn or incomplete devices sold at a set percent off) and its main categories (iPhone, Samsung, MacBook...): pass one id back as tab to read the reduced products there. Each deal has its name, link, price in euros, price before the discount, price when new, condition grade, shipping time, picture and the promo codes that apply with their conditions. Products come cheapest first, 60 read at a time: pass next_page back as page until it is null, also when a page has no reduced product and deals is empty. promotions lists the promo codes the shop announces now.

- Site: certideal.com
- Address: `reduck/certideal.com/list_deals`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/certideal.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/certideal.com/list_deals
```

## Input

- `tab` (string, optional): A sale page or a category, by its id from tabs. Omit to read the shop's Outlet.
- `page` (integer, optional): next_page of the previous call.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required): The products of this page that the site shows below an earlier price.
- `next_page` (integer | null, required)
- `promotions` (array, required)
- `products_read` (integer, required): The number of products of this page, reduced or not.
- `total_products` (integer, required): The number of products of the tab, reduced or not.

## FAQ

### What does "List CertiDeal deals" do?

List the reduced products of CertiDeal France (certideal.com), a shop of refurbished phones, laptops and accessories: those whose price before the discount the site strikes through. Without tab, reads the shop's Outlet. tabs gives the sale pages of the menu (Outlet, Les imparfaits and its sections of worn or incomplete devices sold at a set percent off) and its main categories (iPhone, Samsung, MacBook...): pass one id back as tab to read the reduced products there. Each deal has its name, link, price in euros, price before the discount, price when new, condition grade, shipping time, picture and the promo codes that apply with their conditions. Products come cheapest first, 60 read at a time: pass next_page back as page until it is null, also when a page has no reduced product and deals is empty. promotions lists the promo codes the shop announces now.

### How do I automatically list CertiDeal deals on certideal.com?

Ask an AI agent connected to Reduck to run reduck/certideal.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/certideal.com/list_deals

### Is there a certideal.com API to list CertiDeal deals?

You do not need one. "List CertiDeal deals" drives the real certideal.com pages in a browser, so it works whether or not certideal.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, tabs, deals, next_page, promotions, products_read, total_products.

### Do I need to be logged in to certideal.com?

No. It only uses pages of certideal.com that are reachable without signing in.

### Does it change anything on certideal.com, or only read data?

It only reads. It looks things up on certideal.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/certideal.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/certideal.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/certideal.com/list_deals
