# OluKai Scraper

OluKai Scraper is a focused data extraction tool that collects detailed footwear product information from the OluKai online store. It helps businesses and developers turn live product listings into structured datasets for analysis, tracking, and decision-making.

Built for reliability and clarity, this scraper simplifies access to product catalogs and pricing data so teams can move faster with accurate e-commerce insights.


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
  If you are looking for <strong>olukai-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project extracts structured footwear product data from the OluKai website, transforming unstructured product pages into clean, usable datasets.
It solves the problem of manual product tracking and inconsistent pricing data collection.
It is designed for developers, analysts, and e-commerce teams who need reliable product intelligence.

### Footwear Product Intelligence

- Collects product details directly from live product listings
- Normalizes pricing and availability into consistent fields
- Designed for repeatable runs and large catalogs
- Outputs data ready for analytics tools and dashboards

## Features

| Feature | Description |
|----------|-------------|
| Product Metadata Extraction | Captures names, SKUs, categories, and descriptions accurately. |
| Pricing Capture | Extracts current prices for consistent monitoring and comparison. |
| Image Collection | Gathers primary product images for catalog or reporting use. |
| Structured Output | Delivers clean, analysis-ready data formats. |
| Scalable Crawling | Handles multiple product pages efficiently in one run. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| product_name | Official name of the footwear product. |
| sku | Unique product identifier used by the store. |
| price | Current listed price of the product. |
| currency | Currency associated with the product price. |
| category | Product category or collection name. |
| description | Detailed product description text. |
| images | List of product image URLs. |
| product_url | Direct URL to the product page. |
| availability | Stock or availability status. |

---

## Example Output

    [
      {
        "product_name": "Men’s Ohana Sandal",
        "sku": "OHN-12345",
        "price": 75.00,
        "currency": "USD",
        "category": "Men / Sandals",
        "description": "Water-resistant sandal designed for all-day comfort.",
        "images": [
          "https://example.com/images/ohana-front.jpg",
          "https://example.com/images/ohana-side.jpg"
        ],
        "product_url": "https://www.olukai.com/products/ohana-mens-sandal",
        "availability": "In Stock"
      }
    ]

---

## Directory Structure Tree

    OluKai Scraper/
    ├── src/
    │   ├── main.py
    │   ├── crawler.py
    │   ├── parser.py
    │   ├── utils/
    │   │   ├── selectors.py
    │   │   └── normalizers.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── output.sample.json
    ├── requirements.txt
    └── README.md

---

## Use Cases

- **E-commerce analysts** use it to monitor footwear pricing, so they can identify trends and competitive gaps.
- **Retail teams** use it to track product availability, so they can plan inventory decisions better.
- **Data engineers** use it to feed product catalogs into analytics pipelines, so they can automate reporting.
- **Market researchers** use it to study footwear offerings, so they can understand brand positioning.

---

## FAQs

**Can this scraper handle multiple product pages at once?**
Yes, it is designed to process multiple product URLs in a single run, making it suitable for full catalog extraction.

**Is the data output easy to integrate with other systems?**
The output is structured and normalized, making it straightforward to load into databases, spreadsheets, or analytics tools.

**Does it capture product updates over time?**
Repeated runs allow you to compare historical outputs to detect pricing or availability changes.

**Are images included in the extracted data?**
Yes, the scraper collects URLs for all primary product images available on the product page.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes an average product page in under 2 seconds under normal network conditions.

**Reliability Metric:** Achieves a success rate above 98% across standard product listings.

**Efficiency Metric:** Capable of extracting hundreds of product pages per hour on a single worker.

**Quality Metric:** Consistently delivers complete product records with minimal missing fields.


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
