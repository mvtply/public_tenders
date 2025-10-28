# EU Public Tenders Scraper

A low-cost, automated web scraping system for collecting and aggregating public tender opportunities from EU member states, with a focus on Germany, the Netherlands, France, Austria, and Switzerland.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Data Sources](#data-sources)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Configuration](#configuration)
- [Data Schema](#data-schema)
- [Deployment](#deployment)
- [Cost Estimation](#cost-estimation)
- [Scraping Strategy](#scraping-strategy)
- [Translation & Localization](#translation--localization)
- [Compliance](#compliance)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

This project provides an automated solution for monitoring public procurement opportunities across multiple European jurisdictions. All data is collected, translated to English, and stored in a Redis database for efficient retrieval.

**Geographic Coverage:**
- 🇪🇺 EU-wide (via TED - Tenders Electronic Daily)
- 🇩🇪 Germany (Bund.de, eVergabe)
- 🇳🇱 Netherlands (TenderNed)
- 🇫🇷 France (BOAMP)
- 🇦🇹 Austria (national portals)
- 🇨🇭 Switzerland (simap.ch)

**Key Objectives:**
- Minimize operational costs (< $20/month)
- Maintain 30-day rolling window of tender data
- Provide English-only data storage
- Ensure compliance with scraping best practices

---

## Features

- ✅ **Multi-source scraping**: Aggregates tenders from 6+ European sources
- ✅ **Automated translation**: Converts all content to English using translation APIs
- ✅ **Intelligent scheduling**: RSS/subscription-based updates where available, daily scraping otherwise
- ✅ **Deduplication**: Robust logic to prevent duplicate entries
- ✅ **Auto-cleanup**: Automatic removal of data older than 30 days
- ✅ **Cost-optimized**: Designed for minimal GCP and API costs
- ✅ **Redis storage**: Fast, efficient data storage and retrieval
- ✅ **Containerized**: Single Docker container for easy deployment

---

## Architecture

```
┌─────────────────────────────────────────┐
│      GCP Container (Cloud Run/VM)       │
│                                          │
│  ┌────────────────────────────────┐    │
│  │   Cron Scheduler (crontab)     │    │
│  └────────────┬───────────────────┘    │
│               │                         │
│  ┌────────────▼───────────────────┐    │
│  │    Scraper Scripts (Python)    │    │
│  │  - TED Scraper                 │    │
│  │  - Germany Scraper             │    │
│  │  - Netherlands Scraper         │    │
│  │  - France Scraper              │    │
│  │  - Austria Scraper             │    │
│  │  - Switzerland Scraper         │    │
│  └────────────┬───────────────────┘    │
│               │                         │
│  ┌────────────▼───────────────────┐    │
│  │    Data Processing Pipeline    │    │
│  │  - Language Detection          │    │
│  │  - Translation (API)           │    │
│  │  - Validation                  │    │
│  │  - Normalization               │    │
│  │  - Deduplication Check         │    │
│  └────────────┬───────────────────┘    │
│               │                         │
└───────────────┼─────────────────────────┘
                │
        ┌───────▼────────┐
        │  Translation   │
        │  API Service   │
        │ (Google/DeepL) │
        └───────┬────────┘
                │
        ┌───────▼────────┐
        │  Redis Cloud   │
        │   (GCP Region) │
        │                │
        │  - Tender Data │
        │  - Dedup Index │
        │  - Translation │
        │    Cache       │
        └────────────────┘
```

### Infrastructure Components

**GCP:**
- Single container (Cloud Run or e2-micro VM)
- Secret Manager for API keys
- Container Registry for Docker images

**Redis Cloud:**
- Managed Redis instance (hosted on GCP region)
- Free tier or low-cost tier
- 30-day data retention with automatic TTL

**External APIs:**
- Google Cloud Translation API or DeepL
- Cost-optimized with aggressive caching

---

## Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Runtime** | Python 3.11+ | Core language |
| **Containerization** | Docker | Packaging and deployment |
| **Scheduling** | Cron | Job scheduling |
| **HTTP Client** | requests/httpx | API calls and web requests |
| **HTML Parsing** | BeautifulSoup4, lxml | Static content parsing |
| **JS Rendering** | Playwright (optional) | JavaScript-heavy sites |
| **RSS Parsing** | feedparser | Feed-based scraping |
| **Language Detection** | langdetect | Automatic language identification |
| **Translation** | Google Translate API | Content translation |
| **Database** | Redis Cloud | Data storage and caching |
| **Redis Client** | redis-py | Python Redis interface |

---

## Data Sources

| Country | Primary Source | Update Method | Frequency |
|---------|---------------|---------------|-----------|
| EU-wide | [TED](https://ted.europa.eu/) | RSS/API | Hourly |
| Germany | [Bund.de](https://www.bund.de/) | Web/RSS | Daily |
| Germany | eVergabe | Web scraping | Daily |
| Netherlands | [TenderNed](https://www.tenderned.nl/) | Web scraping | Daily |
| France | [BOAMP](https://www.boamp.fr/) | Web/RSS | Daily |
| Austria | Various portals | Web scraping | Daily |
| Switzerland | [simap.ch](https://www.simap.ch/) | Web scraping | Daily |

---

## Getting Started

### Prerequisites

- Docker Desktop or Docker Engine
- GCP account with billing enabled
- Redis Cloud account
- Google Cloud Translation API key (or DeepL API key)
- Git

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/public_tenders.git
   cd public_tenders
   ```

2. **Set up environment variables:**
   ```bash
   cp .env.example .env
   # Edit .env with your credentials
   ```

3. **Build Docker image:**
   ```bash
   docker build -t eu-tenders-scraper .
   ```

4. **Run locally (for testing):**
   ```bash
   docker run --env-file .env eu-tenders-scraper
   ```

### Configuration

Create a `.env` file with the following variables:

```env
# Redis Configuration
REDIS_HOST=your-redis-cloud-endpoint.redislabs.com
REDIS_PORT=12345
REDIS_PASSWORD=your-redis-password
REDIS_DB=0

# Translation API
TRANSLATION_API_KEY=your-google-translation-api-key
TRANSLATION_SERVICE=google  # or 'deepl'

# Scraping Configuration
SCRAPE_INTERVAL_HOURS=24
TED_RSS_URL=https://ted.europa.eu/...
USER_AGENT=Mozilla/5.0 (compatible; EU-Tender-Bot/1.0)

# Logging
LOG_LEVEL=INFO
LOG_FILE=/var/log/tenders.log

# Data Retention
DATA_RETENTION_DAYS=30
```

---

## Data Schema

### Redis Data Structures

#### Tender Records (Hash)
```
Key: tender:{country}:{source_reference}

Fields:
  - tender_id: Unique identifier
  - source_reference: Original ID from source
  - source_platform: TED, TenderNed, etc.
  - country_code: ISO 3166-1 alpha-2
  - title_en: English title
  - description_en: English description
  - original_language: Source language code
  - publishing_authority: Organization name
  - publication_date: ISO 8601 timestamp
  - deadline_date: ISO 8601 timestamp
  - estimated_value: Numeric value
  - currency: ISO 4217 code
  - cpv_codes: JSON array of CPV codes
  - source_url: Original tender URL
  - document_urls: JSON array of document links
  - contact_info: JSON object
  - created_at: Creation timestamp
  - scrape_timestamp: Last scrape timestamp

TTL: 30 days from publication_date
```

#### Deduplication Index (Set)
```
Key: tender:index:{country}:{date}
Members: source_reference values
TTL: 35 days
```

#### Country Index (Sorted Set)
```
Key: tenders:country:{country_code}
Score: publication_date timestamp
Members: tender_id values
TTL: 35 days
```

#### CPV Code Index (Set)
```
Key: tenders:cpv:{cpv_code}
Members: tender_id values
TTL: 35 days
```

#### Translation Cache (Hash)
```
Key: translation:{source_lang}:{md5_hash}
Fields:
  - text_en: Translated text
  - translated_at: Translation timestamp
TTL: 90 days
```

### Querying Examples

**Get all tenders from Germany:**
```python
tender_ids = redis.zrange('tenders:country:DE', 0, -1)
for tid in tender_ids:
    tender = redis.hgetall(f'tender:DE:{tid}')
```

**Get tenders by CPV code:**
```python
tender_ids = redis.smembers('tenders:cpv:45000000')  # Construction work
```

**Get recent tenders (last 7 days):**
```python
week_ago = int((datetime.now() - timedelta(days=7)).timestamp())
tender_ids = redis.zrangebyscore('tenders:country:DE', week_ago, '+inf')
```

---

## Deployment

### GCP Cloud Run (Recommended)

1. **Build and push to Container Registry:**
   ```bash
   gcloud builds submit --tag gcr.io/YOUR_PROJECT_ID/eu-tenders-scraper
   ```

2. **Deploy to Cloud Run:**
   ```bash
   gcloud run deploy eu-tenders-scraper \
     --image gcr.io/YOUR_PROJECT_ID/eu-tenders-scraper \
     --platform managed \
     --region europe-west1 \
     --memory 512Mi \
     --set-env-vars "$(cat .env | xargs)"
   ```

3. **Set up Cloud Scheduler to trigger:**
   ```bash
   gcloud scheduler jobs create http ted-scraper-job \
     --schedule="0 * * * *" \
     --uri="https://YOUR_CLOUD_RUN_URL/scrape/ted" \
     --http-method=POST
   ```

### GCP Compute Engine (Alternative)

1. **Create e2-micro instance:**
   ```bash
   gcloud compute instances create-with-container eu-tenders-vm \
     --container-image=gcr.io/YOUR_PROJECT_ID/eu-tenders-scraper \
     --machine-type=e2-micro \
     --zone=europe-west1-b
   ```

2. **Cron jobs run automatically inside container**

---

## Cost Estimation

| Service | Tier | Monthly Cost |
|---------|------|--------------|
| **GCP Cloud Run** | 512MB RAM, minimal CPU | ~$5-10 |
| **GCP Compute Engine e2-micro** | 1GB RAM, 2 vCPUs | ~$7 |
| **Redis Cloud** | Free tier (30MB) | $0 |
| **Redis Cloud** | 100MB tier | ~$5 |
| **Google Translation API** | ~7.5M chars/month (with caching) | ~$0.15 |
| **Egress Traffic** | Minimal | ~$0.50 |
| **Total** | | **~$13-23/month** |

### Cost Optimization Tips
- Aggressive translation caching (50%+ hit rate)
- Use RSS feeds instead of scraping where possible
- Limit description length for translation (first 1000 chars)
- Implement smart scraping (only new tenders)
- Use Cloud Run to scale to zero during inactivity

---

## Scraping Strategy

### Best Practices Implemented

✅ **Respect robots.txt** - All scrapers check and honor robots.txt
✅ **Rate limiting** - 2-3 second delays between requests
✅ **User-Agent headers** - Proper identification as a bot
✅ **Error handling** - Graceful failures with retry logic
✅ **Logging** - Comprehensive logging of all operations
✅ **Session pooling** - Reuse connections for efficiency

### Cron Schedule

```cron
# TED (hourly - subscription-based)
0 * * * * python /app/scrapers/ted_scraper.py

# Daily scrapers (staggered to avoid load spikes)
0 1 * * * python /app/scrapers/germany_scraper.py
0 2 * * * python /app/scrapers/netherlands_scraper.py
0 3 * * * python /app/scrapers/france_scraper.py
0 4 * * * python /app/scrapers/austria_scraper.py
0 5 * * * python /app/scrapers/switzerland_scraper.py

# Cleanup old data (daily at 6 AM)
0 6 * * * python /app/utils/cleanup.py

# Health check (every 6 hours)
0 */6 * * * python /app/utils/health_check.py
```

---

## Translation & Localization

### Translation Flow

1. **Language Detection** - Automatic detection using `langdetect`
2. **Cache Check** - Look up translation in Redis cache
3. **API Call** - If cache miss, call translation API
4. **Cache Store** - Store translation for future use
5. **Return** - Return English text

### Supported Source Languages

- German (de)
- Dutch (nl)
- French (fr)
- Italian (it)
- English (en) - pass-through

### Translation Caching

To minimize API costs:
- MD5 hash of source text used as cache key
- 90-day TTL for translation cache
- Expected cache hit rate: 50-60%
- Batch translation for multiple items when possible

---

## Compliance

### Legal Considerations

⚖️ **Data Sources**: All data sources are public procurement databases
⚖️ **Robots.txt**: Strict adherence to robots.txt directives
⚖️ **Rate Limiting**: Conservative request rates (1-2 req/sec)
⚖️ **Terms of Service**: Compliance with each platform's ToS
⚖️ **GDPR**: Minimal personal data collection, 30-day retention
⚖️ **Attribution**: Proper source attribution for all tenders

### Ethical Scraping

This project follows ethical scraping principles:
- Public data only (no authentication bypass)
- Minimal server load (respectful request rates)
- Clear bot identification (User-Agent header)
- No circumvention of access controls
- Compliance with legal requirements

---

## Project Structure

```
public_tenders/
├── Dockerfile
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
├── LICENSE
├── config/
│   ├── scraper_config.yaml       # Scraper configurations
│   └── redis_config.py            # Redis connection settings
├── scrapers/
│   ├── __init__.py
│   ├── base_scraper.py            # Base scraper class
│   ├── ted_scraper.py             # TED (EU-wide)
│   ├── germany_scraper.py         # German sources
│   ├── netherlands_scraper.py     # TenderNed
│   ├── france_scraper.py          # BOAMP
│   ├── austria_scraper.py         # Austrian portals
│   └── switzerland_scraper.py     # simap.ch
├── services/
│   ├── __init__.py
│   ├── redis_service.py           # Redis operations
│   ├── translation_service.py     # Translation API wrapper
│   └── deduplication_service.py   # Deduplication logic
├── utils/
│   ├── __init__.py
│   ├── logger.py                  # Logging configuration
│   ├── validators.py              # Data validation
│   ├── cleanup.py                 # TTL cleanup script
│   └── health_check.py            # System health monitoring
├── tests/
│   ├── test_scrapers.py
│   ├── test_services.py
│   └── test_utils.py
└── scripts/
    └── setup_cron.sh              # Cron job setup script
```

---

## Contributing

This project is currently in active development. Contributions are welcome!

### Development Setup

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Run tests (`pytest tests/`)
5. Commit your changes (`git commit -m 'Add amazing feature'`)
6. Push to the branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

### Code Style

- Follow PEP 8 guidelines
- Use type hints where possible
- Write docstrings for all functions
- Include unit tests for new features

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

- [TED (Tenders Electronic Daily)](https://ted.europa.eu/) - EU-wide procurement database
- [Redis](https://redis.io/) - In-memory data structure store
- [Google Cloud Platform](https://cloud.google.com/) - Cloud infrastructure
- All the national procurement platforms for providing public tender data

---

## Support

For issues, questions, or contributions:
- Open an issue on GitHub
- Contact: [your-email@example.com]

---

**Disclaimer**: This tool is designed for legitimate business intelligence and research purposes. Users are responsible for ensuring their use complies with applicable laws and the terms of service of data sources.
