# Google Jobs Scrape using SerpAPI

## Overview

This automation **scrapes job listings from Google Jobs using SerpAPI with configurable search parameters stored in a Google Sheet**. It reads job titles, locations, and other settings from a Config sheet, generates all search combinations, queries SerpAPI with built-in pagination (up to 5 pages per search), deduplicates results across executions, and saves new job listings to a Raw sheet. It's designed for ongoing job monitoring where you want to catch new postings without duplicates.

## How It Works

```
Manual Trigger -> Read Config Sheet -> Generate Search Combinations -> SerpAPI Google Jobs (paginated) -> Split Results -> Deduplicate -> Save to Sheet
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Manual Trigger"] --> B["Google Sheets\nFetch Config"]
    B --> C["Generate Search Combos\nTitles x Locations"]
    C --> D["Limit"]
    D --> E["SerpAPI\nGoogle Jobs Search\n5 pages per query"]
    E --> F["Extract job_results"]
    F --> G["Split into individual jobs"]
    G --> H["Remove Duplicates\nAcross executions"]
    H --> I["Google Sheets\nAppend to Raw sheet"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style C fill:#3D5A80,color:#fff
    style E fill:#2C5F7C,color:#fff
    style H fill:#4A6D7C,color:#fff
    style I fill:#274C36,color:#fff
```

### Workflow Steps

1. **Manual Trigger** - Starts the scraping process.
2. **Fetch Config** - Reads search parameters from the Config sheet (job titles, locations, date window, exclude keywords).
3. **Generate Search Combinations** - Creates all title x location combinations (e.g., 8 titles x 2 locations = 16 searches).
4. **SerpAPI Request** - Queries Google Jobs with automatic pagination (up to 5 pages per search, 1 second between requests).
5. **Split Results** - Flattens paginated results into individual job listings.
6. **Remove Duplicates** - Uses job_id to deduplicate across multiple executions (10,000 item history).
7. **Save to Sheet** - Appends new jobs with title, company, location, description, job ID, and apply link.

## Integrations

- **SerpAPI** - Google Jobs search with pagination
- **Google Sheets** - Config storage and job listing output

## Setup

1. Import `Google_Jobs_Scrape_using_SerpAPI.json` into your n8n instance.
2. Update the SerpAPI key in the HTTP Request node.
3. Update Google Sheets credentials and document IDs.
4. Configure the Config sheet with your desired job titles, locations, and filters.
5. Run manually or add a Schedule Trigger for automated execution.
