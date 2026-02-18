# Hivemind Mock Intelligence API - Comprehensive Reference

**Version**: 1.0.0 | **Port**: 8001 | **Framework**: FastAPI | **Last Updated**: 2026-02-15

This is the **single source of truth** for the Hivemind Mock Intelligence Service API. Every field name, enum value, response shape, and behavior described here is verified against the actual `mock_service.py` implementation. Use this document to build any frontend that consumes this API.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Quick Start](#2-quick-start)
3. [Authentication](#3-authentication)
4. [CORS](#4-cors)
5. [Response Envelope](#5-response-envelope)
6. [Error Handling](#6-error-handling)
7. [Custom Portfolio System](#7-custom-portfolio-system)
8. [Data Types & Enums Reference](#8-data-types--enums-reference)
9. [Endpoint Reference](#9-endpoint-reference)
   - 9.1 [GET /api/health](#91-get-apihealth)
   - 9.2 [GET /api/articles](#92-get-apiarticles)
   - 9.3 [GET /api/articles/{id}](#93-get-apiarticlesid)
   - 9.4 [GET /api/articles/{id}/full](#94-get-apiarticlesidfull)
   - 9.5 [GET /api/articles/{id}/relevance](#95-get-apiarticlesidrelevance)
   - 9.6 [GET /api/articles/{id}/summary](#96-get-apiarticlesidsummary)
   - 9.7 [GET /api/discovery/today](#97-get-apidiscoverytoday)
   - 9.8 [GET /api/risk/alerts](#98-get-apiriskalerts)
   - 9.9 [GET /api/risk/exposure](#99-get-apiriskexposure)
   - 9.10 [GET /api/digest/today](#910-get-apidigesttoday)
   - 9.11 [GET /api/alerts/history](#911-get-apialertshistory)
   - 9.12 [GET /api/narratives/active](#912-get-apinarrativesactive)
   - 9.13 [GET /api/portfolios](#913-get-apiportfolios)
   - 9.14 [GET /api/portfolios/{id}/holdings](#914-get-apiportfoliosidholdings)
   - 9.15 [GET /api/explore/entity/{ticker}](#915-get-apiexploreentityticker)
   - 9.16 [GET /api/explore/search](#916-get-apiexploresearch)
   - 9.17 [POST /api/dashboard](#917-post-apidashboard)
   - 9.18 [POST /api/signals/aggregate](#918-post-apisignalsaggregate)
10. [Enrichment Schema Deep Dive (Stream 1)](#10-enrichment-schema-deep-dive-stream-1)
11. [Knowledge Graph Reference](#11-knowledge-graph-reference)
12. [Supported Tickers (Complete List)](#12-supported-tickers-complete-list)
13. [Upstream Scraper API Reference](#13-upstream-scraper-api-reference)
14. [Frontend Integration Patterns](#14-frontend-integration-patterns)
15. [Data Lifecycle & Timing](#15-data-lifecycle--timing)
16. [Endpoint Summary Table](#16-endpoint-summary-table)

---

## 1. Architecture Overview

```
External Scraper API (159.89.162.233:5000)
  |
  |  Polls every 5 min via GET /articles/feed?ticker=<27 tickers>&limit=100
  |  Returns ~2-4 real financial articles per poll cycle
  |  Cursor-based: tracks last timestamp to avoid re-fetching
  v
Mock Intelligence Service (localhost:8001)
  |
  |  For each new article:
  |    Step 1: Entity extraction (ticker -> company resolution)
  |    Step 2: Signal detection (keyword matching, 11 types)
  |    Step 3: Graph context lookup (static 27-company graph)
  |    Step 4: Narrative assignment (deterministic grouping by ticker+signal+week)
  |    Step 5: Historical pattern generation (template-based)
  |    Step 6: Contradiction detection (sentiment reversal within narrative)
  |    Step 7: Relevance scoring (7-tier against default portfolio)
  |    Step 8: Processing (discovery, risk, alerts, summaries)
  |
  |  Stores everything in SQLite (mock_intelligence.db)
  v
FastAPI REST Endpoints (18 endpoints)
  |
  |  GET endpoints read from SQLite
  |  POST endpoints compute on-the-fly from stored enrichment
  |  X-Portfolio header or POST body for custom portfolio
  v
Frontend Application
```

**Key design principles:**
- **Zero LLM cost**: All intelligence is generated via keyword matching, templates, and static graph lookups
- **Real articles**: Polls actual financial news from a live scraper, not synthetic data
- **Deterministic**: Same article always produces the same enrichment (seeded by article ID)
- **Always produces output**: Every article generates all 8 output streams; no empty results
- **Plug-and-play**: Each engine function has typed inputs/outputs so real inference can replace mock logic

---

## 2. Quick Start

```bash
# Start the service
python mock_service.py
# Or: uvicorn mock_service:app --host 0.0.0.0 --port 8001 --reload

# Health check (no auth required)
curl http://localhost:8001/api/health

# Authenticated request
curl -H "X-API-Key: hm-dev-key-change-in-prod" \
     http://localhost:8001/api/articles?limit=5

# Custom portfolio
curl -H "X-API-Key: hm-dev-key-change-in-prod" \
     -H "X-Portfolio: AAPL:30,GOOGL:25,TSLA:20,JPM:15,XOM:10" \
     http://localhost:8001/api/articles/12345/relevance
```

**Interactive docs**: http://localhost:8001/docs (Swagger UI) | http://localhost:8001/redoc (ReDoc)

---

## 3. Authentication

All endpoints except the following require an `X-API-Key` header:
- `GET /api/health`
- `GET /docs`
- `GET /openapi.json`
- `GET /redoc`

| Header | Value |
|--------|-------|
| `X-API-Key` | `hm-dev-key-change-in-prod` |

Override via environment variable: `INTELLIGENCE_API_KEY`

**Unauthorized response** (HTTP 401):
```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Invalid or missing API key"
  }
}
```

**Important**: The error response for 401 does NOT use the standard envelope. It returns `{"error": {...}}` directly as a `JSONResponse`.

---

## 4. CORS

CORS is fully open for development:
```python
allow_origins=["*"]
allow_methods=["*"]
allow_headers=["*"]
```

All origins, methods, and headers are permitted. No preflight issues during frontend development.

---

## 5. Response Envelope

Every successful response uses this consistent envelope:

```json
{
  "data": <object or array>,
  "meta": {
    <optional key-value pairs>
  }
}
```

### Rules

| Scenario | `data` type | `meta` contents |
|----------|------------|-----------------|
| Single object (e.g., single article) | `{}` | `{}` (empty meta) |
| Array of items | `[...]` | `{"count": N}` where N = array length |
| Paginated list | `[...]` | `{"count": N, "total": T, "next_cursor": C}` |
| Dashboard POST | `{}` | `{"portfolio_hash": "...", "holdings_count": N, "computed_at": "...", "sections_included": [...]}` |
| Signals POST | `{}` | `{"count": N, "days_analyzed": D, "holdings_count": H, "computed_at": "..."}` |

**The `count` field is automatically added whenever `data` is a list.** It equals `len(data)`.

### Examples

Single object response:
```json
{
  "data": {
    "status": "healthy",
    "articles_count": 2252
  },
  "meta": {}
}
```

Array response:
```json
{
  "data": [
    {"ticker": "AAPL", "name": "Apple Inc.", "sector": "Information Technology"},
    {"ticker": "MSFT", "name": "Microsoft Corp.", "sector": "Information Technology"}
  ],
  "meta": {"count": 2}
}
```

Paginated response:
```json
{
  "data": [...],
  "meta": {"count": 20, "total": 2252, "next_cursor": 12428100}
}
```

---

## 6. Error Handling

Errors do NOT use the envelope. They return `{"error": {...}}` directly.

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Article 999999 not found"
  }
}
```

### Error Codes

| HTTP Status | Code | Trigger | Example |
|-------------|------|---------|---------|
| 401 | `UNAUTHORIZED` | Missing or invalid `X-API-Key` header | Any authenticated endpoint without key |
| 400 | `MISSING_HOLDINGS` | POST body has empty or missing `holdings` array | `POST /api/dashboard` with `{"holdings": []}` |
| 400 | `INVALID_INCLUDE` | Unknown section name in `include` array | `{"include": ["digest", "foobar"]}` |
| 404 | `NOT_FOUND` | Article ID or entity ticker doesn't exist | `GET /api/articles/999999` |
| 404 | `NOT_FOUND` | Portfolio ID doesn't match `pf_demo_growth` | `GET /api/portfolios/wrong_id/holdings` |
| 422 | *(Pydantic)* | Malformed request body (wrong types, missing required fields) | `POST /api/dashboard` with string instead of number |

### Difference: 400 vs 404 vs 422

- **400**: Your request structure is valid JSON but the business logic rejects it (empty holdings, unknown section)
- **404**: The resource you requested doesn't exist in the database
- **422**: Your request body is malformed (Pydantic validation failure, FastAPI auto-generates this)

---

## 7. Custom Portfolio System

The API supports two ways to provide a custom portfolio. When no custom portfolio is provided, the built-in 10-holding demo portfolio is used.

### Method 1: X-Portfolio Header (GET endpoints)

**Format**: `TICKER:WEIGHT_PCT,TICKER:WEIGHT_PCT,...`

Weights are **percentage points** (not decimal fractions). Internally converted to fractions by dividing by 100. They do NOT need to sum to 100.

```
X-Portfolio: AAPL:30,GOOGL:25,TSLA:20,JPM:15,XOM:10
```

**Parsing rules:**
- Tickers are uppercased automatically
- Whitespace around entries and colons is trimmed
- Entries without a colon are silently skipped
- Non-numeric weights are silently skipped
- If all entries are invalid, falls back to demo portfolio (returns `None`)

**Supported on these GET endpoints:**
| Endpoint | Effect |
|----------|--------|
| `/api/articles/{id}/relevance` | Recomputes relevance against custom portfolio |
| `/api/articles/{id}/summary` | Generates summaries for custom holdings |
| `/api/articles/{id}/full` | Recomputes relevance + summaries |
| `/api/discovery/today` | Finds discoveries relative to custom portfolio |
| `/api/risk/alerts` | Detects risks across custom holdings |
| `/api/risk/exposure` | Computes sector/geo exposure for custom weights |
| `/api/digest/today` | Builds digest relative to custom portfolio |
| `/api/alerts/history` | Filters alerts to only show custom portfolio matches |

**NOT supported on** (ignored if present):
- `/api/articles` (listing) - no portfolio-specific processing
- `/api/articles/{id}` (single article) - returns raw enrichment only
- `/api/narratives/active` - narrative data is global, not per-portfolio
- `/api/portfolios` - always returns the demo portfolio
- `/api/explore/*` - entity/graph data is global

### Method 2: POST Request Body (POST endpoints)

The two POST endpoints (`/api/dashboard` and `/api/signals/aggregate`) accept portfolio in the request body:

```json
{
  "holdings": [
    {"ticker": "AAPL", "weight_pct": 30},
    {"ticker": "GOOGL", "weight_pct": 25}
  ]
}
```

**Important differences from X-Portfolio header:**
- `weight_pct` is a number (not a string)
- Each holding is an object with `ticker` (string) and `weight_pct` (number)
- `holdings` array is **required** (returns 400 if empty or missing)
- No need for `X-Portfolio` header on POST endpoints (body takes precedence)

### Default Demo Portfolio

When no custom portfolio is provided:

| Ticker | Company | Sector | Weight |
|--------|---------|--------|--------|
| AAPL | Apple Inc. | Information Technology | 20% |
| MSFT | Microsoft Corp. | Information Technology | 18% |
| NVDA | NVIDIA Corp. | Information Technology | 15% |
| GOOGL | Alphabet Inc. | Communication Services | 12% |
| AMZN | Amazon.com Inc. | Consumer Discretionary | 10% |
| META | Meta Platforms Inc. | Communication Services | 8% |
| TSM | Taiwan Semiconductor | Information Technology | 7% |
| JPM | JPMorgan Chase & Co. | Financials | 5% |
| JNJ | Johnson & Johnson | Health Care | 3% |
| XOM | Exxon Mobil Corp. | Energy | 2% |

**Total**: 100% | **User ID**: `usr_demo` | **Portfolio ID**: `pf_demo_growth`

---

## 8. Data Types & Enums Reference

This section defines every enum, constant, and data type used across all endpoints. **All enum values are UPPERCASE strings unless otherwise noted.**

### 8.1 Entity Roles (2 values)

| Value | Meaning | When assigned |
|-------|---------|---------------|
| `"PRIMARY_SUBJECT"` | The article is primarily about this entity | First ticker in list AND company name/ticker appears in article title |
| `"MENTIONED"` | Entity is referenced but not the main subject | All other entities |

**Role confidence ranges:**
- `PRIMARY_SUBJECT`: 0.90 - 0.95
- `MENTIONED`: 0.75 - 0.85

### 8.2 Sentiment (3 values)

| Value | Trigger keywords (in title) |
|-------|----------------------------|
| `"POSITIVE"` | beat, exceeded, growth, record, strong, surge, soar, gain, rally, raise |
| `"NEGATIVE"` | miss, fell, decline, weak, plunge, crash, drop, loss, cut, delay, fine |
| `"NEUTRAL"` | No positive or negative keywords found (default) |

Sentiment is determined **from the article title only**, not the summary. Positive keywords are checked first; if none match, negative keywords are checked.

### 8.3 Signal Types (11 values)

| Signal Type | Trigger Keywords | Default Direction | Timeframe |
|-------------|-----------------|-------------------|-----------|
| `"EARNINGS_REPORT"` | revenue, earnings, quarter, q1-q4, profit, eps, beat, miss, guidance, forecast | NEUTRAL | near_term |
| `"M_AND_A"` | acquire, acquisition, merger, buyout, deal, takeover, purchase, bid | NEUTRAL | medium_term |
| `"REGULATORY"` | lawsuit, antitrust, sec, ftc, doj, ruling, fine, investigation, penalty, compliance | NEGATIVE | medium_term |
| `"SUPPLY_DISRUPTION"` | supply, shortage, disruption, delay, production, bottleneck, inventory | NEGATIVE | medium_term |
| `"LEADERSHIP_CHANGE"` | ceo, cfo, cto, appoint, resign, fired, executive, board, director | NEUTRAL | medium_term |
| `"PRODUCT_LAUNCH"` | launch, release, unveil, debut, rollout, introduce, new product | POSITIVE | near_term |
| `"PARTNERSHIP"` | partner, collaboration, agreement, alliance, joint venture, contract | POSITIVE | medium_term |
| `"AI_TECHNOLOGY"` | ai, artificial intelligence, gpt, llm, neural, deep learning, generative | POSITIVE | long_term |
| `"GEOPOLITICAL"` | tariff, sanction, trade war, china, taiwan, export ban, restriction | NEGATIVE | long_term |
| `"MARKET_MOVEMENT"` | rally, surge, plunge, crash, soar, tumble, gain, lose, trading | NEUTRAL | near_term |
| `"GENERAL_NEWS"` | *(fallback when no other signal matches)* | NEUTRAL | near_term |

**Max 2 signals per article.** If no signal keywords match, `GENERAL_NEWS` is used as fallback. If more than 1 signal matches, the second is downgraded to `magnitude_category: "minor"`.

### 8.4 Signal Direction (3 values)

| Value | Meaning |
|-------|---------|
| `"POSITIVE"` | Signal has positive implications |
| `"NEGATIVE"` | Signal has negative implications |
| `"NEUTRAL"` | Signal direction is unclear or balanced |

Direction is determined per-signal using positive/negative keyword lists, falling back to the signal type's default direction.

### 8.5 Magnitude Category (3 values)

| Value | Assigned when |
|-------|---------------|
| `"major"` | 40% probability for the first matched signal |
| `"moderate"` | 60% probability for the first matched signal |
| `"minor"` | Always assigned to the second signal (if present); also used for GENERAL_NEWS fallback |

### 8.6 Signal Timeframe (3 values)

| Value | Signal types |
|-------|-------------|
| `"near_term"` | EARNINGS_REPORT, PRODUCT_LAUNCH, MARKET_MOVEMENT, GENERAL_NEWS |
| `"medium_term"` | M_AND_A, REGULATORY, SUPPLY_DISRUPTION, LEADERSHIP_CHANGE, PARTNERSHIP |
| `"long_term"` | AI_TECHNOLOGY, GEOPOLITICAL |

### 8.7 Relevance Tiers (7 levels)

| Tier | Name | Score Range | How determined |
|------|------|-------------|----------------|
| 1 | Direct Primary | 0.80 - 0.95 | Article entity IS the holding AND has role `PRIMARY_SUBJECT` |
| 2 | Direct Secondary | 0.80 - 0.95 | Article entity IS the holding but role is `MENTIONED` |
| 3 | Supply Chain | 0.55 - 0.75 | Entity is a supplier or customer of the holding (1-hop in graph) |
| 4 | Competitive | 0.45 - 0.60 | Entity competes with the holding (in COMPETITORS map) |
| 5 | Shared Dependency | 0.35 - 0.50 | Entity supplies both the holding AND another portfolio holding |
| 6 | Sector | 0.20 - 0.35 | Entity and holding share the same sector |
| 7 | Second-Hop | 0.10 - 0.25 | Entity connects to holding through 2 hops in supply chain |

**Tier priority**: Lower tier number wins. If an entity matches a holding at tier 3 AND tier 6, only tier 3 is reported. The best (lowest) tier determines the holding's entry.

**Important**: `overall_relevance_score` equals the **maximum** `relevance_score` across all per-holding entries, NOT an average.

### 8.8 Narrative Status (3 values)

| Value | Condition |
|-------|-----------|
| `"emerging"` | 1-2 articles in the narrative |
| `"developing"` | 3-5 articles |
| `"established"` | 6+ articles |

### 8.9 Sentiment Trajectory (4 values)

| Value | Meaning | Assigned when |
|-------|---------|---------------|
| `"improving"` | Trending positive | Latest article has POSITIVE sentiment |
| `"worsening"` | Trending negative | Latest article has NEGATIVE sentiment |
| `"mixed"` | Conflicting signals | NEUTRAL sentiment AND previous trajectory was not "stable" |
| `"stable"` | Consistent tone | NEUTRAL sentiment AND previous trajectory was "stable" |

### 8.10 Risk Severity Tiers (4 values, lowercase)

| Value | Condition |
|-------|-----------|
| `"critical"` | 3+ holdings affected AND >30% combined exposure AND negative signal direction |
| `"high"` | 2+ holdings affected AND >15% combined exposure |
| `"medium"` | Any shared dependency detected (default) |
| `"low"` | *(not currently generated by mock, but accepted as filter value)* |

**Note**: Risk severity values are **lowercase** strings, unlike most other enums which are UPPERCASE.

### 8.11 Risk Correlation Types (2 values, lowercase)

| Value | Meaning |
|-------|---------|
| `"shared_supplier"` | A single supplier serves 2+ portfolio holdings |
| `"sector_concentration"` | 3+ holdings in the same sector AND negative signal |

### 8.12 Alert Trigger Types (4 active rules)

| Type | Rule ID | Fires when |
|------|---------|-----------|
| `"direct_mention"` | `rule_1` | Article mentions AAPL, NVDA, or TSLA |
| `"relevance_threshold"` | `rule_2` | Article scores >= 0.80 overall relevance |
| `"sector_news"` | `rule_3` | Negative signal + Information Technology sector |
| `"narrative_update"` | `rule_4` | Narrative title contains "supply" or "tariff" |

### 8.13 Alert Severity (2 values used, lowercase)

| Value | Generated by |
|-------|-------------|
| `"high"` | `direct_mention` and `relevance_threshold` rules |
| `"medium"` | `sector_news` and `narrative_update` rules |

### 8.14 Relationship Types (3 values)

| Value | Direction | Meaning |
|-------|-----------|---------|
| `"SUPPLIED_BY"` | other -> this entity | This entity receives components/services from other |
| `"SUPPLIES_TO"` | this entity -> other | This entity provides components/services to other |
| `"COMPETES_WITH"` | bidirectional | These entities are competitors |

### 8.15 Relationship Significance (2 values, lowercase)

| Value | Condition |
|-------|-----------|
| `"critical"` | Supplier: other entity has market cap > $300B. Customer: other entity has market cap > $500B |
| `"important"` | All competitors; suppliers/customers below the market cap threshold |

### 8.16 Discovery Types (2 values, lowercase)

| Value | Meaning |
|-------|---------|
| `"supply_chain"` | Discovered entity directly supplies a portfolio holding |
| `"second_hop"` | Discovered entity connects through an intermediary |

### 8.17 Contradiction Types (1 value, lowercase)

| Value | Meaning |
|-------|---------|
| `"sentiment_reversal"` | Current article has opposite sentiment (POSITIVE vs NEGATIVE) compared to a previous article in the same narrative |

---

## 9. Endpoint Reference

### 9.1 GET /api/health

Service health check. **No authentication required.**

**Request:**
```
GET /api/health
```

**Response (200):**
```json
{
  "data": {
    "status": "healthy",
    "articles_count": 2252,
    "last_poll": "2026-02-15T14:30:07Z",
    "timestamp": "2026-02-15T15:00:00Z",
    "watchlist_size": 27,
    "portfolio_holdings": 10
  },
  "meta": {}
}
```

**Field-by-field:**

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | Always `"healthy"` if the service is responding |
| `articles_count` | integer | Total articles stored in SQLite database |
| `last_poll` | string (ISO 8601) or null | Timestamp of last successful scraper poll. `null` on first startup before first poll completes |
| `timestamp` | string (ISO 8601) | Current server time in UTC |
| `watchlist_size` | integer | Number of tickers being tracked (always 27) |
| `portfolio_holdings` | integer | Default portfolio size (always 10) |

**Use case**: Frontend startup health check, monitoring dashboard, status indicator.

---

### 9.2 GET /api/articles

Paginated list of enriched articles, most recent first.

**Headers:** `X-API-Key` (required)

**Query Parameters:**

| Param | Type | Default | Range | Description |
|-------|------|---------|-------|-------------|
| `ticker` | string | *(all articles)* | - | Filter by ticker(s), comma-separated. Example: `AAPL,MSFT,NVDA` |
| `limit` | integer | 20 | 1 - 100 | Number of articles per page |
| `offset` | integer | 0 | >= 0 | Skip this many articles (offset-based pagination) |
| `after_id` | integer | *(none)* | - | Return articles with `id < after_id` (cursor-based pagination) |

**Pagination: offset vs after_id**

You can use EITHER `offset` OR `after_id`, not both simultaneously.

- **`offset`**: Traditional pagination. Works for jumping to specific pages. BUT: can produce duplicates or skip articles if new articles are ingested between page loads (because new articles push IDs, shifting offsets).
- **`after_id`** (recommended): Cursor-based. Guarantees stable pagination during active ingestion. Pass `meta.next_cursor` from the previous response as `after_id` for the next page.

**Ticker filtering:**
- Case-insensitive (auto-uppercased)
- Uses SQL `LIKE %TICKER%` on the stored tickers JSON string
- Multiple tickers use OR logic: `ticker=AAPL,MSFT` returns articles mentioning AAPL OR MSFT (or both)

**Response (200):**
```json
{
  "data": [
    {
      "id": 12428112,
      "url": "https://finance.yahoo.com/news/nvidia-reports-record-revenue...",
      "title": "NVIDIA reports record quarterly revenue beating analyst estimates",
      "summary": "NVIDIA Corp reported quarterly earnings that exceeded Wall Street expectations, driven by strong demand for AI chips...",
      "source": "Yahoo Finance",
      "published_at": "2026-02-14T22:15:00",
      "fetched_at": "2026-02-15T01:03:32.510258",
      "classified_at": "2026-02-15T02:02:25.758567",
      "tickers": ["NVDA", "TSM"],
      "enrichment": {
        "entities": [
          {
            "entity_id": "NVDA",
            "surface_form": "NVIDIA",
            "canonical_name": "NVIDIA Corp.",
            "role": "PRIMARY_SUBJECT",
            "sentiment": "POSITIVE",
            "role_confidence": 0.93,
            "context_snippet": "NVIDIA reports record quarterly revenue beating analyst estimates"
          },
          {
            "entity_id": "TSM",
            "surface_form": "Taiwan",
            "canonical_name": "Taiwan Semiconductor",
            "role": "MENTIONED",
            "sentiment": "POSITIVE",
            "role_confidence": 0.81,
            "context_snippet": "NVIDIA reports record quarterly revenue beating analyst estimates"
          }
        ],
        "signals": [
          {
            "signal_type": "EARNINGS_REPORT",
            "direction": "POSITIVE",
            "magnitude_category": "major",
            "primary_entity_name": "NVIDIA Corp.",
            "evidence_snippet": "NVIDIA reports record quarterly revenue beating analyst estimates NVIDIA Corp reported quarterly...",
            "signal_timeframe": "near_term"
          }
        ],
        "graph_contexts": {
          "NVDA": {
            "supplier_count": 1,
            "customer_count": 5,
            "relationships": [
              {"type": "SUPPLIED_BY", "other": "TSM", "significance": "critical"},
              {"type": "SUPPLIES_TO", "other": "MSFT", "significance": "critical"},
              {"type": "SUPPLIES_TO", "other": "AMZN", "significance": "critical"},
              {"type": "SUPPLIES_TO", "other": "META", "significance": "critical"},
              {"type": "SUPPLIES_TO", "other": "GOOGL", "significance": "critical"},
              {"type": "SUPPLIES_TO", "other": "TSLA", "significance": "critical"},
              {"type": "COMPETES_WITH", "other": "AMD", "significance": "important"},
              {"type": "COMPETES_WITH", "other": "INTC", "significance": "important"}
            ],
            "second_hop_connections": [
              {"target": "CRM", "via": "MSFT", "path": "NVDA->MSFT->CRM"}
            ]
          },
          "TSM": {
            "supplier_count": 3,
            "customer_count": 6,
            "relationships": [
              {"type": "SUPPLIED_BY", "other": "ASML", "significance": "critical"},
              {"type": "SUPPLIED_BY", "other": "LRCX", "significance": "important"},
              {"type": "SUPPLIED_BY", "other": "AMAT", "significance": "important"},
              {"type": "SUPPLIES_TO", "other": "AAPL", "significance": "critical"},
              {"type": "SUPPLIES_TO", "other": "NVDA", "significance": "critical"},
              {"type": "SUPPLIES_TO", "other": "AMD", "significance": "important"},
              {"type": "SUPPLIES_TO", "other": "QCOM", "significance": "important"},
              {"type": "SUPPLIES_TO", "other": "AVGO", "significance": "critical"},
              {"type": "SUPPLIES_TO", "other": "INTC", "significance": "important"}
            ],
            "second_hop_connections": []
          }
        },
        "narrative": {
          "narrative_id": "narr_a1b2c3d4",
          "title": "NVDA Earnings Developments",
          "is_new_narrative": false,
          "narrative_position": 3,
          "status": "developing",
          "sentiment_trajectory": "improving"
        },
        "contradiction": null,
        "historical_patterns": [
          {
            "past_headline": "NVIDIA Corp. Earnings Report 2024",
            "similarity_score": 0.85,
            "narrative_duration_days": 32,
            "narrative_resolution": "Historical precedent: When NVIDIA Corp. faced comparable Earnings Report in Q2 2024, stock recovered 7% within 3 weeks."
          }
        ]
      },
      "created_at": "2026-02-15 02:24:46"
    }
  ],
  "meta": {
    "count": 20,
    "total": 2252,
    "next_cursor": 12428092
  }
}
```

**Meta fields for this endpoint:**

| Meta field | Type | Description |
|-----------|------|-------------|
| `count` | integer | Number of articles in this response (auto-added) |
| `total` | integer | Total articles matching the filter (for pagination math) |
| `next_cursor` | integer or null | ID of the last article returned. Pass as `after_id` for next page. `null` if no results |

**Important details:**
- `relevance` and `processing` fields are **stripped** from the response (they exist in SQLite but are not returned here)
- `tickers` is always a JSON array of strings, e.g., `["NVDA", "TSM"]`
- `enrichment` contains the full Stream 1 output (see [Section 10](#10-enrichment-schema-deep-dive-stream-1) for deep dive)
- Summaries are pre-sanitized: HTML tags stripped, HTML entities decoded
- Articles are ordered by `id DESC` (newest first)
- `created_at` is the time the article was ingested into the mock service (not the original publish time)

**Example: Filtering by multiple tickers:**
```
GET /api/articles?ticker=AAPL,MSFT&limit=10
```
Returns articles that mention AAPL OR MSFT. An article mentioning both still appears once.

**Example: Cursor-based pagination:**
```
# Page 1
GET /api/articles?limit=20
# Response: meta.next_cursor = 12428092

# Page 2
GET /api/articles?limit=20&after_id=12428092
# Response: meta.next_cursor = 12428072

# Page 3
GET /api/articles?limit=20&after_id=12428072
```

---

### 9.3 GET /api/articles/{id}

Single article with enrichment data.

**Headers:** `X-API-Key` (required)

**Path Parameters:**

| Param | Type | Description |
|-------|------|-------------|
| `article_id` | integer | The article's numeric ID |

**Response (200):** Same shape as one item from `/api/articles`, wrapped in envelope:
```json
{
  "data": {
    "id": 12428112,
    "url": "https://...",
    "title": "...",
    "summary": "...",
    "source": "...",
    "published_at": "...",
    "fetched_at": "...",
    "classified_at": "...",
    "tickers": ["NVDA", "TSM"],
    "enrichment": { ... },
    "created_at": "..."
  },
  "meta": {}
}
```

**Error (404):**
```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Article 999999 not found"
  }
}
```

**Note**: `relevance` and `processing` are stripped, same as the list endpoint. Use `/api/articles/{id}/full` to get relevance and summaries.

---

### 9.4 GET /api/articles/{id}/full

**Combined endpoint**: Returns article + relevance scoring + personalized summaries in a single request. Saves 3 round-trips compared to calling `/api/articles/{id}` + `/api/articles/{id}/relevance` + `/api/articles/{id}/summary` separately.

**Headers:** `X-API-Key` (required), `X-Portfolio` (optional)

**Response (200):**
```json
{
  "data": {
    "article": {
      "id": 12428112,
      "url": "https://...",
      "title": "NVIDIA reports record quarterly revenue beating analyst estimates",
      "summary": "NVIDIA Corp reported quarterly earnings...",
      "source": "Yahoo Finance",
      "published_at": "2026-02-14T22:15:00",
      "fetched_at": "2026-02-15T01:03:32.510258",
      "classified_at": "2026-02-15T02:02:25.758567",
      "tickers": ["NVDA", "TSM"],
      "enrichment": {
        "entities": [...],
        "signals": [...],
        "graph_contexts": {...},
        "narrative": {...},
        "contradiction": null,
        "historical_patterns": [...]
      },
      "created_at": "2026-02-15 02:24:46"
    },
    "relevance": {
      "article_id": 12428112,
      "user_id": "usr_demo",
      "overall_relevance_score": 0.91,
      "per_holding_relevance": [
        {
          "holding_ticker": "NVDA",
          "relevance_tier": 1,
          "relevance_score": 0.91,
          "relationship_path": "direct",
          "explanation": "Article directly discusses NVIDIA Corp."
        },
        {
          "holding_ticker": "TSM",
          "relevance_tier": 3,
          "relevance_score": 0.68,
          "relationship_path": "TSM supplies NVDA",
          "explanation": "Taiwan Semiconductor supplies NVIDIA Corp."
        },
        {
          "holding_ticker": "MSFT",
          "relevance_tier": 3,
          "relevance_score": 0.62,
          "relationship_path": "NVDA supplies MSFT",
          "explanation": "Article about NVIDIA Corp., connected to Microsoft Corp. via supply chain"
        },
        {
          "holding_ticker": "AMZN",
          "relevance_tier": 3,
          "relevance_score": 0.59,
          "relationship_path": "NVDA supplies AMZN",
          "explanation": "Article about NVIDIA Corp., connected to Amazon.com Inc. via supply chain"
        },
        {
          "holding_ticker": "META",
          "relevance_tier": 3,
          "relevance_score": 0.57,
          "relationship_path": "NVDA supplies META",
          "explanation": "Article about NVIDIA Corp., connected to Meta Platforms Inc. via supply chain"
        },
        {
          "holding_ticker": "GOOGL",
          "relevance_tier": 3,
          "relevance_score": 0.65,
          "relationship_path": "NVDA supplies GOOGL",
          "explanation": "Article about NVIDIA Corp., connected to Alphabet Inc. via supply chain"
        }
      ]
    },
    "summaries": [
      {
        "article_id": 12428112,
        "user_id": "usr_demo",
        "holding_ticker": "NVDA",
        "summary": "This article about NVIDIA Corp. is relevant to your NVIDIA Corp. holding (15% of portfolio) because Article directly discusses NVIDIA Corp.. Historical precedent: When NVIDIA Corp. faced comparable Earnings Report in Q2 2024, stock recovered 7% within 3 weeks.",
        "action_context": "Watch for earnings impact in the upcoming quarter.",
        "confidence": 0.88
      },
      {
        "article_id": 12428112,
        "user_id": "usr_demo",
        "holding_ticker": "TSM",
        "summary": "News regarding NVIDIA Corp. impacts your Taiwan Semiconductor position (7% allocation) through TSM supplies NVDA. Monitor for follow-up reports on resolution timeline.",
        "action_context": "Monitor for follow-up reports on resolution timeline.",
        "confidence": 0.82
      }
    ]
  },
  "meta": {}
}
```

**Key details:**
- `article` contains the same data as `GET /api/articles/{id}` (with `relevance` and `processing` stripped)
- `relevance` contains Stream 2 output (see [section 9.5](#95-get-apiarticlesidrelevance))
- `summaries` contains Stream 8 output, **only for holdings with relevance tier 1-5** (tier 6 and 7 do NOT get summaries)
- If `X-Portfolio` is provided, relevance and summaries are recomputed on-the-fly against the custom portfolio

---

### 9.5 GET /api/articles/{id}/relevance

7-tier relevance scoring for an article against the portfolio (Stream 2).

**Headers:** `X-API-Key` (required), `X-Portfolio` (optional)

**Response (200):**
```json
{
  "data": {
    "article_id": 12428112,
    "user_id": "usr_demo",
    "overall_relevance_score": 0.91,
    "per_holding_relevance": [
      {
        "holding_ticker": "NVDA",
        "relevance_tier": 1,
        "relevance_score": 0.91,
        "relationship_path": "direct",
        "explanation": "Article directly discusses NVIDIA Corp."
      },
      {
        "holding_ticker": "MSFT",
        "relevance_tier": 3,
        "relevance_score": 0.62,
        "relationship_path": "NVDA supplies MSFT",
        "explanation": "Article about NVIDIA Corp., connected to Microsoft Corp. via supply chain"
      }
    ]
  },
  "meta": {}
}
```

**Field-by-field:**

| Field | Type | Description |
|-------|------|-------------|
| `article_id` | integer | The article's ID |
| `user_id` | string | Always `"usr_demo"` |
| `overall_relevance_score` | float (0-1) | Maximum score across all holdings |
| `per_holding_relevance` | array | One entry per holding that has any connection to the article |

**Per-holding entry:**

| Field | Type | Description |
|-------|------|-------------|
| `holding_ticker` | string | The portfolio holding's ticker |
| `relevance_tier` | integer (1-7) | See [tier definitions](#87-relevance-tiers-7-levels) |
| `relevance_score` | float (0-1) | Score within the tier's range |
| `relationship_path` | string | Human-readable path description |
| `explanation` | string | Full sentence explaining the connection |

**`relationship_path` examples by tier:**

| Tier | Example path |
|------|-------------|
| 1 | `"direct"` |
| 2 | `"direct"` |
| 3 | `"NVDA supplies MSFT"` or `"TSM supplies AAPL"` |
| 4 | `"AMD competes with NVDA"` |
| 5 | `"shared dependency via TSM"` |
| 6 | `"same sector (Information Technology)"` |
| 7 | `"ASML -> TSM -> AAPL"` |

**Holdings with no connection are omitted entirely** from `per_holding_relevance`. If no holdings connect, the array is empty and `overall_relevance_score` is `0.1`.

**Behavior with X-Portfolio**: When provided, relevance is recomputed on-the-fly against the custom portfolio. The stored (pre-computed) relevance for the demo portfolio is ignored.

---

### 9.6 GET /api/articles/{id}/summary

Per-holding personalized explanations of why the article matters (Stream 8).

**Headers:** `X-API-Key` (required), `X-Portfolio` (optional)

**Response (200):**
```json
{
  "data": [
    {
      "article_id": 12428112,
      "user_id": "usr_demo",
      "holding_ticker": "NVDA",
      "summary": "This article about NVIDIA Corp. is relevant to your NVIDIA Corp. holding (15% of portfolio) because Article directly discusses NVIDIA Corp.. Historical precedent: When NVIDIA Corp. faced comparable Earnings Report in Q2 2024, stock recovered 7% within 3 weeks.",
      "action_context": "Monitor for follow-up reports on resolution timeline.",
      "confidence": 0.88
    },
    {
      "article_id": 12428112,
      "user_id": "usr_demo",
      "holding_ticker": "TSM",
      "summary": "News regarding NVIDIA Corp. impacts your Taiwan Semiconductor position (7% allocation) through TSM supplies NVDA. No immediate action needed, but worth monitoring.",
      "action_context": "No immediate action needed, but worth monitoring.",
      "confidence": 0.79
    }
  ],
  "meta": {"count": 2}
}
```

**Important**: Only generates summaries for holdings with **relevance tier 1-5**. Holdings at tier 6 (Sector) and tier 7 (Second-Hop) do NOT get personalized summaries.

**Field-by-field:**

| Field | Type | Description |
|-------|------|-------------|
| `article_id` | integer | The article's ID |
| `user_id` | string | Always `"usr_demo"` |
| `holding_ticker` | string | Which holding this summary is for |
| `summary` | string | Template-generated explanation (varies by article) |
| `action_context` | string | Suggested next step for the investor |
| `confidence` | float | 0.75 - 0.95 range |

**Possible `action_context` values (5 templates):**
1. `"Monitor for follow-up reports on resolution timeline."`
2. `"Consider reviewing position size given this development."`
3. `"Watch for earnings impact in the upcoming quarter."`
4. `"Track competitor responses to this development."`
5. `"No immediate action needed, but worth monitoring."`

---

### 9.7 GET /api/discovery/today

Entities NOT in the portfolio that connect to 2+ portfolio holdings via the knowledge graph (Stream 3). These are "hidden connections" the user should be aware of.

**Headers:** `X-API-Key` (required), `X-Portfolio` (optional)

**Response (200):**
```json
{
  "data": [
    {
      "discovered_entity_name": "Broadcom Inc.",
      "discovered_entity_ticker": "AVGO",
      "discovery_type": "supply_chain",
      "discovery_score": 0.80,
      "connected_holdings": ["AAPL", "MSFT"],
      "path_to_portfolio": [
        {"from": "AVGO", "relationship": "SUPPLIES_TO", "to": "AAPL"}
      ],
      "explanation": "Connected to 2 portfolio holdings via supply chain"
    },
    {
      "discovered_entity_name": "Intel Corp.",
      "discovered_entity_ticker": "INTC",
      "discovery_type": "supply_chain",
      "discovery_score": 0.95,
      "connected_holdings": ["AMZN", "META", "MSFT"],
      "path_to_portfolio": [
        {"from": "INTC", "relationship": "SUPPLIES_TO", "to": "MSFT"}
      ],
      "explanation": "Connected to 3 portfolio holdings via supply chain"
    }
  ],
  "meta": {"count": 2}
}
```

**Field-by-field:**

| Field | Type | Description |
|-------|------|-------------|
| `discovered_entity_name` | string | Company name |
| `discovered_entity_ticker` | string | Ticker symbol |
| `discovery_type` | string | `"supply_chain"` or `"second_hop"` |
| `discovery_score` | float | `0.50 + 0.15 * connected_count`, capped at 0.95 |
| `connected_holdings` | string[] | Portfolio tickers this entity connects to (sorted alphabetically) |
| `path_to_portfolio` | array | Example supply chain path (shows one representative path) |
| `explanation` | string | Human-readable description |

**`discovery_score` formula:**
- 2 connected holdings: 0.80
- 3 connected holdings: 0.95 (capped)
- 4+ connected holdings: 0.95 (capped)

**Rules:**
- Max 10 discoveries returned
- Sorted by `discovery_score` descending
- Uses **rolling 24-hour window** (not midnight-to-midnight)
- Deduplicated: each ticker appears at most once even if discovered in multiple articles
- Only discovers entities that are NOT in the current portfolio

---

### 9.8 GET /api/risk/alerts

Correlated risk alerts: when a single event threatens multiple portfolio holdings (Stream 4).

**Headers:** `X-API-Key` (required), `X-Portfolio` (optional)

**Query Parameters:**

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `severity` | string | *(all)* | Filter by severity: `critical`, `high`, `medium`, `low` |

**Response (200):**
```json
{
  "data": [
    {
      "alert_id": "risk_12428112_TSM",
      "correlation_type": "shared_supplier",
      "trigger_article_id": 12428112,
      "trigger_headline": "TSMC production delays impact chip supply",
      "affected_holdings": ["AAPL", "AMD", "AVGO", "INTC", "NVDA", "QCOM"],
      "combined_portfolio_exposure_pct": 0.35,
      "severity_tier": "critical",
      "cause_description": "Taiwan Semiconductor issues affect 6 holdings representing 35% of portfolio",
      "explanation": "AAPL (20%) and NVDA (15%) all depend on Taiwan Semiconductor"
    },
    {
      "alert_id": "risk_12428112_sector_Info",
      "correlation_type": "sector_concentration",
      "trigger_article_id": 12428112,
      "trigger_headline": "TSMC production delays impact chip supply",
      "affected_holdings": ["AAPL", "MSFT", "NVDA", "TSM"],
      "combined_portfolio_exposure_pct": 0.60,
      "severity_tier": "high",
      "cause_description": "Negative Information Technology sector news, you have 60% sector exposure",
      "explanation": "4 holdings in Information Technology sector"
    }
  ],
  "meta": {"count": 2}
}
```

**Field-by-field:**

| Field | Type | Description |
|-------|------|-------------|
| `alert_id` | string | Format: `risk_{article_id}_{ticker}` for shared_supplier, `risk_{article_id}_sector_{first4chars}` for sector |
| `correlation_type` | string | `"shared_supplier"` or `"sector_concentration"` |
| `trigger_article_id` | integer | Article that triggered this alert |
| `trigger_headline` | string | Title of the triggering article |
| `affected_holdings` | string[] | Portfolio tickers affected (sorted alphabetically) |
| `combined_portfolio_exposure_pct` | float | Sum of weights of affected holdings (0-1 scale) |
| `severity_tier` | string | `"critical"`, `"high"`, or `"medium"` (lowercase) |
| `cause_description` | string | What's happening and the exposure level |
| `explanation` | string | Which holdings are affected with their weights |

**Rules:**
- Max 20 alerts returned
- Sorted by severity: critical > high > medium > low
- Uses **rolling 24-hour window**
- Deduplicated by `alert_id`
- Only 1 sector_concentration alert per article (breaks after first)

---

### 9.9 GET /api/risk/exposure

Portfolio concentration analysis by sector and geography (Stream 7).

**Headers:** `X-API-Key` (required), `X-Portfolio` (optional)

**Response (200):**
```json
{
  "data": {
    "user_id": "usr_demo",
    "computed_at": "2026-02-15T15:00:00Z",
    "by_sector": {
      "Information Technology": {
        "exposure_pct": 0.6,
        "holdings": ["AAPL", "MSFT", "NVDA", "TSM"],
        "trend": "stable"
      },
      "Communication Services": {
        "exposure_pct": 0.2,
        "holdings": ["GOOGL", "META"],
        "trend": "stable"
      },
      "Consumer Discretionary": {
        "exposure_pct": 0.1,
        "holdings": ["AMZN"],
        "trend": "stable"
      },
      "Financials": {
        "exposure_pct": 0.05,
        "holdings": ["JPM"],
        "trend": "stable"
      },
      "Health Care": {
        "exposure_pct": 0.03,
        "holdings": ["JNJ"],
        "trend": "stable"
      },
      "Energy": {
        "exposure_pct": 0.02,
        "holdings": ["XOM"],
        "trend": "stable"
      }
    },
    "by_geography": {
      "United States": {"exposure_pct": 0.93},
      "Taiwan": {"exposure_pct": 0.07}
    },
    "concentration_risks": [
      {
        "risk_type": "sector",
        "category": "Information Technology",
        "exposure_pct": 0.6,
        "severity": "critical",
        "description": "60% portfolio exposure to Information Technology"
      },
      {
        "risk_type": "supplier",
        "category": "Taiwan Semiconductor",
        "dependent_holdings": ["AAPL", "NVDA", "AMD", "QCOM", "AVGO", "INTC"],
        "severity": "high",
        "description": "Single supplier dependency for 6 holdings (35% exposure)"
      },
      {
        "risk_type": "geographic",
        "category": "Taiwan",
        "exposure_pct": 0.07,
        "severity": "medium",
        "description": "7% direct portfolio exposure to Taiwan"
      }
    ]
  },
  "meta": {}
}
```

**Sector exposure details:**

| Field | Type | Description |
|-------|------|-------------|
| `exposure_pct` | float | Sum of weights for holdings in this sector |
| `holdings` | string[] | Tickers in this sector |
| `trend` | string | Always `"stable"` in mock (real service would compute trends) |

**`by_sector` is sorted by `exposure_pct` descending** (highest exposure first).

**`by_geography` is sorted by `exposure_pct` descending.**

**Concentration risk generation rules:**

| Risk type | Generated when | Severity |
|-----------|---------------|----------|
| `sector` | Top sector exposure > 40% | `"critical"` if > 50%, else `"high"` |
| `supplier` | Any supplier serves 2+ portfolio holdings | `"high"` if combined exposure > 20%, else `"medium"` |
| `geographic` | Any non-US geography has exposure > 5% | `"medium"` |

**Note**: Concentration risk objects have slightly different shapes depending on `risk_type`:
- `sector` and `geographic` risks have `exposure_pct` field
- `supplier` risks have `dependent_holdings` array instead

---

### 9.10 GET /api/digest/today

Daily briefing with 6 curated sections (Stream 5). The most important endpoint for a dashboard homepage.

**Headers:** `X-API-Key` (required), `X-Portfolio` (optional)

**Response (200):**
```json
{
  "data": {
    "digest_id": "dg_2026-02-15",
    "user_id": "usr_demo",
    "generated_at": "2026-02-15T15:00:00Z",
    "sections": {
      "direct_news": [
        {
          "article_id": 12428112,
          "headline": "NVIDIA reports record quarterly revenue beating analyst estimates",
          "relevance_score": 0.91,
          "affected_holdings": ["NVDA", "MSFT", "AMZN"],
          "summary": "NVIDIA Corp reported quarterly earnings that exceeded Wall Street expectations, driven by strong demand for AI chips..."
        }
      ],
      "related_news": [
        {
          "article_id": 12428098,
          "headline": "ASML warns of semiconductor equipment delivery delays",
          "relevance_score": 0.65,
          "affected_holdings": ["TSM", "NVDA"],
          "summary": "ASML Holding reported potential delays in EUV lithography equipment deliveries..."
        }
      ],
      "risk_alerts": [
        {
          "alert_id": "risk_12428098_TSM",
          "correlation_type": "shared_supplier",
          "trigger_article_id": 12428098,
          "trigger_headline": "ASML warns of semiconductor equipment delivery delays",
          "affected_holdings": ["AAPL", "NVDA"],
          "combined_portfolio_exposure_pct": 0.35,
          "severity_tier": "critical",
          "cause_description": "Taiwan Semiconductor issues affect 2 holdings...",
          "explanation": "..."
        }
      ],
      "developing_stories": [
        {
          "narrative_id": "narr_a1b2c3d4",
          "title": "NVDA Earnings Developments",
          "article_count": 5,
          "sentiment_trajectory": "improving",
          "affected_holdings": ["NVDA"]
        }
      ],
      "discovery": [
        {
          "discovered_entity_name": "Broadcom Inc.",
          "discovered_entity_ticker": "AVGO",
          "discovery_type": "supply_chain",
          "discovery_score": 0.80,
          "connected_holdings": ["AAPL", "MSFT"],
          "path_to_portfolio": [{"from": "AVGO", "relationship": "SUPPLIES_TO", "to": "AAPL"}],
          "explanation": "Connected to 2 portfolio holdings via supply chain"
        }
      ],
      "sector_context": [
        {
          "article_id": 12428050,
          "headline": "Semiconductor sector outlook remains positive amid AI demand",
          "relevance_score": 0.32,
          "affected_holdings": [],
          "summary": "Industry analysts maintain positive outlook for semiconductor sector..."
        }
      ]
    }
  },
  "meta": {}
}
```

**Section limits and content:**

| Section | Content | Max Items | How populated |
|---------|---------|-----------|---------------|
| `direct_news` | Articles where a ticker is IN the portfolio | 10 | Articles with direct ticker overlap with portfolio |
| `related_news` | Articles NOT directly about holdings but connected | 15 | Articles without direct ticker overlap, not already in direct_news |
| `risk_alerts` | Medium+ severity correlated risks | 5 | From `detect_risks()` for each article |
| `developing_stories` | Narratives with 2+ articles | 5 | From narratives table, sorted by article_count DESC |
| `discovery` | New entities connecting to 2+ holdings | 5 | From `find_discoveries()` for each article |
| `sector_context` | Articles not shown in direct or related | 5 | Remaining articles not in direct_news or related_news |

**`developing_stories` entry:**

| Field | Type | Description |
|-------|------|-------------|
| `narrative_id` | string | Format: `narr_<8-char-hex>` |
| `title` | string | e.g., "GOOGL AI Developments" |
| `article_count` | integer | Total articles in this narrative |
| `sentiment_trajectory` | string | `improving`, `worsening`, `mixed`, `stable` |
| `affected_holdings` | string[] | Primary ticker if it's in the portfolio, otherwise empty array |

**Uses rolling 24-hour window** (not midnight-to-midnight).

**`digest_id` format**: `dg_YYYY-MM-DD` using current UTC date.

---

### 9.11 GET /api/alerts/history

History of triggered alert notifications (Stream 6).

**Headers:** `X-API-Key` (required), `X-Portfolio` (optional)

**Query Parameters:**

| Param | Type | Default | Range | Description |
|-------|------|---------|-------|-------------|
| `limit` | integer | 50 | 1 - 200 | Maximum number of alerts to return |

**Response (200):**
```json
{
  "data": [
    {
      "alert_id": "alt_1707678695_23aada",
      "rule_id": "rule_1",
      "trigger_type": "direct_mention",
      "triggered_at": "2026-02-15T14:11:35Z",
      "article_id": 12428112,
      "headline": "NVIDIA reports record quarterly revenue beating analyst estimates",
      "matched_holdings": ["NVDA"],
      "severity": "high",
      "summary": "Direct mention of NVDA"
    },
    {
      "alert_id": "alt_1707678695_f1a2b3",
      "rule_id": "rule_2",
      "trigger_type": "relevance_threshold",
      "triggered_at": "2026-02-15T14:11:35Z",
      "article_id": 12428112,
      "headline": "NVIDIA reports record quarterly revenue beating analyst estimates",
      "matched_holdings": ["NVDA", "MSFT", "AMZN"],
      "severity": "high",
      "summary": "Article scored 0.91 relevance"
    },
    {
      "alert_id": "alt_1707678700_b4c5d6",
      "rule_id": "rule_3",
      "trigger_type": "sector_news",
      "triggered_at": "2026-02-15T14:12:00Z",
      "article_id": 12428098,
      "headline": "TSMC faces supply chain bottleneck",
      "matched_holdings": ["AAPL", "MSFT", "NVDA", "TSM"],
      "severity": "medium",
      "summary": "Negative Information Technology sector news"
    }
  ],
  "meta": {"count": 3, "total": 847}
}
```

**Field-by-field:**

| Field | Type | Description |
|-------|------|-------------|
| `alert_id` | string | Format: `alt_{unix_timestamp}_{6-char-hex}` |
| `rule_id` | string | Which rule triggered it: `rule_1` through `rule_4` |
| `trigger_type` | string | `direct_mention`, `relevance_threshold`, `sector_news`, `narrative_update` |
| `triggered_at` | string (ISO 8601) | When the alert was created |
| `article_id` | integer | Article that triggered the alert |
| `headline` | string | Article title |
| `matched_holdings` | string[] | Portfolio tickers that matched |
| `severity` | string | `"high"` or `"medium"` (lowercase) |
| `summary` | string | Human-readable explanation of why the alert fired |

**X-Portfolio behavior**: When provided, `matched_holdings` is filtered to only include tickers in the custom portfolio. Alerts where no holdings remain after filtering are excluded entirely.

**Sorted by `triggered_at` DESC** (newest first).

---

### 9.12 GET /api/narratives/active

Developing stories -- articles grouped by topic (ticker + signal type + ISO week).

**Headers:** `X-API-Key` (required)

**Does NOT support X-Portfolio** (narratives are global).

**Response (200):**
```json
{
  "data": [
    {
      "narrative_id": "narr_a1b2c3d4",
      "title": "NVDA Earnings Developments",
      "primary_ticker": "NVDA",
      "signal_type": "EARNINGS_REPORT",
      "article_count": 5,
      "first_seen": "2026-02-11T05:10:30Z",
      "last_updated": "2026-02-15T09:22:00Z",
      "status": "developing",
      "sentiment_trajectory": "improving"
    },
    {
      "narrative_id": "narr_e5f6g7h8",
      "title": "TSM Supply Chain Pressures",
      "primary_ticker": "TSM",
      "signal_type": "SUPPLY_DISRUPTION",
      "article_count": 3,
      "first_seen": "2026-02-13T12:00:00Z",
      "last_updated": "2026-02-15T08:15:00Z",
      "status": "developing",
      "sentiment_trajectory": "worsening"
    }
  ],
  "meta": {"count": 2}
}
```

**Field-by-field:**

| Field | Type | Description |
|-------|------|-------------|
| `narrative_id` | string | Format: `narr_<8-char-hex>` (MD5 of ticker+signal+week) |
| `title` | string | Format: `{TICKER} {Signal Type Title}` (e.g., "NVDA Earnings Developments") |
| `primary_ticker` | string | Main ticker for this narrative |
| `signal_type` | string | One of the 11 signal types |
| `article_count` | integer | Total articles in this narrative |
| `first_seen` | string (ISO 8601) | When the first article was assigned |
| `last_updated` | string (ISO 8601) | When the most recent article was added |
| `status` | string | `"emerging"` (1-2), `"developing"` (3-5), `"established"` (6+) |
| `sentiment_trajectory` | string | `"improving"`, `"worsening"`, `"mixed"`, `"stable"` |

**Narrative title templates** by signal type:
- EARNINGS_REPORT: `"{TICKER} Earnings Developments"`
- M_AND_A: `"{TICKER} M&A Activity"`
- SUPPLY_DISRUPTION: `"{TICKER} Supply Chain Pressures"`
- REGULATORY: `"{TICKER} Regulatory Developments"`
- PRODUCT_LAUNCH: `"{TICKER} Product Developments"`
- LEADERSHIP_CHANGE: `"{TICKER} Leadership Changes"`
- MARKET_MOVEMENT: `"{TICKER} Market Activity"`
- PARTNERSHIP: `"{TICKER} Partnership Developments"`
- AI_TECHNOLOGY: `"{TICKER} AI Developments"`
- GEOPOLITICAL: `"{TICKER} Geopolitical Impact"`
- GENERAL_NEWS: `"{TICKER} News"`

**Only narratives with `article_count >= 2` are returned** (single-article narratives are hidden).

**Max 20 results, sorted by `last_updated` DESC.**

---

### 9.13 GET /api/portfolios

List mock portfolios. Currently only returns the one demo portfolio.

**Headers:** `X-API-Key` (required)

**Response (200):**
```json
{
  "data": [
    {
      "portfolio_id": "pf_demo_growth",
      "name": "Demo Growth Portfolio",
      "user_id": "usr_demo",
      "total_value": 100000,
      "holdings_count": 10
    }
  ],
  "meta": {"count": 1}
}
```

---

### 9.14 GET /api/portfolios/{id}/holdings

Holdings and weights for a specific portfolio.

**Headers:** `X-API-Key` (required)

**Path Parameters:** `portfolio_id` must be `pf_demo_growth` (only valid value)

**Response (200):**
```json
{
  "data": [
    {"ticker": "AAPL", "name": "Apple Inc.", "sector": "Information Technology", "weight_pct": 20.0, "value": 20000.0},
    {"ticker": "MSFT", "name": "Microsoft Corp.", "sector": "Information Technology", "weight_pct": 18.0, "value": 18000.0},
    {"ticker": "NVDA", "name": "NVIDIA Corp.", "sector": "Information Technology", "weight_pct": 15.0, "value": 15000.0},
    {"ticker": "GOOGL", "name": "Alphabet Inc.", "sector": "Communication Services", "weight_pct": 12.0, "value": 12000.0},
    {"ticker": "AMZN", "name": "Amazon.com Inc.", "sector": "Consumer Discretionary", "weight_pct": 10.0, "value": 10000.0},
    {"ticker": "META", "name": "Meta Platforms Inc.", "sector": "Communication Services", "weight_pct": 8.0, "value": 8000.0},
    {"ticker": "TSM", "name": "Taiwan Semiconductor", "sector": "Information Technology", "weight_pct": 7.0, "value": 7000.0},
    {"ticker": "JPM", "name": "JPMorgan Chase & Co.", "sector": "Financials", "weight_pct": 5.0, "value": 5000.0},
    {"ticker": "JNJ", "name": "Johnson & Johnson", "sector": "Health Care", "weight_pct": 3.0, "value": 3000.0},
    {"ticker": "XOM", "name": "Exxon Mobil Corp.", "sector": "Energy", "weight_pct": 2.0, "value": 2000.0}
  ],
  "meta": {"count": 10}
}
```

**`value`** is computed as `weight_fraction * 100000` (total portfolio = $100,000).

**Error (404):** Any `portfolio_id` other than `pf_demo_growth`:
```json
{"error": {"code": "NOT_FOUND", "message": "Portfolio not found"}}
```

---

### 9.15 GET /api/explore/entity/{ticker}

Full entity details with knowledge graph context. Use this for entity detail pages and graph visualizations.

**Headers:** `X-API-Key` (required)

**Path Parameters:** `ticker` (auto-uppercased)

**Response (200) -- example for AAPL:**
```json
{
  "data": {
    "ticker": "AAPL",
    "name": "Apple Inc.",
    "sector": "Information Technology",
    "industry": "Technology Hardware",
    "geography": "United States",
    "market_cap_billion": 3000,
    "in_portfolio": true,
    "graph": {
      "supplier_count": 5,
      "customer_count": 0,
      "relationships": [
        {"type": "SUPPLIED_BY", "other": "TSM", "significance": "critical"},
        {"type": "SUPPLIED_BY", "other": "MU", "significance": "important"},
        {"type": "SUPPLIED_BY", "other": "QCOM", "significance": "important"},
        {"type": "SUPPLIED_BY", "other": "AVGO", "significance": "critical"},
        {"type": "SUPPLIED_BY", "other": "TXN", "significance": "important"},
        {"type": "COMPETES_WITH", "other": "MSFT", "significance": "important"},
        {"type": "COMPETES_WITH", "other": "GOOGL", "significance": "important"}
      ],
      "second_hop_connections": [
        {"target": "NVDA", "via": "TSM", "path": "AAPL<-TSM->NVDA"},
        {"target": "AMD", "via": "TSM", "path": "AAPL<-TSM->AMD"},
        {"target": "INTC", "via": "TSM", "path": "AAPL<-TSM->INTC"}
      ]
    }
  },
  "meta": {}
}
```

**Field-by-field:**

| Field | Type | Description |
|-------|------|-------------|
| `ticker` | string | Uppercased ticker symbol |
| `name` | string | Full company name |
| `sector` | string | GICS sector |
| `industry` | string | GICS sub-industry |
| `geography` | string | Country of headquarters |
| `market_cap_billion` | integer | Market cap in billions USD (approximate, static) |
| `in_portfolio` | boolean | `true` if ticker is in the default demo portfolio |
| `graph` | object | Knowledge graph context |

**Graph context:**

| Field | Type | Description |
|-------|------|-------------|
| `supplier_count` | integer | Number of companies that supply this entity |
| `customer_count` | integer | Number of companies this entity supplies |
| `relationships` | array | Up to 10 direct relationships (supply chain + competitors) |
| `second_hop_connections` | array | Up to 8 two-hop connections (entities reachable through one intermediary) |

**Second-hop path format:**
- `"AAPL<-TSM->NVDA"` means: TSM supplies both AAPL and NVDA (shared supplier)
- `"NVDA->MSFT->CRM"` means: NVDA supplies MSFT, which competes with CRM

**Error (404):**
```json
{"error": {"code": "NOT_FOUND", "message": "Entity XYZ not found"}}
```

Only the 27 tickers in `COMPANY_INFO` are valid. Any other ticker returns 404.

---

### 9.16 GET /api/explore/search

Search companies in the knowledge graph by ticker or name.

**Headers:** `X-API-Key` (required)

**Query Parameters:**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `q` | string | Yes (min 1 char) | Search query |

**Search behavior:**
- Case-insensitive
- Partial match on both ticker AND company name
- Example: `q=semi` matches "Taiwan **Semi**conductor" and "**Semi**conductor Equipment"
- Example: `q=a` matches "**A**APL", "**A**MZN", "**A**MD", "**A**MAT", "**A**SML", "Me**a** Platforms", etc.
- Max 20 results

**Response (200):**
```json
{
  "data": [
    {"ticker": "TSM", "name": "Taiwan Semiconductor", "sector": "Information Technology"},
    {"ticker": "NVDA", "name": "NVIDIA Corp.", "sector": "Information Technology"},
    {"ticker": "AMD", "name": "Advanced Micro Devices", "sector": "Information Technology"},
    {"ticker": "INTC", "name": "Intel Corp.", "sector": "Information Technology"},
    {"ticker": "MU", "name": "Micron Technology", "sector": "Information Technology"},
    {"ticker": "QCOM", "name": "Qualcomm Inc.", "sector": "Information Technology"},
    {"ticker": "AVGO", "name": "Broadcom Inc.", "sector": "Information Technology"},
    {"ticker": "TXN", "name": "Texas Instruments", "sector": "Information Technology"},
    {"ticker": "ASML", "name": "ASML Holding", "sector": "Information Technology"},
    {"ticker": "LRCX", "name": "Lam Research", "sector": "Information Technology"},
    {"ticker": "AMAT", "name": "Applied Materials", "sector": "Information Technology"}
  ],
  "meta": {"count": 11}
}
```

**Use case**: Autocomplete/search bar for entity explorer, portfolio builder, watchlist.

---

### 9.17 POST /api/dashboard

Batch endpoint that returns multiple data sections in one call. Portfolio is provided in the request body (NOT via X-Portfolio header).

**Headers:** `X-API-Key` (required), `Content-Type: application/json`

**Request Body:**
```json
{
  "holdings": [
    {"ticker": "AAPL", "weight_pct": 30},
    {"ticker": "GOOGL", "weight_pct": 25},
    {"ticker": "TSLA", "weight_pct": 20},
    {"ticker": "JPM", "weight_pct": 15},
    {"ticker": "XOM", "weight_pct": 10}
  ],
  "include": ["digest", "exposure", "alerts"]
}
```

| Body Field | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `holdings` | array | Yes | - | Each: `{"ticker": string, "weight_pct": number}` |
| `include` | string[] | No | All 5 sections | Which sections to compute |

**Available sections:**

| Section | Description | Matches endpoint |
|---------|-------------|------------------|
| `"digest"` | Daily briefing with 6 sub-sections | Same as GET `/api/digest/today` |
| `"exposure"` | Sector/geography concentration analysis | Same as GET `/api/risk/exposure` |
| `"alerts"` | Correlated risk alerts | Same as GET `/api/risk/alerts` |
| `"narratives"` | Active developing stories | Same as GET `/api/narratives/active` |
| `"alert_history"` | Triggered notification history | Same as GET `/api/alerts/history` |

**Response (200):**
```json
{
  "data": {
    "digest": {
      "digest_id": "dg_2026-02-15",
      "generated_at": "2026-02-15T15:00:00Z",
      "sections": {
        "direct_news": [...],
        "related_news": [...],
        "risk_alerts": [...],
        "developing_stories": [...],
        "discovery": [...],
        "sector_context": [...]
      }
    },
    "exposure": {
      "by_sector": {...},
      "by_geography": {...},
      "concentration_risks": [...]
    },
    "alerts": [
      {"alert_id": "...", "severity_tier": "critical", ...}
    ]
  },
  "meta": {
    "portfolio_hash": "a1b2c3d4",
    "holdings_count": 5,
    "computed_at": "2026-02-15T15:00:00Z",
    "sections_included": ["alerts", "digest", "exposure"]
  }
}
```

**Meta fields:**

| Meta Field | Type | Description |
|-----------|------|-------------|
| `portfolio_hash` | string | 8-char MD5 hash of sorted holdings+weights. Same portfolio = same hash. Use for client-side caching |
| `holdings_count` | integer | Number of holdings in the request |
| `computed_at` | string (ISO 8601) | When results were computed |
| `sections_included` | string[] | Which sections were included (sorted alphabetically) |

**Key differences from individual GET endpoints:**
- `digest` section does NOT include `user_id` at the top level (the individual GET endpoint does)
- `exposure` section does NOT include `user_id` or `computed_at` at the top level
- `alerts` is a flat array (not wrapped in another object)
- `narratives` is a flat array of narrative objects
- `alert_history` filters to only show alerts matching the provided portfolio

**Errors:**

400 - Empty holdings:
```json
{"error": {"code": "MISSING_HOLDINGS", "message": "holdings array is required"}}
```

400 - Invalid section name:
```json
{"error": {"code": "INVALID_INCLUDE", "message": "Unknown section: foobar. Valid: alert_history, alerts, digest, exposure, narratives"}}
```

---

### 9.18 POST /api/signals/aggregate

Signal aggregation over a time window. Shows which signal types are most active, which holdings are most affected, and overall portfolio sentiment.

**Headers:** `X-API-Key` (required), `Content-Type: application/json`

**Request Body:**
```json
{
  "holdings": [
    {"ticker": "AAPL", "weight_pct": 30},
    {"ticker": "GOOGL", "weight_pct": 25},
    {"ticker": "NVDA", "weight_pct": 20},
    {"ticker": "MSFT", "weight_pct": 15},
    {"ticker": "AMZN", "weight_pct": 10}
  ],
  "days": 7
}
```

| Body Field | Type | Default | Range | Description |
|-----------|------|---------|-------|-------------|
| `holdings` | array | (required) | - | Portfolio holdings |
| `days` | integer | 7 | 1 - 30 (clamped) | Lookback window in days |

**Response (200):**
```json
{
  "data": {
    "by_signal_type": {
      "EARNINGS_REPORT": {
        "article_count": 45,
        "positive": 28,
        "negative": 12,
        "neutral": 5,
        "dominant_direction": "POSITIVE",
        "dominant_magnitude": "moderate",
        "affected_holdings": ["AAPL", "AMZN", "GOOGL", "MSFT", "NVDA"],
        "trend": "improving",
        "latest_headline": "Microsoft Q3 earnings beat expectations with cloud growth"
      },
      "AI_TECHNOLOGY": {
        "article_count": 32,
        "positive": 25,
        "negative": 4,
        "neutral": 3,
        "dominant_direction": "POSITIVE",
        "dominant_magnitude": "major",
        "affected_holdings": ["GOOGL", "MSFT", "NVDA"],
        "trend": "stable",
        "latest_headline": "Google announces new AI model capabilities"
      },
      "SUPPLY_DISRUPTION": {
        "article_count": 8,
        "positive": 1,
        "negative": 6,
        "neutral": 1,
        "dominant_direction": "NEGATIVE",
        "dominant_magnitude": "moderate",
        "affected_holdings": ["AAPL", "NVDA"],
        "trend": "worsening",
        "latest_headline": "TSMC production delays impact chip supply"
      }
    },
    "by_holding": {
      "AAPL": {
        "total_articles": 120,
        "net_sentiment": 0.15,
        "dominant_signal": "EARNINGS_REPORT",
        "risk_signals": 18,
        "opportunity_signals": 35
      },
      "NVDA": {
        "total_articles": 95,
        "net_sentiment": 0.22,
        "dominant_signal": "AI_TECHNOLOGY",
        "risk_signals": 12,
        "opportunity_signals": 40
      },
      "GOOGL": {
        "total_articles": 80,
        "net_sentiment": 0.10,
        "dominant_signal": "AI_TECHNOLOGY",
        "risk_signals": 15,
        "opportunity_signals": 28
      },
      "MSFT": {
        "total_articles": 75,
        "net_sentiment": 0.18,
        "dominant_signal": "EARNINGS_REPORT",
        "risk_signals": 10,
        "opportunity_signals": 25
      },
      "AMZN": {
        "total_articles": 60,
        "net_sentiment": 0.05,
        "dominant_signal": "EARNINGS_REPORT",
        "risk_signals": 14,
        "opportunity_signals": 18
      }
    },
    "portfolio_summary": {
      "total_articles_analyzed": 380,
      "net_sentiment": 0.08,
      "top_opportunity": "EARNINGS_REPORT",
      "top_risk": "SUPPLY_DISRUPTION",
      "signal_diversity": 8
    }
  },
  "meta": {
    "count": 3,
    "days_analyzed": 7,
    "holdings_count": 5,
    "computed_at": "2026-02-15T15:00:00Z"
  }
}
```

**`by_signal_type` entry:**

| Field | Type | Description |
|-------|------|-------------|
| `article_count` | integer | Articles with this signal type |
| `positive` | integer | Articles where this signal had POSITIVE direction |
| `negative` | integer | Articles where this signal had NEGATIVE direction |
| `neutral` | integer | Articles where this signal had NEUTRAL direction |
| `dominant_direction` | string | POSITIVE if positive >= negative > 0, NEGATIVE if negative > positive, else NEUTRAL |
| `dominant_magnitude` | string | Most common magnitude across articles |
| `affected_holdings` | string[] | Portfolio tickers affected (sorted alphabetically) |
| `trend` | string | Compares sentiment in first half vs second half of the time window |
| `latest_headline` | string | Most recent article title with this signal |

**Trend calculation:**
- Articles are split into first half and second half chronologically
- `"improving"`: second half sentiment > first half
- `"worsening"`: second half sentiment < first half
- `"stable"`: equal AND non-zero
- `"mixed"`: equal AND zero with > 2 articles, or default

**`by_holding` entry:**

| Field | Type | Description |
|-------|------|-------------|
| `total_articles` | integer | Total articles mentioning or connected to this holding |
| `net_sentiment` | float (-1 to 1) | `(opportunity_signals - risk_signals) / total_articles` |
| `dominant_signal` | string | Signal type with highest count for this holding |
| `risk_signals` | integer | Articles with NEGATIVE direction signals |
| `opportunity_signals` | integer | Articles with POSITIVE direction signals |

**Holdings with zero articles are excluded** from `by_holding`.

**Article-holding connection logic**: An article "relates to" a holding if:
1. The holding's ticker appears in the article's tickers, OR
2. The article mentions a supplier of the holding (via SUPPLY_CHAIN), OR
3. The article mentions a customer/entity that the holding supplies (via SUPPLIED_BY)

**`portfolio_summary`:**

| Field | Type | Description |
|-------|------|-------------|
| `total_articles_analyzed` | integer | Total unique articles processed |
| `net_sentiment` | float (-1 to 1) | Overall portfolio sentiment |
| `top_opportunity` | string | Signal type with most POSITIVE articles |
| `top_risk` | string | Signal type with most NEGATIVE articles |
| `signal_diversity` | integer | Number of unique signal types observed |

---

## 10. Enrichment Schema Deep Dive (Stream 1)

Every article's `enrichment` field contains 6 sub-objects. This section provides the complete schema with all possible values.

### 10.1 entities (array)

Each entity represents a company mentioned in the article.

```json
{
  "entity_id": "NVDA",
  "surface_form": "NVIDIA",
  "canonical_name": "NVIDIA Corp.",
  "role": "PRIMARY_SUBJECT",
  "sentiment": "POSITIVE",
  "role_confidence": 0.93,
  "context_snippet": "NVIDIA reports record quarterly revenue..."
}
```

| Field | Type | Values/Range | Description |
|-------|------|-------------|-------------|
| `entity_id` | string | Any of the 27 tickers | This IS the ticker symbol, not a UUID |
| `surface_form` | string | First word of company name | How the entity appears (e.g., "Apple", "NVIDIA", "Taiwan") |
| `canonical_name` | string | Full company name | e.g., "Apple Inc.", "NVIDIA Corp." |
| `role` | string | `"PRIMARY_SUBJECT"`, `"MENTIONED"` | See [section 8.1](#81-entity-roles-2-values) |
| `sentiment` | string | `"POSITIVE"`, `"NEGATIVE"`, `"NEUTRAL"` | See [section 8.2](#82-sentiment-3-values) |
| `role_confidence` | float | 0.75 - 0.95 | Higher for PRIMARY_SUBJECT |
| `context_snippet` | string | Max 120 chars | Truncated article title |

**How `entity_id` is assigned**: It's the ticker from the article's `tickers` array. If the article has `tickers: ["NVDA", "TSM"]`, the entities will have `entity_id: "NVDA"` and `entity_id: "TSM"`. Only tickers present in `COMPANY_INFO` (the 27 known companies) generate entities.

### 10.2 signals (array, max 2)

```json
{
  "signal_type": "EARNINGS_REPORT",
  "direction": "POSITIVE",
  "magnitude_category": "major",
  "primary_entity_name": "NVIDIA Corp.",
  "evidence_snippet": "NVIDIA reports record quarterly revenue beating analyst estimates...",
  "signal_timeframe": "near_term"
}
```

See [section 8.3-8.6](#83-signal-types-11-values) for all enum values.

**Important**: `primary_entity_name` is the **company name** (not ticker) of the first ticker in the article's tickers array. It's the `name` field from `COMPANY_INFO`.

**`evidence_snippet`**: A ~100-character window around the matched keyword, taken from the combined title + summary text.

### 10.3 graph_contexts (object, keyed by ticker)

One entry per entity in the article. Key = ticker, value = graph context.

```json
{
  "NVDA": {
    "supplier_count": 1,
    "customer_count": 5,
    "relationships": [...],
    "second_hop_connections": [...]
  }
}
```

See [section 9.15](#915-get-apiexploreentityticker) for the full graph context schema (same structure).

### 10.4 narrative (object)

```json
{
  "narrative_id": "narr_a1b2c3d4",
  "title": "NVDA Earnings Developments",
  "is_new_narrative": true,
  "narrative_position": 1,
  "status": "emerging",
  "sentiment_trajectory": "stable"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `narrative_id` | string | `narr_` + 8-char hex (MD5 of ticker + signal_type + ISO week number) |
| `title` | string | See narrative title templates in [section 9.12](#912-get-apinarrativesactive) |
| `is_new_narrative` | boolean | `true` if this article created the narrative |
| `narrative_position` | integer | This article's position number within the narrative (1-based) |
| `status` | string | `"emerging"`, `"developing"`, `"established"` |
| `sentiment_trajectory` | string | `"improving"`, `"worsening"`, `"mixed"`, `"stable"` |

**Narrative grouping logic**: Articles with the same primary ticker + signal type + ISO week number are grouped into the same narrative. A new week starts a new narrative.

### 10.5 contradiction (object or null)

`null` when no contradiction is detected (most common case). Only populated when:
1. The narrative is NOT new (`is_new_narrative: false`)
2. The narrative has 2+ articles (`narrative_position >= 2`)
3. The current article's primary entity sentiment is the OPPOSITE of a previous article in the same narrative

```json
{
  "contradicting_article_id": 12428050,
  "contradicting_headline": "NVIDIA supply chain fully recovered",
  "contradiction_type": "sentiment_reversal",
  "confidence": 0.73
}
```

| Field | Type | Description |
|-------|------|-------------|
| `contradicting_article_id` | integer | ID of the earlier article that contradicts this one |
| `contradicting_headline` | string | Title of the contradicting article |
| `contradiction_type` | string | Always `"sentiment_reversal"` |
| `confidence` | float | 0.65 - 0.85 |

### 10.6 historical_patterns (array, 1-2 items)

Template-generated comparisons to past events. Always present (1-2 patterns per article).

```json
{
  "past_headline": "NVIDIA Corp. Earnings Report 2024",
  "similarity_score": 0.85,
  "narrative_duration_days": 32,
  "narrative_resolution": "Historical precedent: When NVIDIA Corp. faced comparable Earnings Report in Q2 2024, stock recovered 7% within 3 weeks."
}
```

| Field | Type | Range | Description |
|-------|------|-------|-------------|
| `past_headline` | string | - | Format: `"{Company} {Signal Type Title} {Year}"` |
| `similarity_score` | float | 0.70 - 0.92 | How similar the past event was |
| `narrative_duration_days` | integer | 15 - 60 | How long the past event lasted |
| `narrative_resolution` | string | - | Template-generated description of how the past event resolved |

**5 possible resolution templates:**
1. `"Similar {signal} events affecting {sector} companies resolved within {days} days in {year}."`
2. `"Historical precedent: When {company} faced comparable {signal} in {quarter} {year}, stock recovered {pct}% within {weeks} weeks."`
3. `"Note: The last time {sector} experienced this type of pressure ({month} {year}), the sector index moved {pct}% over {weeks} weeks."`
4. `"Past pattern: {signal} affecting {company} in {year} led to a {days}-day period of volatility before stabilization."`
5. `"Comparable event in {year}: {sector} sector saw {pct}% movement following similar {signal} developments."`

---

## 11. Knowledge Graph Reference

27 companies, ~55 relationships. The graph is **static** (hardcoded in `mock_service.py`).

### Supply Chain (directed: supplier -> customer)

```
SEMICONDUCTOR EQUIPMENT LAYER:
  ASML ──> TSM, INTC, MU
  LRCX ──> TSM, INTC, MU
  AMAT ──> TSM, INTC, MU, LRCX

CHIP FABRICATION LAYER:
  TSM  ──> AAPL, NVDA, AMD, QCOM, AVGO, INTC

COMPONENT SUPPLIERS:
  MU   ──> AAPL, MSFT, AMZN
  QCOM ──> AAPL, META
  AVGO ──> AAPL, MSFT
  TXN  ──> AAPL, TSLA, BA
  INTC ──> MSFT, AMZN, META

AI/CLOUD COMPUTE:
  NVDA ──> MSFT, AMZN, META, GOOGL, TSLA
```

### Competitors (bidirectional)

```
BIG TECH:     AAPL <-> MSFT, GOOGL
              MSFT <-> GOOGL, AMZN, CRM
              GOOGL <-> META, AMZN
              AMZN <-> MSFT, GOOGL

CHIPS:        NVDA <-> AMD, INTC
              AMD <-> INTC

MEDIA:        META <-> NFLX, DIS
              NFLX <-> DIS

FINANCE:      JPM <-> GS
PAYMENTS:     V <-> MA
SOFTWARE:     CRM <-> MSFT
```

### How relationships affect data

1. **Relevance scoring**: Supply chain connections create tier 3 relevance. Competitor connections create tier 4. Shared suppliers create tier 5. Two-hop supply chain creates tier 7.
2. **Discovery**: Entities connecting to 2+ portfolio holdings through these relationships are "discovered".
3. **Risk alerts**: Shared suppliers serving 2+ portfolio holdings generate risk alerts.
4. **Exposure**: Supplier concentration risks are computed from this graph.

---

## 12. Supported Tickers (Complete List)

### Portfolio Holdings (10 tickers)

| Ticker | Name | Sector | Industry | Geography | Market Cap ($B) | Default Weight |
|--------|------|--------|----------|-----------|----------------|----------------|
| AAPL | Apple Inc. | Information Technology | Technology Hardware | United States | 3,000 | 20% |
| MSFT | Microsoft Corp. | Information Technology | Systems Software | United States | 2,800 | 18% |
| NVDA | NVIDIA Corp. | Information Technology | Semiconductors | United States | 2,500 | 15% |
| GOOGL | Alphabet Inc. | Communication Services | Interactive Media | United States | 2,000 | 12% |
| AMZN | Amazon.com Inc. | Consumer Discretionary | Broadline Retail | United States | 1,900 | 10% |
| META | Meta Platforms Inc. | Communication Services | Interactive Media | United States | 1,300 | 8% |
| TSM | Taiwan Semiconductor | Information Technology | Semiconductors | Taiwan | 800 | 7% |
| JPM | JPMorgan Chase & Co. | Financials | Diversified Banks | United States | 600 | 5% |
| JNJ | Johnson & Johnson | Health Care | Pharmaceuticals | United States | 400 | 3% |
| XOM | Exxon Mobil Corp. | Energy | Integrated Oil & Gas | United States | 500 | 2% |

### Supply Chain & Competitor Tickers (17 tickers)

| Ticker | Name | Sector | Industry | Geography | Market Cap ($B) | Role |
|--------|------|--------|----------|-----------|----------------|------|
| ASML | ASML Holding | Information Technology | Semiconductor Equipment | Netherlands | 350 | Supplies TSM, INTC, MU |
| LRCX | Lam Research | Information Technology | Semiconductor Equipment | United States | 120 | Supplies TSM, INTC, MU |
| AMAT | Applied Materials | Information Technology | Semiconductor Equipment | United States | 150 | Supplies TSM, INTC, MU, LRCX |
| MU | Micron Technology | Information Technology | Semiconductors | United States | 130 | Supplies AAPL, MSFT, AMZN |
| QCOM | Qualcomm Inc. | Information Technology | Semiconductors | United States | 200 | Supplies AAPL, META |
| AVGO | Broadcom Inc. | Information Technology | Semiconductors | United States | 700 | Supplies AAPL, MSFT |
| TXN | Texas Instruments | Information Technology | Semiconductors | United States | 170 | Supplies AAPL, TSLA, BA |
| INTC | Intel Corp. | Information Technology | Semiconductors | United States | 110 | Supplies MSFT, AMZN, META |
| AMD | Advanced Micro Devices | Information Technology | Semiconductors | United States | 220 | Competes: NVDA, INTC |
| CRM | Salesforce Inc. | Information Technology | Application Software | United States | 260 | Competes: MSFT |
| GS | Goldman Sachs Group | Financials | Investment Banking | United States | 150 | Competes: JPM |
| V | Visa Inc. | Financials | Transaction Processing | United States | 550 | Competes: MA |
| MA | Mastercard Inc. | Financials | Transaction Processing | United States | 420 | Competes: V |
| TSLA | Tesla Inc. | Consumer Discretionary | Automobile Manufacturers | United States | 800 | Customer of TXN, NVDA |
| NFLX | Netflix Inc. | Communication Services | Movies & Entertainment | United States | 300 | Competes: META, DIS |
| DIS | Walt Disney Co. | Communication Services | Movies & Entertainment | United States | 200 | Competes: META, NFLX |
| BA | Boeing Co. | Industrials | Aerospace & Defense | United States | 130 | Customer of TXN |

**Total: 27 tickers.** The service only ingests articles mentioning these tickers from the scraper API. Custom portfolios can use ANY of these 27 tickers. Tickers not in this list are accepted but won't match any articles or graph relationships.

---

## 13. Upstream Scraper API Reference

The Mock Intelligence Service gets its articles from an external scraper API. This section documents that upstream API for context.

### Connection Details

| Detail | Value |
|--------|-------|
| Base URL | `http://159.89.162.233:5000/api/v1` |
| Auth Header | `X-API-Key: b44e4bbc5f2ed67406abd9102a210437c93628b9741e0259e06f20c0515ad4ad` |
| Volume | ~450-600 articles/day, ~2-4 per 5-min poll |
| Content | Real financial news articles, factual reporting only |

### Key Endpoint: GET /articles/feed

This is what the mock service polls every 5 minutes.

```
GET /api/v1/articles/feed?ticker=AAPL,MSFT,...&since=<cursor>&limit=100
```

| Param | Type | Description |
|-------|------|-------------|
| `ticker` | string | Comma-separated tickers to filter by |
| `since` | string | Timestamp cursor (ISO 8601). Returns articles newer than this |
| `limit` | integer | Max articles per response (default 100) |

**Response:**
```json
{
  "data": [
    {
      "id": 12428112,
      "url": "https://finance.yahoo.com/news/...",
      "title": "NVIDIA reports record quarterly revenue...",
      "summary": "<p>NVIDIA Corp reported...</p>",
      "source": "Yahoo Finance",
      "published_at": "2026-02-14T22:15:00",
      "fetched_at": "2026-02-15T01:03:32.510258",
      "classified_at": "2026-02-15T02:02:25.758567",
      "tickers": ["NVDA", "TSM"],
      "batch_id": "b_20260215_0200",
      "cluster_label": 3
    }
  ],
  "meta": {
    "count": 4,
    "has_more": false,
    "latest_timestamp": "2026-02-15T02:02:25.758567"
  }
}
```

**Important**: The scraper returns `summary` with **raw HTML** (e.g., `<p>`, `<b>`, `&amp;`). The mock service **sanitizes** this: strips HTML tags and decodes entities before storing.

### Other Scraper Endpoints (for reference)

| Endpoint | Description |
|----------|-------------|
| `GET /api/v1/articles/{id}` | Single article by ID |
| `GET /api/v1/companies` | List of tracked companies |
| `GET /api/v1/companies/{ticker}` | Company details |
| `GET /api/v1/clusters/{batch_id}/{label}` | Article cluster |
| `GET /api/v1/stats` | Scraper statistics |
| `GET /api/v1/health` | Scraper health check |

The frontend does NOT need to call the scraper API directly. The mock service handles all data ingestion.

---

## 14. Frontend Integration Patterns

### Pattern 1: Dashboard Homepage (single POST)

```javascript
const API = 'http://localhost:8001';
const KEY = 'hm-dev-key-change-in-prod';

async function loadDashboard(holdings) {
  const resp = await fetch(`${API}/api/dashboard`, {
    method: 'POST',
    headers: { 'X-API-Key': KEY, 'Content-Type': 'application/json' },
    body: JSON.stringify({
      holdings: holdings,
      include: ['digest', 'exposure', 'alerts']
    })
  });
  const { data, meta } = await resp.json();

  // data.digest.sections.direct_news     -> headline cards
  // data.digest.sections.risk_alerts     -> risk alert banners
  // data.digest.sections.developing_stories -> narrative timeline
  // data.exposure.by_sector              -> pie chart
  // data.exposure.concentration_risks    -> warning badges
  // data.alerts                          -> critical alert cards
  // meta.portfolio_hash                  -> cache key
}
```

### Pattern 2: Article Detail Page (single GET)

```javascript
async function loadArticleDetail(articleId, portfolio) {
  const headers = { 'X-API-Key': KEY };
  if (portfolio) {
    // Format: "AAPL:30,GOOGL:25,TSLA:20"
    headers['X-Portfolio'] = portfolio.map(h => `${h.ticker}:${h.weight}`).join(',');
  }

  const resp = await fetch(`${API}/api/articles/${articleId}/full`, { headers });
  const { data } = await resp.json();

  // data.article.title                  -> page title
  // data.article.enrichment.entities    -> entity chips with sentiment colors
  // data.article.enrichment.signals     -> signal type badges
  // data.article.enrichment.narrative   -> "Part of: NVDA Earnings Developments" link
  // data.article.enrichment.graph_contexts -> graph visualization
  // data.article.enrichment.contradiction -> "Contradicts: ..." warning
  // data.article.enrichment.historical_patterns -> "Past precedent" cards
  // data.relevance.per_holding_relevance -> tier badges per holding
  // data.summaries                      -> "Why this matters" cards per holding
}
```

### Pattern 3: Infinite Scroll Article Feed

```javascript
let cursor = null;
const PAGE_SIZE = 20;

async function loadMore(tickerFilter = null) {
  const params = new URLSearchParams({ limit: PAGE_SIZE });
  if (tickerFilter) params.set('ticker', tickerFilter);
  if (cursor) params.set('after_id', cursor);

  const resp = await fetch(`${API}/api/articles?${params}`, {
    headers: { 'X-API-Key': KEY }
  });
  const { data, meta } = await resp.json();

  cursor = meta.next_cursor;  // null when no more pages
  return {
    articles: data,
    total: meta.total,
    hasMore: cursor !== null
  };
}

// Usage:
// const page1 = await loadMore();        // First page
// const page2 = await loadMore();        // Next page (uses cursor)
// const filtered = await loadMore('AAPL'); // Reset + filter (set cursor=null first)
```

### Pattern 4: Signal Analysis Chart

```javascript
async function loadSignalAnalysis(holdings, days = 7) {
  const resp = await fetch(`${API}/api/signals/aggregate`, {
    method: 'POST',
    headers: { 'X-API-Key': KEY, 'Content-Type': 'application/json' },
    body: JSON.stringify({ holdings, days })
  });
  const { data } = await resp.json();

  // Bar chart: Object.entries(data.by_signal_type).map(([type, info]) => ({
  //   label: type,
  //   positive: info.positive,
  //   negative: info.negative,
  //   trend: info.trend
  // }))

  // Per-holding cards: Object.entries(data.by_holding).map(([ticker, info]) => ({
  //   ticker,
  //   sentiment: info.net_sentiment,    // -1 to 1, color red/green
  //   dominant: info.dominant_signal,
  //   risk: info.risk_signals,
  //   opportunity: info.opportunity_signals
  // }))

  // Portfolio summary banner:
  // data.portfolio_summary.net_sentiment -> overall sentiment gauge
  // data.portfolio_summary.top_opportunity -> "Best: EARNINGS_REPORT"
  // data.portfolio_summary.top_risk -> "Watch: SUPPLY_DISRUPTION"
}
```

### Pattern 5: Knowledge Graph Explorer

```javascript
// Entity detail with graph visualization
async function exploreEntity(ticker) {
  const resp = await fetch(`${API}/api/explore/entity/${ticker}`, {
    headers: { 'X-API-Key': KEY }
  });
  const { data } = await resp.json();

  // Center node: data.ticker, data.name
  // Supplier nodes: data.graph.relationships.filter(r => r.type === 'SUPPLIED_BY')
  // Customer nodes: data.graph.relationships.filter(r => r.type === 'SUPPLIES_TO')
  // Competitor nodes: data.graph.relationships.filter(r => r.type === 'COMPETES_WITH')
  // Extended network: data.graph.second_hop_connections

  // Color by significance: 'critical' = red, 'important' = blue
  // Badge: data.in_portfolio ? "In Portfolio" : null
}

// Search autocomplete
async function searchEntities(query) {
  const resp = await fetch(`${API}/api/explore/search?q=${encodeURIComponent(query)}`, {
    headers: { 'X-API-Key': KEY }
  });
  const { data } = await resp.json();
  return data; // [{ticker, name, sector}, ...]
}
```

### Pattern 6: Notification Badge

```javascript
async function getUnreadAlerts(portfolio, lastSeenTimestamp) {
  const headers = { 'X-API-Key': KEY };
  if (portfolio) {
    headers['X-Portfolio'] = portfolio;
  }

  const resp = await fetch(`${API}/api/alerts/history?limit=50`, { headers });
  const { data } = await resp.json();

  const unread = data.filter(a => new Date(a.triggered_at) > new Date(lastSeenTimestamp));
  return {
    count: unread.length,
    alerts: unread,
    hasHighSeverity: unread.some(a => a.severity === 'high')
  };
}
```

---

## 15. Data Lifecycle & Timing

### Ingestion Flow

```
Scraper API (external, always running)
  |
  |  Mock service polls every POLL_INTERVAL seconds (default: 300 = 5 min)
  |  GET /articles/feed?ticker=<27 tickers>&since=<cursor>&limit=100
  |  If has_more=true, continues polling immediately (drains backlog)
  |  If has_more=false, sleeps for POLL_INTERVAL
  v
For each new article (not already in SQLite by ID):
  |
  |  1. Sanitize HTML from summary
  |  2. Run enrichment pipeline (entities, signals, graph, narrative, etc.)
  |  3. Run processing pipeline (relevance, discovery, risk, alerts, summaries)
  |  4. INSERT into SQLite articles table
  |  5. INSERT any triggered alerts into alert_history table
  |  6. INSERT/UPDATE narrative in narratives table
  |  7. Update poller cursor state
  v
Data available via API immediately after INSERT
```

### Cold Start Behavior

On first startup with an empty database:
1. Poller starts with no cursor (fetches from the beginning)
2. Scraper returns articles in chronological batches of 100
3. With `has_more=true`, the poller drains without sleeping
4. ~2,200+ historical articles are backfilled in ~1-2 minutes
5. API is usable immediately (returns whatever has been ingested so far)

### Rolling Windows

Several endpoints use a **rolling 24-hour window** (not midnight-to-midnight):

| Endpoint | Window |
|----------|--------|
| `GET /api/discovery/today` | Articles with `created_at >= now - 24h` |
| `GET /api/risk/alerts` | Articles with `created_at >= now - 24h` |
| `GET /api/digest/today` | Articles with `created_at >= now - 24h` |
| `POST /api/dashboard` (digest, alerts sections) | Articles with `created_at >= now - 24h` |

The `POST /api/signals/aggregate` endpoint uses a **day-based window** (1-30 days, based on `date(created_at)`).

### Data Growth

- **Steady state**: ~2-4 new articles every 5 minutes, ~50-100 per day
- **SQLite size**: Grows ~1-2 MB per day
- **No automatic cleanup**: Data accumulates indefinitely

### Reset

Delete the SQLite database file and restart:
```bash
rm mock_intelligence.db
python mock_service.py
```

---

## 16. Endpoint Summary Table

| # | Method | Path | Auth | Portfolio | Stream | Description |
|---|--------|------|------|-----------|--------|-------------|
| 1 | GET | `/api/health` | No | No | - | Service status + article count |
| 2 | GET | `/api/articles` | Yes | No | 1 | Paginated article feed with enrichment |
| 3 | GET | `/api/articles/{id}` | Yes | No | 1 | Single article with enrichment |
| 4 | GET | `/api/articles/{id}/full` | Yes | Header | 1+2+8 | Article + relevance + summaries (batch) |
| 5 | GET | `/api/articles/{id}/relevance` | Yes | Header | 2 | 7-tier relevance scoring |
| 6 | GET | `/api/articles/{id}/summary` | Yes | Header | 8 | Per-holding explanations (tier 1-5 only) |
| 7 | GET | `/api/discovery/today` | Yes | Header | 3 | Entity discoveries (rolling 24h) |
| 8 | GET | `/api/risk/alerts` | Yes | Header | 4 | Correlated risk alerts (rolling 24h) |
| 9 | GET | `/api/risk/exposure` | Yes | Header | 7 | Portfolio concentration analysis |
| 10 | GET | `/api/digest/today` | Yes | Header | 5 | Daily briefing, 6 sections (rolling 24h) |
| 11 | GET | `/api/alerts/history` | Yes | Header | 6 | Triggered notification history |
| 12 | GET | `/api/narratives/active` | Yes | No | - | Developing stories (2+ articles) |
| 13 | GET | `/api/portfolios` | Yes | No | - | List portfolios (demo only) |
| 14 | GET | `/api/portfolios/{id}/holdings` | Yes | No | - | Portfolio holdings and weights |
| 15 | GET | `/api/explore/entity/{ticker}` | Yes | No | - | Entity details + graph context |
| 16 | GET | `/api/explore/search` | Yes | No | - | Search companies by name/ticker |
| 17 | POST | `/api/dashboard` | Yes | Body | 4+5+6+7 | Batch: digest + exposure + alerts + narratives + history |
| 18 | POST | `/api/signals/aggregate` | Yes | Body | - | Signal aggregation over time window |

**Portfolio column**: "Header" = accepts `X-Portfolio` header. "Body" = accepts portfolio in POST request body. "No" = no portfolio support (global data).

---

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `SCRAPER_BASE` | `http://159.89.162.233:5000/api/v1` | Upstream scraper API base URL |
| `SCRAPER_KEY` | `b44e4bbc...` | Upstream scraper API key |
| `DB_DIR` | Current directory | Directory for `mock_intelligence.db` |
| `POLL_INTERVAL` | `300` | Seconds between scraper polls |
| `INTELLIGENCE_API_KEY` | `hm-dev-key-change-in-prod` | API key for authenticating to this service |

---

## Docker Setup

### Option A: docker-compose

```bash
docker-compose up -d mock-intelligence
```

Container: `hivemind_mock` | Port: `8001` | Network: `hivemind_network`

### Frontend Container Connection

```yaml
# your-frontend/docker-compose.yml
services:
  frontend:
    build: .
    ports:
      - "3000:3000"
    environment:
      HIVEMIND_API_URL: http://hivemind_mock:8001
      HIVEMIND_API_KEY: hm-dev-key-change-in-prod
    networks:
      - hivemind_network

networks:
  hivemind_network:
    external: true
    name: hivemind_network
```

### Networking Summary

| Caller | Base URL |
|--------|----------|
| Docker container on `hivemind_network` | `http://hivemind_mock:8001` |
| Browser (client-side JS) | `http://localhost:8001` |
| Host machine (server-side) | `http://localhost:8001` |
| Frontend SSR in Docker | `http://hivemind_mock:8001` |

### Option B: Local Development (no Docker)

```bash
python mock_service.py
# Service starts on http://localhost:8001
# SQLite database created at ./mock_intelligence.db
```
