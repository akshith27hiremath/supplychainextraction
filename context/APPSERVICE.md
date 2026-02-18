# Hivemind Pipeline Service - Output Specification

## Overview

This document describes the complete output specification of the Hivemind enrichment and processing pipeline as a microservice within the larger Hivemind Financial Intelligence application.

---

## Input → Output Map

```
ARTICLE IN (title, content, source, date)
    │
    ├─→ [1] ENRICHED ARTICLE (per-article, stored once)
    │       ├── Entity Mentions (who's mentioned, role, sentiment)
    │       ├── Signals (what happened: M&A, earnings, regulatory...)
    │       ├── Graph Context (supply chain map for each entity)
    │       ├── Narrative Thread (which ongoing story this belongs to)
    │       ├── Contradiction Flag (does it contradict earlier coverage?)
    │       ├── Historical Patterns (similar past events, how they resolved)
    │       ├── Freshness Updates (which graph relationships got confirmed)
    │       └── Graph Change Candidates (new relationships discovered)
    │
    └─→ [2-8] PER-USER OUTPUTS (computed for each user's portfolio)
            ├── [2] Relevance Score (0-1 score + tier 1-7 per holding)
            ├── [3] Discovery Results (hidden connections found)
            ├── [4] Risk Alerts (correlated risks across holdings)
            ├── [5] Daily Digest (curated summary with 6 sections)
            ├── [6] Triggered Alerts (user-configured notifications)
            ├── [7] Exposure Updates (portfolio concentration changes)
            └── [8] Personalized Summary (per-holding explanation)
```

---

## The 8 Output Streams in Detail

### Stream 1: Enriched Article

One per article. Stored in `enriched_articles` table.

```json
{
  "entities": [
    {
      "entity_id": "AAPL",
      "surface_form": "Apple",
      "canonical_name": "Apple Inc.",
      "role": "PRIMARY_SUBJECT",
      "sentiment": "NEGATIVE",
      "role_confidence": 0.95,
      "context_snippet": "Apple faces supply disruption..."
    }
  ],
  "signals": [
    {
      "signal_type": "SUPPLY_DISRUPTION",
      "direction": "NEGATIVE",
      "magnitude_category": "major",
      "primary_entity_name": "Apple",
      "evidence_snippet": "TSMC warned of 3-month delays...",
      "signal_timeframe": "near_term"
    }
  ],
  "graph_contexts": {
    "AAPL": {
      "supplier_count": 47,
      "customer_count": 120,
      "relationships": [{"type": "SUPPLIES_TO", "other": "TSMC", "significance": "critical"}],
      "second_hop_connections": [{"target": "ASML", "via": "TSMC"}]
    }
  },
  "narrative": {
    "narrative_id": "narr_abc",
    "is_new_narrative": false,
    "narrative_position": 8,
    "status": "developing",
    "sentiment_trajectory": "worsening"
  },
  "contradiction": null,
  "historical_patterns": [
    {
      "past_headline": "Apple Supply Crisis 2023",
      "similarity_score": 0.87,
      "narrative_duration_days": 45,
      "narrative_resolution": "Supply chain stabilized"
    }
  ]
}
```

### Stream 2: Relevance Score

One per user per article. 7-tier system.

| Tier | Name              | Example                                           |
|------|-------------------|---------------------------------------------------|
| 1    | Direct Primary    | Article about Apple, you hold Apple               |
| 2    | Direct Secondary  | Article mentions Apple as secondary               |
| 3    | Supply Chain      | Article about TSMC, which supplies your Apple     |
| 4    | Competitive       | Article about Samsung, Apple's competitor          |
| 5    | Shared Dependency | Multiple holdings share an affected supplier       |
| 6    | Sector            | Broader sector news affecting your holdings        |
| 7    | Second-Hop        | ASML (supplies TSMC, which supplies your Apple)   |

```json
{
  "article_id": 12345,
  "user_id": "usr_abc",
  "overall_relevance_score": 0.87,
  "per_holding_relevance": [
    {
      "holding_ticker": "AAPL",
      "relevance_tier": 1,
      "relevance_score": 0.95,
      "relationship_path": "direct",
      "explanation": "Article directly discusses Apple supply chain"
    },
    {
      "holding_ticker": "NVDA",
      "relevance_tier": 5,
      "relevance_score": 0.72,
      "relationship_path": "TSMC → shared supplier",
      "explanation": "TSMC also supplies NVIDIA chips"
    }
  ]
}
```

### Stream 3: Discovery Results

New entities the user should know about.

