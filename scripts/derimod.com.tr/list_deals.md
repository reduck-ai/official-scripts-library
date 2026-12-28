# List Derimod deals

Automatically list Derimod deals on derimod.com.tr. List the reduced products of the outlet of derimod.com.tr (Turkey: leather jackets, shoes, bags), 32 per page: each product's id, handle and link (which Get Derimod product takes), name, price to pay and price before the discount in Turkish lira, discount, badges, campaigns, pictures and the links of its other colours. When the card shows a discounted price in the cart (Sepette İndirimli), price is that price and price_label says so. Without a tab it reads the women's outlet; tabs lists the sections of the outlet (women, men, and in each shoes, bags and leather jackets), whose id can be passed back as tab. Products that are sold out are left out, as on the site. Returns the count the page shows and whether a next page exists. Texts are in Turkish, or in English with language en. A tab that does not exist is refused.

- Site: derimod.com.tr
- Address: `reduck/derimod.com.tr/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/derimod.com.tr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/derimod.com.tr/list_deals
```

## Input

- `tab` (string, optional): A section of the outlet, by its id from tabs, for example erkek-outlet. Omit for the women's outlet.
- `page` (integer, optional): The page of deals, 32 each.
- `sort` (string, optional): The site's sorts: recommended (Önerilen), best_selling (En çok satan), price_asc, price_desc, newest.
- `language` (string, optional): The language of the site: Turkish or English.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `page` (integer, optional)
- `title` (string | null, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Derimod deals" do?

List the reduced products of the outlet of derimod.com.tr (Turkey: leather jackets, shoes, bags), 32 per page: each product's id, handle and link (which Get Derimod product takes), name, price to pay and price before the discount in Turkish lira, discount, badges, campaigns, pictures and the links of its other colours. When the card shows a discounted price in the cart (Sepette İndirimli), price is that price and price_label says so. Without a tab it reads the women's outlet; tabs lists the sections of the outlet (women, men, and in each shoes, bags and leather jackets), whose id can be passed back as tab. Products that are sold out are left out, as on the site. Returns the count the page shows and whether a next page exists. Texts are in Turkish, or in English with language en. A tab that does not exist is refused.

### How do I automatically list Derimod deals on derimod.com.tr?

Ask an AI agent connected to Reduck to run reduck/derimod.com.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/derimod.com.tr/list_deals

### Is there a derimod.com.tr API to list Derimod deals?

You do not need one. "List Derimod deals" drives the real derimod.com.tr pages in a browser, so it works whether or not derimod.com.tr offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, language.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, has_next_page, total_results.

### Do I need to be logged in to derimod.com.tr?

No. It only uses pages of derimod.com.tr that are reachable without signing in.

### Does it change anything on derimod.com.tr, or only read data?

It only reads. It looks things up on derimod.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/derimod.com.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/derimod.com.tr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/derimod.com.tr/list_deals
