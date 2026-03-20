# Home Décor Growth Architecture
_Last updated: 2026-03-19 13:55 UTC_

## 1. Project Structure
- **Objective:** Build a profitable, automation-friendly ecommerce + content engine around US-sourced home décor with fast shipping and strong aesthetics.
- **Workstreams:** (a) Storefront & offers, (b) Supplier & logistics network, (c) Content + distribution, (d) Automation & analytics, (e) Finance/token hygiene.
- **Outputs:** Shopify store + landing funnels, faceless content channels (TikTok/Reels/Shorts), supplier scorecards, dashboards, SOPs.

## 2. System Flow (text diagram)
```
Audience  ──▶ Content Engine ──▶ CTAs (lead magnets, offers)
              │                          │
              ▼                          ▼
        Email/SMS CRM ──▶ Shopify Storefront ──▶ Post-purchase flows
              ▲                          │
              │                          ▼
      Analytics & Token Hub ◀── Automation Layer ──▶ Supplier OMS
```

## 3. Core Components & Flows
### 3.1 Content & Audience Engine
- Daily micro-content batches (AI-assisted scripts + stock/B-roll + voice).
- Pillars: Mood-board makeovers, “under $X” bundles, lighting hacks, trend reactions.
- Distribution loop: schedule via Metricool/Later, recycle top clips, tag CTA to quiz/email capture.

### 3.2 Storefront & Offers
- Shopify theme optimized for bundles + AOV lifts (cross-sell, financing, limited drops).
- Landing pages per sub-niche (ambient lighting, peel-and-stick installs, faux greenery).
- Cart flows: Shop Pay / PayPal / financing, post-purchase survey feeding analytics.

### 3.3 Supplier & Logistics Network
- Tiered supplier mix:
  1. **US dropship/wholesale** (Aspire Home Accents, Sagebrook Home, Benzara, HomeRoots, Nearly Natural).
  2. **Marketplace bridges** (Wayfair/TopDawg/GIGA-US) for breadth.
  3. **Platform aggregators** (Syncee, DropCommerce, AppScenic) for automation + stock sync.
- Scorecard dimensions: shipping SLA, warehouse coverage, catalog depth, branding options, return policies.

### 3.4 Automation & Analytics Layer
- Headless browsing + scraping for supplier intel.
- Airtable/Notion-style base (CLI synced) to log suppliers, SKUs, costs, shipping, content tests.
- Token hub records LLM usage + decision logs.
- Scripts for order routing + stock alerts (future: connect to Shopify webhooks).

## 4. Data Stores
| Store | Purpose | Notes |
| --- | --- | --- |
| `progress-hub.md` | High-level status + token log | Snapshot shared via paste link |
| `architecture.md` | This blueprint | Update with major design changes |
| Supplier DB (planned) | Detailed supplier metrics | Likely Airtable/CSV synced via git |
| Content Queue (planned) | Scripts/assets for TikTok/YT | autop-run via CLI scheduler |

## 5. External Services
- **Shopify** (storefront, checkout).
- **Syncee / AppScenic / DropCommerce** for US/EU supplier automation.
- **Wayfair/TopDawg/GIGA-US** plug-ins for wide catalog + fast US warehouses.
- **Paste.rs** (temporary hub hosting).
- **Playwright/Lynx/cURL** for headless research.
- Future: **Metricool/Later** for scheduling, **Airtable** for lightweight DB, **Stripe/PayPal/Shop Pay** for payments.

## 6. Infrastructure Snapshot
- Host machine: Mac mini (Apple Silicon) with Homebrew + CLI tooling (lynx installed).
- Access: SSH key-based via Tailscale IP `100.107.189.14`.
- Version control: local for now; future GitHub repo for hub + SOPs.
- Monitoring: manual for now; plan to add cron/tmux keepalive for long-running scripts.

## 7. Security & Compliance
- SSH key auth only; password login disabled.
- Token usage logged per session; sensitive supplier data kept local (no public paste).
- When handling customer data (later), ensure Shopify + CRM compliance (GDPR/CCPA).
- Evaluate SOC 2 reports or trust signals for suppliers (esp. for finance flows).

## 8. Development / Research Workflow
1. **Collect** supplier intel via headless browser/lynx.
2. **Log** structured facts into supplier DB + hub.
3. **Synthesize** insights into action items (e.g., which supplier to trial).
4. **Iterate** storefront/content automations accordingly.
5. **Publish** updates to hub + architecture doc; notify Nolan at 08:00 ET daily.

## 9. Future Considerations
- Spin up lightweight static site (GitHub Pages) for live hub instead of paste.
- Build supplier KPI dashboard (shipping SLA alerts, margin tracking).
- Integrate AI assistants for copy/video script batching.
- Add warehouse/3PL layer once volume justifies holding inventory.
- Token quota guardrails (automatic alerts when usage spikes).

## 10. Glossary & References
- **SLA:** Service Level Agreement (shipping time commitment).
- **Hub:** combined progress + token log shared with Nolan.
- **Headless browsing:** CLI-based scraping of supplier info (lynx, Playwright).
- **LLM tokens:** prompt/response usage we track for budget.

## 11. Metadata
- **Owner:** Ned (AI assistant).
- **Primary Stakeholder:** Nolan (“Nolo”).
- **Last Major Change:** 2026-03-19 — initial architecture draft.
- **Related Files:** `progress-hub.md`, future supplier CSV, SOPs.
