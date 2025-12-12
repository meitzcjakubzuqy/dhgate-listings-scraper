# DHgate Listings Scraper
DHgate Listings Scraper is a powerful tool for extracting structured product listings from DHgate search result pages. It helps businesses, analysts, and sellers collect actionable e-commerce data for pricing analysis, supplier research, and market intelligence at scale.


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
  If you are looking for <strong>dhgate-listings-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed product listing data from DHgate search URLs in a clean and structured format.
It solves the problem of manually collecting large volumes of supplier and product information.
It is designed for e-commerce sellers, dropshippers, analysts, and data-driven teams.

### Product Listings Intelligence for DHgate
- Collects comprehensive product metadata from search result pages
- Enables rapid comparison of prices, shipping options, and seller quality
- Supports scalable market research workflows
- Outputs structured data ready for analytics or automation pipelines

## Features
| Feature | Description |
|----------|-------------|
| Search URL Parsing | Extracts listings directly from DHgate search result pages. |
| Comprehensive Product Data | Captures titles, images, prices, ratings, coupons, and shipping details. |
| Seller Insights | Includes seller store URLs and feedback metrics. |
| Fast Data Collection | Optimized for efficient extraction of large result sets. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| itemCode | Unique listing identifier used by DHgate. |
| productId | Internal DHgate product reference ID. |
| productName | Full product title as shown in listings. |
| productDetailUrl | Direct URL to the product detail page. |
| imageUrl | Product thumbnail image URL. |
| price | Displayed product price. |
| minOrder | Minimum order quantity requirement. |
| feedbackPercent | Seller feedback rating percentage. |
| reviewCount | Total number of product reviews. |
| sellerStoreUrl | URL of the seller’s store page. |
| freeShipping | Indicates whether free shipping is available. |
| coupons | List of applicable discount coupons. |

---
## Example Output

    [
      {
        "itemCode": "989388595",
        "productId": "8aaaaeee9006250d019010cf825041a3",
        "productName": "Men Lace-up Shoes Four Season Sports Shoes Fashion Pattern Trainers Sneakers",
        "productDetailUrl": "https://www.dhgate.com/product/men-lace-up-shoes-four-season-sports-shoes/989388595.html",
        "imageUrl": "//img4.dhresource.com/webp/m/260x260/f3/albu/jc/y/13/74ff1a1b-f13c-455d-a62d-0fe210727235.jpg",
        "price": "US $14.90",
        "minOrder": "1 Piece",
        "feedbackPercent": "94.6%",
        "reviewCount": 20,
        "sellerStoreUrl": "https://www.dhgate.com/store/21901295",
        "freeShipping": true,
        "coupons": ["$4 off $30+"]
      }
    ]

---
## Directory Structure Tree

    DHgate Listings Scraper/
    ├── src/
    │   ├── main.py
    │   ├── parser/
    │   │   ├── listing_parser.py
    │   │   └── helpers.py
    │   ├── config/
    │   │   └── settings.json
    │   └── outputs/
    │       └── formatter.py
    ├── data/
    │   ├── sample_input.txt
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **E-commerce sellers** use it to analyze competitor pricing, so they can optimize product margins.
- **Dropshippers** use it to discover reliable suppliers, so they can source profitable products faster.
- **Market researchers** use it to monitor trends, so they can identify high-demand product categories.
- **Data analysts** use it to build pricing dashboards, so they can track changes over time.

---
## FAQs
**Does this scraper work with any DHgate page?**
It is designed specifically for DHgate search result pages, ensuring consistent and structured data extraction.

**Can it handle large numbers of listings?**
Yes, the scraper is optimized to process large result sets efficiently without compromising data quality.

**Is the output suitable for analytics tools?**
The structured JSON output is ready for direct use in analytics platforms, spreadsheets, or databases.

**Does it extract seller-level information?**
Yes, seller store URLs and feedback metrics are included where available.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes hundreds of product listings per minute under standard conditions.

**Reliability Metric:** Maintains a high success rate with consistent data extraction across search pages.

**Efficiency Metric:** Optimized parsing minimizes resource usage while handling large datasets.

**Quality Metric:** High data completeness with accurate pricing, ratings, and seller information.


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
