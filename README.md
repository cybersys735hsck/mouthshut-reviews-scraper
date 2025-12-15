# Mouthshut Reviews Scraper

Mouthshut Reviews Scraper is a data extraction tool designed to collect detailed product and service reviews from MouthShut in a structured and reliable way. It helps businesses, analysts, and researchers turn user opinions into actionable insights while preserving original ratings, timestamps, and engagement metrics.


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
  If you are looking for <strong>mouthshut-reviews-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project extracts user-generated reviews from MouthShut with high accuracy and completeness.
It solves the challenge of manually collecting scattered review data by providing clean, structured outputs ready for analysis.
It is built for marketers, product managers, researchers, and data teams who rely on authentic customer feedback.

### Review Intelligence & Monitoring

- Collects full review content with ratings, authors, and timestamps
- Preserves original emojis, formatting, and multilingual text
- Captures engagement indicators such as view counts and posting device
- Supports multiple review pages in a single run

## Features

| Feature | Description |
|----------|-------------|
| Complete Review Metadata | Extracts titles, content, ratings (1–5), authors, dates, and views. |
| Device Detection | Identifies whether a review was posted via mobile or web. |
| Multilingual Support | Handles mixed-language content such as English and Hindi. |
| Raw Content Preservation | Keeps original formatting, emojis, and text structure. |
| Flexible Network Control | Allows optional proxy usage for stable data collection. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| title | Review headline with full Unicode support. |
| content | Complete review text with original formatting. |
| rating | Numeric rating on a 1–5 scale. |
| date | Relative or absolute timestamp as shown on the platform. |
| author | Username of the reviewer. |
| views | Number of views associated with the review. |
| via | Posting device indicator such as Mobile or Web. |

---

## Example Output

    [
        {
            "title": "Mahindra thar rozz the desibeat that own everyroad",
            "content": "When its come to raw power killer looks...",
            "rating": 5,
            "date": "15 days ago",
            "author": "yuvrajrajput640",
            "views": "50",
            "via": "Mobile"
        }
    ]

---

## Directory Structure Tree

    Mouthshut Reviews Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── review_parser.py
    │   │   └── text_utils.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.txt
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases

- **Brand managers** use it to monitor customer sentiment, so they can improve products and services.
- **Market researchers** use it to analyze review trends, so they can understand consumer behavior.
- **E-commerce teams** use it to compare competitor feedback, so they can identify strengths and gaps.
- **Data analysts** use it to build dashboards, so they can visualize review performance over time.

---

## FAQs

**Does it support multiple review pages at once?**
Yes, multiple product or service review URLs can be processed in a single run.

**Are ratings preserved in their original scale?**
Ratings are kept exactly as shown, using the native 1–5 scale.

**Can it handle non-English reviews?**
Yes, it supports multilingual content and mixed-language reviews without data loss.

**Is the output suitable for analytics tools?**
The structured format is ready for use in spreadsheets, databases, or BI dashboards.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes hundreds of reviews per minute depending on page size.

**Reliability Metric:** Maintains a high success rate with consistent data capture across runs.

**Efficiency Metric:** Optimized request handling minimizes unnecessary network usage.

**Quality Metric:** Ensures high data completeness with preserved formatting and accurate metadata.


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
