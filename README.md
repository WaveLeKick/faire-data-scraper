[Faire Data Scraper](https://apify.com/devcake/faire-data-scraper?fpr=data)

# 🛒 Faire.com Wholesale Product Scraper

**Extract wholesale product data from Faire.com marketplace - prices, brand details, MOQs, lead times, and 84+ enrichment fields for retail sourcing.**

> **The fastest way to access US wholesale suppliers and distributors data from Faire's B2B marketplace. Extract product catalogs, wholesale pricing, and supplier intelligence for your retail business.**

---

## ❓ What is Faire.com Product Scraper?

A data extraction tool for [Faire.com](https://www.faire.com), the leading wholesale marketplace connecting 500,000+ retailers with US wholesale suppliers and brands worldwide. Get product listings, wholesale pricing, and comprehensive brand information for sourcing decisions from top distributors.

---

## 👥 Who is this for?

- 🏪 **Retail store owners** sourcing inventory from US wholesale suppliers
- 📦 **Dropshippers** finding high-margin products from reliable distributors
- 🛍️ **E-commerce sellers** expanding product catalogs with wholesale US inventory
- 🔍 **Sourcing agents** researching suppliers and comparing distributors for clients
- 📊 **Product researchers** analyzing market trends and wholesale pricing
- 👗 **Boutique owners** discovering US wholesale clothing brands
- 🏢 **Inventory managers** planning purchases with MOQ and lead time data

---

## 📦 What data do you get?

### 🏷️ Product Data

| Field | What It Tells You |
| --- | --- |
| Product name | Item description for your catalog |
| Retail price | What customers pay |
| Brand name | Supplier identity |
| Product URL | Direct link to source |
| Product images | Visual preview |

### 💲 Wholesale Pricing

| Field | What It Tells You |
| --- | --- |
| Wholesale price | Your actual cost per unit |
| Profit margin | Calculate: (Retail - Wholesale) / Retail |

### 🏭 Brand Enrichment (84+ fields)

| Category | Key Fields |
| --- | --- |
| 💰 **Pricing** | Minimum order, first order minimum, reorder minimum |
| 🚚 **Shipping** | Lead time days, estimated ship date |
| 🌍 **Location** | Country, city, ships from |
| 🏅 **Badges** | Eco-friendly, women-owned, handmade, organic |
| ⭐ **Reviews** | Rating, review count, star breakdown |
| 🎁 **Insider** | Discount percent, free shipping threshold |
| 📱 **Social** | Instagram handle, brand images |
| 🛒 **Retailer** | In-cart status, prior orders |

---

## 🏆 Why use this tool?

| Benefit | Business Value |
| --- | --- |
| 🔍 Product search | Find products across Faire marketplace |
| 🔗 URL support | Scrape specific searches, categories, or brands by URL |
| 💲 Retail prices | See what customers pay |
| 💵 Wholesale prices | Calculate margins before ordering |
| 📅 Lead times | Plan inventory delivery schedules |
| 📊 MOQ data | Know minimum spend upfront |
| 🏅 Brand badges | Target conscious consumers |
| ⭐ Reviews | Identify reliable suppliers |

---

## 🚀 Quick Start

1. 🔍 **Enter search keywords OR URLs** - What products are you looking for?
2. 📄 **Set pages to scrape** - Each page has ~60 products
3. ▶️ **Run the scraper** - Get your data in minutes

---

## Input Options

### 🔎 Search Keywords

Enter one or more product searches. Each query runs separately.

```
leather wallet
handmade jewelry
coffee accessories
```

### 🔗 URLs (Alternative to Keywords)

**New!** Now supports direct Faire URLs. Simply paste Faire links instead of keywords:

**Supported URL types:**

| URL Type | Example | What You Get |
| --- | --- | --- |
| 🔍 Search URLs | `https://www.faire.com/search?q=leather+wallet` | Products matching search |
| 📂 Category URLs | `https://www.faire.com/category/Home%20Decor` | All products in category |

**How to use URLs:**

```
https://www.faire.com/search?q=organic+skincare
https://www.faire.com/category/Jewelry/subcategory/Body%20Jewelry
https://www.faire.com/category/Accessories
```

> **Tip:** You can mix keywords and URLs in the same run. Keywords are converted to search URLs automatically.

### 📑 Pages to Scrape

Maximum pages per keyword. Default: 2 pages (~120 products)
Range: 1-50 pages (up to 3,000 products per keyword)

### 💲 Wholesale Pricing

Enable to see retailer-only wholesale prices.

### 🏷️ Brand Enrichment

Fetch additional brand details. ON by default for comprehensive data.

---

## 📋 Example Use Cases

### 🔍 Product Discovery

```
{
  "queries": ["leather wallet", "canvas bag"],
  "maxPages": 3,
  "wholesale": false
}
```

*Find products with retail prices*

### 🔗 Scrape by URL

```
{
  "urls": [
    "https://www.faire.com/search?q=organic+skincare",
    "https://www.faire.com/category/Jewelry/subcategory/Body%20Jewelry",
    "https://www.faire.com/category/Jewelry"
  ],
  "maxPages": 5,
  "wholesale": true
}
```

*Scrape specific searches or categories by URL*

### Full Sourcing Analysis

```
{
  "queries": ["organic skincare"],
  "maxPages": 5,
  "wholesale": true,
  "brandEnrichment": true,
  "maxBrands": 0
}
```

*Get wholesale pricing, MOQs, lead times, and all 84+ brand fields*

### ⚡ Quick Supplier Check

```
{
  "queries": ["candle"],
  "maxPages": 1,
  "wholesale": true,
  "brandEnrichment": true,
  "maxBrands": 10
}
```

*Fast lookup with wholesale pricing and limited brand enrichment*

---

## 📄 Sample Output

### Product Discovery

*Available to all users - no authentication required*

```
{
  "id": "p_awahq5r2zd",
  "name": "Embossed Leather Coin Purse",
  "brand_id": "b_9es4w2gupb",
  "brand_name": "Westrian International",
  "retail_price_usd": "$7.99",
  "wholesale_price_usd": null,
  "rating": "4.8",
  "review_count": 147,
  "image_url": "https://cdn.faire.com/fastly/b49648b1...png",
  "product_url": "https://www.faire.com/product/p_awahq5r2zd",
  "based_in_country": "USA",
  "is_new": false,
  "is_best_seller": false,
  "state": "FOR_SALE",
  "_search_query": "leather wallet",
  "_scraped_at": "2026-02-16T02:05:08.828123+00:00"
}
```

### Wholesale + Full Brand Data

```
{
  "id": "p_awahq5r2zd",
  "name": "Embossed Leather Coin Purse",
  "brand_id": "b_9es4w2gupb",
  "brand_name": "Westrian International",

  "retail_price_usd": "$7.99",
  "wholesale_price_usd": "$2.90",
  "wholesale_price_cents": 290,
  "currency": "USD",

  "rating": "4.8",
  "review_count": 147,
  "image_url": "https://cdn.faire.com/fastly/b49648b1...png",
  "product_url": "https://www.faire.com/product/p_awahq5r2zd",

  "based_in_country": "USA",
  "is_new": false,
  "is_best_seller": false,
  "state": "FOR_SALE",
  "preorderable": false,
  "is_promoted": false,

  "brand_location": "Roach, MO",
  "brand_country": "USA",
  "brand_min_order_cents": 15000,
  "brand_min_order_usd": "$150.00",
  "brand_primary_category": "ACCESSORIES",
  "brand_lead_time_days": 12,
  "brand_estimated_ship_date": "Feb 26-Mar 9",

  "brand_eco_friendly": false,
  "brand_women_owned": true,
  "brand_hand_made": false,

  "brand_profile_image": "https://cdn.faire.com/fastly/cd009994...png",
  "brand_banner_image": "https://cdn.faire.com/fastly/149c9821...jpeg",
  "brand_squared_image": "https://cdn.faire.com/fastly/b45886e6...png",

  "brand_rating": 4.8,
  "brand_reviews_count": 147,
  "brand_instagram": null,

  "brand_is_in_cart": false,
  "brand_has_prior_orders": false,
  "brand_has_retailer_data": true,

  "_search_query": "leather wallet",
  "_scraped_at": "2026-02-16T02:05:08.828123+00:00"
}
```

---

## ❓ Frequently Asked Questions

### What is Faire.com?

Faire is a B2B wholesale marketplace connecting retailers with US wholesale suppliers and distributors. It offers products across categories including clothing, home goods, jewelry, and more.

### Do I need a Faire account to use this scraper?

No account needed for basic product discovery with retail prices. Wholesale pricing requires retailer authentication (enabled with the wholesale option).

### Can I scrape US wholesale clothing suppliers?

Yes! Search queries like "clothing", "apparel", "fashion" will return products from US wholesale clothing distributors on Faire.

### How many products can I scrape?

Up to 3,000 products per keyword (50 pages × ~60 products/page). Run multiple keywords for larger datasets.

### Can I scrape specific Faire URLs?

Yes! The scraper supports direct URLs including search results, category pages, brand pages, and collections. Just paste the URL instead of a keyword.

### What's included in brand enrichment?

84+ fields including: MOQ, lead times, shipping estimates, brand badges (eco-friendly, women-owned), reviews, Instagram handles, and retailer-specific data.

### Can I filter by supplier location?

Yes! The output includes `brand_country` and `brand_location` fields. Filter your exported data for US-based distributors only.

### How accurate is the wholesale pricing?

Wholesale prices are extracted directly from Faire's API and reflect real-time retailer pricing. Prices vary by retailer status and promotions.

### What's the difference between retail and wholesale price?

Retail price = what end customers pay. Wholesale price = your cost as a retailer. The difference is your profit margin.

### Can I use this for dropshipping?

This tool extracts supplier data from Faire's marketplace. Use the data to evaluate US wholesale suppliers, MOQs, and margins for your dropshipping business.

### How often should I run the scraper?

Run weekly or monthly to track price changes, new products, and supplier updates. Each run is timestamped for historical comparison.

---

## 🔗 Related Tools

### 🏭 Faire Brand Extractor

**Looking for deep supplier analysis?** Check out our **[Faire Brand Extractor →](https://apify.com/devcake/faire-brand-extractor)**

> 🏭 **Research specific suppliers** - Get wholesale prices, customer reviews, ratings, and complete product catalogs for any Faire brand.

| Feature | Data Scraper (This Tool) | Brand Extractor |
| --- | --- | --- |
| **Input** | Search keywords, category URLs | Brand URLs, category URLs |
| **Purpose** | Product discovery across brands | Deep supplier analysis |
| **Reviews** | ❌ Rating counts only | ✅ Full text reviews + details |
| **Catalog** | Search/category results | Complete brand catalog |
| **Best For** | Finding products by keyword | Vetting specific suppliers |

**💡 Pro Tip:** Use both tools together! First, use the **Data Scraper** to discover interesting products and brands by keyword or category. Then, use the **Brand Extractor** to deep-dive into specific suppliers - read their reviews, get their full catalog, and verify their reliability.

---

**🚀 Ready to source smarter?**

  Start scraping Faire.com wholesale data today.

---