```json
{
  "discovered_entity_name": "ASML Holding",
  "discovery_type": "second_hop",
  "discovery_score": 0.82,
  "connected_holdings": ["AAPL", "NVDA"],
  "path_to_portfolio": [
    {"from": "ASML", "relationship": "SUPPLIES_TO", "to": "TSM"},
    {"from": "TSM", "relationship": "SUPPLIES_TO", "to": "AAPL"}
  ],
  "explanation": "Supplier to TSMC, which supplies 2 of your holdings"
}
```

### Stream 4: Risk Alerts

Correlated risks across portfolio.

```json
{
  "correlation_type": "shared_supplier",
  "affected_holdings": ["AAPL", "NVDA", "AMD"],
  "combined_portfolio_exposure_pct": 0.35,
  "severity_tier": "high",
  "cause_description": "TSMC production issues affect 3 holdings",
  "explanation": "35% of your portfolio depends on TSMC"
}
```

### Stream 5: Daily Digest

6-section curated daily summary.

| Section            | Content                        | Max Items |
|--------------------|--------------------------------|-----------|
| direct_news        | Articles about your holdings   | 10        |
| related_news       | Supply chain / competitor news | 15        |
| risk_alerts        | Medium+ severity risks         | 5         |
| developing_stories | Active narratives              | 5         |
| discovery          | New entities found             | 5         |
| sector_context     | Sector-level trends            | 5         |

```json
{
  "digest_id": "dg_20250715",
  "user_id": "usr_abc",
  "generated_at": "2025-07-15T06:00:00Z",
  "sections": {
    "direct_news": [
      {
        "article_id": 12345,
        "headline": "Apple Faces TSMC Supply Delays",
        "relevance_score": 0.95,
        "affected_holdings": ["AAPL"],
        "summary": "TSMC warned of 3-month chip production delays..."
      }
    ],
    "related_news": [],
    "risk_alerts": [],
    "developing_stories": [
      {
        "narrative_id": "narr_abc",
        "title": "Semiconductor Supply Chain Disruption",
        "article_count": 8,
        "sentiment_trajectory": "worsening",
        "affected_holdings": ["AAPL", "NVDA"]
      }
    ],
    "discovery": [],
    "sector_context": []
  }
}
```

### Stream 6: Triggered Alerts

User-configured notifications. 7 trigger types:

- `direct_mention` - Article mentions a holding directly
- `relevance_threshold` - Relevance score exceeds user-set threshold
- `exposure_threshold` - Sector/geo exposure exceeds limit
- `watchlist_mention` - Entity on user's watchlist appears
- `narrative_update` - Tracked narrative has new development
- `contradiction` - New article contradicts earlier coverage
- `sector_news` - Sector-wide event affects holdings

```json
{
  "alert_id": "alt_xyz",
  "user_id": "usr_abc",
  "trigger_type": "direct_mention",
  "triggered_at": "2025-07-15T14:30:00Z",
  "article_id": 12345,
  "headline": "Apple Faces TSMC Supply Delays",
  "matched_holdings": ["AAPL"],
  "severity": "high",
  "summary": "Critical supplier TSMC announced production delays affecting Apple"
}
```

### Stream 7: Exposure Updates

Portfolio concentration analysis.

```json
{
  "user_id": "usr_abc",
  "computed_at": "2025-07-15T06:00:00Z",
  "by_sector": {
    "Information Technology": {
      "exposure_pct": 0.45,
      "holdings": ["AAPL", "NVDA", "MSFT"],
      "trend": "increasing"
    },
    "Semiconductors": {
      "exposure_pct": 0.22,
      "holdings": ["NVDA", "AMD", "TSM"],
      "trend": "stable"
    }
  },
  "by_geography": {
    "United States": {"exposure_pct": 0.65},
    "Taiwan": {"exposure_pct": 0.22},
    "Netherlands": {"exposure_pct": 0.08}
  },
  "concentration_risks": [
    {
      "risk_type": "geographic",
      "category": "Taiwan",
      "exposure_pct": 0.22,
      "severity": "high",
      "description": "22% portfolio exposure to Taiwan semiconductor manufacturing"
    },
    {
      "risk_type": "supplier",
      "category": "TSMC",
      "dependent_holdings": ["AAPL", "NVDA", "AMD"],
      "severity": "critical",
      "description": "Single supplier dependency for 3 holdings"
    }
  ]
}
```

### Stream 8: Personalized Summary

Per-holding explanation of why an article matters.

