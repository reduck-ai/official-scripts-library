# Get CellphoneS product

Automatically get CellphoneS product on cellphones.com.vn. Read one product page of cellphones.com.vn (CellphoneS, Vietnam) from its link: name, price and price before the discount in Vietnamese dong, pictures, stock line with the shops that have it, delivery line, condition, rating with the reviews the page shows, versions (storage, configuration) and colours each with its price, promotions, bank offers, specifications, warranty and description. price, availability and shops are for the colour the site selects first, given in selected_variant. coupon says what the shopper must do to pay less than price, in the site's words: the prices for Smember members, for students and teachers, and the flash sale price for signed-in members. Another version of the product is a page of its own, with its link in versions. Prices and stock are for one province, Hồ Chí Minh unless province names another; ships_to is the province as the site names it. price is null when the site asks to contact it for the price. The page gives no delivery price. A link to a product that does not exist fails with a clear error.

- Site: cellphones.com.vn
- Address: `reduck/cellphones.com.vn/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cellphones.com.vn/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cellphones.com.vn/get-product
```

## Input

- `url` (string, required): The product's page, as Search CellphoneS products gives it, e.g. https://cellphones.com.vn/iphone-16.html
- `province` (string, optional): Province to show prices and stock for, as the site's picker names it. Default Hồ Chí Minh.

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price any shopper pays for the selected variant. Null when the page shows none (Liên hệ để báo giá).
- `shops` (array, required): The shops of the province that have the selected variant, as the page lists them.
- `colors` (array, required): The colours the page offers. Empty when it shows none.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words: the price or saving of Smember members, of students and teachers (HSSV, Giáo viên), and the flash sale price after sign-in. Null when the page shows none.
- `images` (array, required): The pictures of the page's gallery, main one first.
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it.
- `reviews` (array, required): The reviews the page shows first.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line, for example "2 Giờ Áp dụng một số khu vực tại Hồ Chí Minh" (2 hours, in some areas) or "Giao hàng từ 3-5 ngày" (3 to 5 days). Null when the page shows none.
- `included` (string | null, required): What is in the box.
- `ships_to` (string | null, required): The province the page names for its price and stock.
- `versions` (array, required): The versions of the product (Phiên bản), each a page of its own. Empty when there is one only.
- `warranty` (string | null, required)
- `condition` (string | null, required): The condition the page states: that of the used item shown, else the product's ("Máy mới 100%…" is brand new).
- `breadcrumb` (array, required)
- `flash_sale` (object | null, required): The flash sale of the product, for signed-in members. Null when there is none.
- `highlights` (string | null, required): The product's strong points, as the site writes them.
- `list_price` (number | null, required): The struck-through price beside price. Null when none.
- `order_note` (string | null, required): The line under the words of the order button: how fast it comes, or the deposit of a pre-order ("(Đặt trước 30.000.000đ - Thanh toán online)"). Null when the page shows none.
- `price_note` (string | null, required): The page's note on the price of a sale: its dates and its condition, for example that it needs a full payment online. Null when the page shows none.
- `price_text` (string | null, required): The words of the page for price.
- `product_id` (string, required)
- `promotions` (array, required): The gifts and offers that come with the product (Khuyến mãi đi kèm).
- `availability` (string | null, required): The stock line for the selected variant and the province, for example "Có 15 chi nhánh có hàng" (15 shops have it), "TẠM HẾT HÀNG" (out of stock), a sentence that says it is out of stock in the province but comes from another one or, for a used item, the shop that has it. Null for a pre-order, whose page shows no such line: order_note gives its deposit.
- `review_count` (integer | null, required)
- `payment_offers` (array, required): Savings tied to a bank or a means of payment (Ưu đãi thanh toán).
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `specifications` (array, required)
- `rating_breakdown` (array, required)
- `selected_variant` (object | null, required): The colour the page selects. Null when the product has none.
- `rating_attributes` (array, required)

## FAQ

### What does "Get CellphoneS product" do?

Read one product page of cellphones.com.vn (CellphoneS, Vietnam) from its link: name, price and price before the discount in Vietnamese dong, pictures, stock line with the shops that have it, delivery line, condition, rating with the reviews the page shows, versions (storage, configuration) and colours each with its price, promotions, bank offers, specifications, warranty and description. price, availability and shops are for the colour the site selects first, given in selected_variant. coupon says what the shopper must do to pay less than price, in the site's words: the prices for Smember members, for students and teachers, and the flash sale price for signed-in members. Another version of the product is a page of its own, with its link in versions. Prices and stock are for one province, Hồ Chí Minh unless province names another; ships_to is the province as the site names it. price is null when the site asks to contact it for the price. The page gives no delivery price. A link to a product that does not exist fails with a clear error.

### How do I automatically get CellphoneS product on cellphones.com.vn?

Ask an AI agent connected to Reduck to run reduck/cellphones.com.vn/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cellphones.com.vn/get-product

### Is there a cellphones.com.vn API to get CellphoneS product?

You do not need one. "Get CellphoneS product" drives the real cellphones.com.vn pages in a browser, so it works whether or not cellphones.com.vn offers an API for this.

### What information do I need to provide?

Required: url. Optional: province.

### What does it return?

It returns sku, url, name, brand, price, shops, colors, coupon, images, rating, reviews, currency, delivery, included, ships_to, versions, warranty, condition, breadcrumb, flash_sale, highlights, list_price, order_note, price_note, price_text, product_id, promotions, availability, review_count, payment_offers, shipping_price, specifications, rating_breakdown, selected_variant, rating_attributes.

### Do I need to be logged in to cellphones.com.vn?

No. It only uses pages of cellphones.com.vn that are reachable without signing in.

### Does it change anything on cellphones.com.vn, or only read data?

It only reads. It looks things up on cellphones.com.vn and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cellphones.com.vn/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cellphones.com.vn/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cellphones.com.vn/get-product
