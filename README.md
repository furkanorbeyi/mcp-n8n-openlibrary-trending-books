# OpenLibrary Daily Trending Books & Authors API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://openlibrary.org/trending/daily.json?limit=25` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/openlibrary-trending-books
- **Apify Actor ID:** `furkan_orbeyi/openlibrary-trending-books`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-openlibrary-trending-books": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/openlibrary-trending-books"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "key": "/works/OL17930368W",
  "title": "Atomic Habits",
  "author_name": [
    "James Clear"
  ],
  "author_key": [
    "OL7422948A"
  ],
  "cover_edition_key": "OL36647151M",
  "cover_height": 500,
  "cover_i": 12539702,
  "cover_width": 369,
  "ebook_access": "printdisabled",
  "edition_count": 42,
  "first_publish_year": 2016,
  "has_fulltext": true,
  "ia": [
    "hbitosatmicos0000jame",
    "hbitosatmicosumm0000jona",
    "die1methodeminim0000clea",
    "atomichabitseasy0000clea"
  ],
  "ia_collection": [
    "internetarchivebooks",
    "printdisabled"
  ],
  "language": [
    "ind",
    "tur",
    "ger",
    "por",
    "spa",
    "eng",
    "fre"
  ],
  "public_scan_b": false,
  "editions": {
    "numFound": 42,
    "start": 0,
    "numFoundExact": true,
    "docs": [
      {
        "key": "/books/OL27918581M",
        "title": "Atomic Habits",
        "subtitle": "An Easy & Proven Way to Build Good Habits & Break Bad Ones",
        "cover_i": 15267567,
        "cover_width": 500,
        "cover_height": 756,
        "language": [
          "eng"
        ],
        "ia": [
          "atomichabitseasy0000clea"
        ],
        "ia_collection": [
          "internetarchivebooks",
          "printdisabled"
        ],
        "ebook_access": "printdisabled",
        "has_fulltext": true,
        "public_scan_b": false,
        "providers": [
          {
            "access": "sample",
            "format": "web",
            "price": null,
            "url": "https://archive.org/details/atomichabitseasy0000clea?view=theater&wrapper=false",
            "provider_name": "ia",
            "source_url": null,
            "feed_name": "Internet Archive"
          }
        ],
        "availability": {
          "status": "private",
          "available_to_browse": false,
          "available_to_borrow": false,
          "available_to_waitlist": false,
          "is_printdisabled": true,
          "is_readable": false,
          "is_lendable": false,
          "is_previewable": true,
          "identifier": "atomichabitseasy0000clea",
          "isbn": "9781847941831",
          "oclc": null,
          "openlibrary_work": "OL17930368W",
          "openlibrary_edition": "OL27918581M",
          "last_loan_date": null,
          "num_waitlist": null,
          "last_waitlist_date": null,
          "is_restricted": true,
          "is_browseable": false,
          "__src__": "core.models.lending.get_availability"
        }
      }
    ]
  },
  "providers": [],
  "_sourceUrl": "https://openlibrary.org/trending/daily.json?limit=25",
  "_extractedAt": "2026-11-28T11:32:15.497Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~openlibrary-trending-books/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