```json
{
  "article_id": 12345,
  "user_id": "usr_abc",
  "holding_ticker": "AAPL",
  "summary": "This article about TSMC production delays is relevant to your Apple holding (15% of portfolio) because TSMC is Apple's critical chip supplier. Historical pattern: Similar supply disruptions in 2023 lasted 45 days before resolving.",
  "action_context": "Monitor for follow-up reports on TSMC recovery timeline",
  "confidence": 0.91
}
```

---

## API Endpoints for Mock Service

These are the endpoints the frontend needs to consume. A mock service should return realistic dummy data matching the schemas above.

| Endpoint                          | Method | Returns                            |
|-----------------------------------|--------|------------------------------------|
| `/api/articles`                   | GET    | List of enriched articles          |
| `/api/articles/{id}`              | GET    | Single enriched article (Stream 1) |
| `/api/articles/{id}/relevance`    | GET    | Relevance score for user (Stream 2)|
| `/api/articles/{id}/summary`      | GET    | Personalized summary (Stream 8)    |
| `/api/discovery/today`            | GET    | Today's discoveries (Stream 3)     |
| `/api/digest/today`               | GET    | Daily digest with 6 sections (Stream 5) |
| `/api/risk/alerts`                | GET    | Active risk alerts (Stream 4)      |
| `/api/risk/exposure`              | GET    | Portfolio exposure breakdown (Stream 7) |
| `/api/narratives/active`          | GET    | Developing stories                 |
| `/api/alerts/history`             | GET    | Triggered notifications (Stream 6) |

### Additional Endpoints (from existing API routes)

| Endpoint                          | Method | Returns                            |
|-----------------------------------|--------|------------------------------------|
| `/api/auth/login`                 | POST   | JWT token pair                     |
| `/api/auth/register`              | POST   | User creation + JWT                |
| `/api/portfolios`                 | GET    | User's portfolios                  |
| `/api/portfolios/{id}/holdings`   | GET    | Holdings in a portfolio            |
| `/api/watchlists`                 | GET    | User's watchlists                  |
| `/api/alerts/config`              | GET    | User's alert configurations        |
| `/api/alerts/config`              | POST   | Create new alert rule              |
| `/api/explore/entity/{id}`        | GET    | Entity details + graph neighbors   |
| `/api/explore/search`             | GET    | Search entities by name/ticker     |
| `/api/feedback`                   | POST   | User feedback on relevance scores  |

---

## Database Tables (Reference)

### Enrichment Output Tables
- `enriched_articles` - Enriched article data (Stream 1)
- `article_entities` - Entity mentions per article
- `article_signals` - Signals extracted per article
- `article_graph_contexts` - Graph context snapshots
- `narrative_threads` - Ongoing narrative tracking
- `narrative_articles` - Article-to-narrative mapping
- `contradiction_pairs` - Detected contradictions
- `historical_pattern_matches` - Similar past events

### Processing Output Tables
- `user_article_relevance` - Per-user relevance scores (Stream 2)
- `discovery_results` - New entity discoveries (Stream 3)
- `correlated_risk_alerts` - Portfolio risk alerts (Stream 4)
- `daily_digests` - Daily digest content (Stream 5)
- `alert_history` - Triggered alert records (Stream 6)
- `user_exposure_snapshots` - Exposure analysis (Stream 7)

### Neo4j Graph (Knowledge Graph)
- **Nodes**: Company, Sector, Geography, Source, Theme
- **Relationships**: SUPPLIES_TO, COMPETES_WITH, BELONGS_TO_SECTOR, HEADQUARTERED_IN, HAS_THEME
- **Properties**: weight, confidence, last_confirmed, relationship_type

---

## Architecture Context

```
                    ┌─────────────┐
                    │  Cloud DB   │  58,543 articles
                    │ (PostgreSQL)│  (scraper output)
                    └──────┬──────┘
                           │
                           ▼
              ┌────────────────────────┐
              │  Enrichment Pipeline   │  8-step per-article processing
              │  (hivemind-enrichment) │  Entity → Signal → Graph → Narrative
              └────────────┬───────────┘
                           │
                    ┌──────┴──────┐
                    │  Local DB   │  Enriched data + Graph
                    │ (PG + Neo4j)│
                    └──────┬──────┘
                           │
              ┌────────────────────────┐
              │  Processing Pipeline   │  Per-user computation
              │  (hivemind-processing) │  Relevance → Risk → Digest → Alert
              └────────────┬───────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │    Hivemind API        │  REST endpoints for frontend
              │    (hivemind-api)      │  Auth + CRUD + Real-time
              └────────────────────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │    Frontend App        │  Dashboard, Portfolio, Alerts
              └────────────────────────┘
```