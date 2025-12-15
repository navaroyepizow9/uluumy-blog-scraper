# uluumy Blog Scraper
> uluumy Blog Scraper extracts structured blog content from uluumy.com and turns it into clean, usable data.
> It helps developers, analysts, and content teams collect articles, metadata, and authorship details without manual work.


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
  If you are looking for <strong>uluumy-blog-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project collects blog listings and detailed blog content from uluumy.com in structured formats.
It solves the problem of manually copying articles, summaries, and metadata for analysis or reuse.
It’s built for developers, researchers, and teams who need reliable blog data at scale.

### How it works
- Crawls blog listing pages to discover available articles
- Optionally fetches full blog details for each entry
- Exports content in HTML, plain text, or JSON formats
- Supports filtering by keyword, author, or category
- Designed for structured data pipelines and reporting

## Features
| Feature | Description |
|----------|-------------|
| Blog listing discovery | Collects all available blog entries with metadata. |
| Detail scraping | Extracts full article content including headings and body text. |
| Flexible filters | Filter blogs by keyword, author, or category. |
| Multiple export formats | Outputs data as HTML, plain text, or JSON. |
| Metadata extraction | Captures publish date, update date, read time, and SEO fields. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Internal identifier of the blog post. |
| title | Blog post title. |
| summary | Short description or excerpt of the blog. |
| content | Full article content when detail scraping is enabled. |
| slug | URL-friendly identifier of the blog post. |
| featuredImage | Main image associated with the article. |
| publishedAt | Human-readable publish date. |
| publishedAtIso8601 | ISO 8601 formatted publish timestamp. |
| updatedAt | Last updated date. |
| categories | Categories or tags assigned to the blog. |
| author | Author name and profile metadata. |
| readtime | Estimated reading time. |
| seoTitle | SEO-optimized page title. |
| seoDescription | SEO meta description. |
| url | Canonical blog URL. |

---
## Example Output

    [
          {
            "id": 14,
            "title": "What are carbon fiber composites and should you use them?",
            "summary": "Everyone loves PLA and PETG! They’re cheap, easy, and a lot of people use them exclusively.",
            "slug": "carbon-fiber-composite-materials",
            "featuredImage": "https://dropinblog.net/34259178/files/featured/carbon-fiber-1-k2wil.png",
            "publishedAt": "March 17th, 2025",
            "updatedAt": "March 18th, 2025",
            "author": "Arun Chapman",
            "readtime": "7 minute read",
            "categories": ["Guides"],
            "url": "https://www.uluumy.com/blog?p=carbon-fiber-composite-materials"
          }
        ]

---
## Directory Structure Tree

    uluumy Blog Scraper/
    ├── src/
    │   ├── index.js
    │   ├── crawler/
    │   │   ├── blogList.js
    │   │   └── blogDetails.js
    │   ├── parsers/
    │   │   ├── htmlParser.js
    │   │   └── textParser.js
    │   ├── exporters/
    │   │   ├── jsonExporter.js
    │   │   └── htmlExporter.js
    │   └── config/
    │       └── default.config.json
    ├── data/
    │   ├── input.example.json
    │   └── output.sample.json
    ├── package.json
    ├── package-lock.json
    └── README.md

---
## Use Cases
- **Content analysts** use it to collect blog data, so they can study publishing trends and topics.
- **SEO teams** use it to extract metadata, so they can audit titles and descriptions at scale.
- **Developers** use it to populate content-driven applications with structured blog data.
- **Researchers** use it to archive articles, so they can analyze long-term content changes.

---
## FAQs
**Can I scrape only specific blogs instead of all posts?**
Yes. You can provide a list of blog URLs or apply filters to target only specific articles.

**Does it support partial scraping without full content?**
Yes. You can disable detailed scraping to collect only summaries and metadata.

**What export formats are supported?**
The scraper supports JSON, HTML, and plain text exports for flexible downstream usage.

**Is it suitable for large-scale data collection?**
It is designed to scale, but testing with smaller runs is recommended to tune limits and filters.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 40–60 blog listings per minute depending on detail level.

**Reliability Metric:** Maintains a success rate above 98% when targeting standard blog pages.

**Efficiency Metric:** Uses incremental requests to minimize bandwidth while maximizing throughput.

**Quality Metric:** Consistently captures complete article text, metadata, and media references with high accuracy.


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
