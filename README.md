# Walgreens Scraper
The Walgreens Scraper helps you gather structured product data directly from Walgreens pages without the usual manual hassle. It digs into product listings, pulls out the details that matter, and gives you clean datasets you can work with. If you need reliable Walgreens data for research, pricing, or analysis, this tool gets it done with minimal effort.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>Walgreens Scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This scraper collects product-level information from Walgreens, turning scattered page details into structured, ready-to-use data. It solves the problem of slow, inconsistent manual collection and is ideal for analysts, developers, and businesses that rely on up-to-date product insights.

### Why This Matters
- Quickly gathers product data at scale.
- Helps you track price changes and availability.
- Makes competitive and market analysis easier.
- Reduces manual research time.
- Produces clean, machine-readable output.

## Features
| Feature | Description |
|---------|-------------|
| Automated Product Extraction | Collects detailed product attributes directly from Walgreens pages. |
| Pricing & Availability Capture | Pulls list prices, unit prices, stock status, and restrictions. |
| High-Volume Capability | Handles large batches of URLs efficiently. |
| Structured Output | Returns clean JSON, CSV, XML, and other data formats. |
| URL-Flexible | Works with category pages, product pages, and filtered listings. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| articleId | Internal article identifier. |
| prodId | Main product identifier. |
| skuId | Unique SKU associated with the product. |
| productName | Standardized product name. |
| productDisplayName | Full display title as shown on the site. |
| brand | Brand or sub-brand name if available. |
| imageUrl | Primary product image. |
| productURL | Direct link to the product page. |
| upc | Universal product code. |
| gtin | Global trade item number. |
| productType | Product category or segment. |
| reviewCount | Number of user reviews. |
| averageRating | Average user rating. |
| priceInfo | Full pricing details including sale indicators. |
| offerList | Special offers or promotional details. |
| productSize | Declared size or volume. |
| retailUnitQty | Unit or quantity (e.g., “24 pack”). |
| isAgeRestricted | Whether age verification applies. |
| storeInventoryStatus | Real-time stock availability. |
| temperatureCode | Storage temperature classification. |
| shippingEnabled | Shipping availability. |
| feeEligible | Whether regulatory fees apply. |
| channelAvailabilityPrdCard | Store vs. online availability metadata. |

---

## Example Output

    [
      {
        "articleId": "000000000010159565",
        "prodId": "prod6089370",
        "skuId": "sku6080848",
        "productName": "American Lager Beer",
        "productDisplayName": "Miller Lite American Lager Beer",
        "productURL": "https://www.walgreens.com/store/c/miller-lite-american-lager-beer/ID=prod6089370-product",
        "imageUrl": "https://pics.walgreens.com/prodimg/508499/155.jpg",
        "productType": "Domestic Beer",
        "reviewCount": "62",
        "averageRating": "4.5",
        "priceInfo": {
          "regularPrice": "$16.99",
          "onSale": false
        },
        "retailUnitQty": "24 pack",
        "storeInventoryStatus": "In Stock",
        "isAgeRestricted": true
      }
    ]

---

## Directory Structure Tree

    Walgreens Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── walgreens_parser.py
    │   │   └── utils_normalize.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── urls.sample.txt
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Market analysts** use it to monitor trending products so they can guide strategy with timely data.
- **E-commerce teams** use it to compare pricing and availability, helping them stay competitive.
- **Retail researchers** use it to understand category shifts and promotional patterns, gaining clearer insight into consumer behavior.
- **Data scientists** use it to feed models with structured product, pricing, and review data for deeper analysis.
- **Brands** use it to verify how their products appear online and to track rating or review changes over time.

---

## FAQs

**Does this scraper work with both product and category URLs?**
Yes, it supports individual product pages as well as category-level listings that return multiple products.

**Is age-restricted content supported?**
The scraper retrieves age-restricted product data but does not bypass any legal requirements enforced by the website.

**How large can a batch of URLs be?**
It can handle large batches efficiently, though runtime will scale with the number of pages requested.

**What output formats are supported?**
JSON, CSV, XML, HTML table, and RSS are all available for download.

---

### Performance Benchmarks and Results

**Primary Metric:** Handles several hundred product pages per minute under typical load conditions.
**Reliability Metric:** Maintains a high success rate across large batches, with consistent stability even on long runs.
**Efficiency Metric:** Processes data with minimal resource overhead, keeping execution times predictable.
**Quality Metric:** Produces near-complete product records with strong consistency across fields, even in categories with limited metadata.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
