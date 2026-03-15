# Business Requirements Document
## AOE-App — AI Visibility & Answer Engine Optimization Platform
### aeo-app.ai | For Digital Marketing Agencies

---

| Document Metadata | |
|---|---|
| **Document Title** | AOE-App — Business Requirements Document (aeo-app.ai) |
| **Version** | 1.0 |
| **Status** | Draft |
| **Prepared By** | Founder / Product Owner |
| **Date** | March 2026 |
| **Classification** | Confidential |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Vision & Product Strategy](#3-vision--product-strategy)
4. [Market Context](#4-market-context)
5. [Target Users & Personas](#5-target-users--personas)
6. [Goals & Success Metrics](#6-goals--success-metrics)
7. [Feature Inventory & Functional Requirements](#7-feature-inventory--functional-requirements)
   - 7.1 Question Intelligence Engine
   - 7.2 Content Analysis & Scoring
   - 7.3 Schema Markup Generator
   - 7.4 AI Visibility Monitor
   - 7.5 GEO Authority Builder
   - 7.6 Content Brief Generator
   - 7.7 Reporting & Client Dashboard
   - 7.8 Workflow & Collaboration
8. [System Architecture Overview](#8-system-architecture-overview)
9. [Technical Requirements](#9-technical-requirements)
10. [Data Requirements](#10-data-requirements)
11. [Integration Requirements](#11-integration-requirements)
12. [Non-Functional Requirements](#12-non-functional-requirements)
13. [User Stories](#13-user-stories)
14. [MVP Definition](#14-mvp-definition)
15. [Product Roadmap](#15-product-roadmap)
16. [Risk Register](#16-risk-register)
17. [Assumptions & Constraints](#17-assumptions--constraints)
18. [Appendix](#18-appendix)

---

## 1. Executive Summary

AOE-App is a B2B SaaS platform designed to automate the discovery, optimization, and monitoring process that digital marketing agencies need to win visibility in AI-powered answer engines and generative AI platforms. As of 2026, 69% of Google searches end without a click, over 800 million users interact with ChatGPT weekly, and AI Overviews appear in 16%+ of all searches. Yet no comprehensive tooling exists to help agencies systematically manage this new visibility layer for their clients.

AOE-App solves this by providing an end-to-end framework: automatically mining the 40–60 high-value questions a brand must answer, scoring existing content against AEO/GEO best practices, generating schema markup, tracking AI citations across ChatGPT, Perplexity, Google AI Overviews, and Gemini, and producing white-label client reports.

The founding team brings deep AI engineering and software development capability. This document defines the full scope of requirements needed to build and launch AOE-App to market.

---

## 2. Problem Statement

### 2.1 The Core Problem

Digital marketing agencies face a rapidly deteriorating situation in organic search. Traditional SEO — optimising for ranked blue links — is being displaced by AI-generated answers. Their clients ask: "Why is my traffic down even though my rankings haven't changed?" The answer is zero-click AI answers. But agencies currently have no systematic way to:

- **Discover** which questions their clients need to answer across AI platforms
- **Audit** whether existing content would be selected as an AI answer
- **Implement** the technical changes (schema markup, answer-first structure) at scale
- **Monitor** whether their clients are being cited by ChatGPT, Perplexity, or Gemini
- **Prove ROI** to clients in a world where AI citations don't always produce direct clicks

### 2.2 The Agency Workflow Gap

Currently, if an agency wants to do AEO/GEO properly for a client, the process looks like this:

1. Manually search Google's "People Also Ask" boxes — one query at a time
2. Export questions to a spreadsheet and manually deduplicate
3. Manually review each content page against AEO best practices
4. Hand-write JSON-LD schema markup for every page
5. Manually run prompts through ChatGPT and Perplexity to check for citations — with no tracking or history
6. Build manual reports for clients from screenshots

This process takes 8–20 hours per client per month. It is inconsistent, unscalable, and largely guesswork.

### 2.3 The Competitive Gap

Existing SEO tools (Semrush, Ahrefs, Moz) were built for the link-ranking era. They have begun adding AI features but treat them as afterthoughts. No purpose-built platform exists that:

- Treats AEO and GEO as first-class disciplines
- Automates the question discovery process at scale
- Monitors AI citation rates across multiple platforms
- Provides the framework, not just data — guiding agencies through what to do and in what order

---

## 3. Vision & Product Strategy

### 3.1 Vision Statement

> AOE-App gives digital marketing agencies the infrastructure to win visibility in the AI-answer era — automatically discovering what questions matter, diagnosing whether their content would be chosen as an answer, and proving that their clients are present inside the AI platforms their customers use every day.

### 3.2 Product Positioning

AOE-App is positioned as the **operating system for AI-era visibility** — not a reporting tool, not an add-on, but the central workflow platform that agencies use to deliver AEO/GEO as a managed service to their clients.

| Dimension | Positioning |
|---|---|
| **Category** | AI Visibility & Answer Engine Optimization Platform |
| **Primary Buyer** | Digital marketing agency (owner, head of SEO, head of content) |
| **Primary User** | SEO strategist or content manager inside the agency |
| **End Beneficiary** | The agency's clients (brands, SMBs, enterprises) |
| **Pricing Model** | Seat-based SaaS with per-client workspace tiers |
| **Differentiator** | Framework-first: not just data, but a step-by-step system |

### 3.3 Strategic Pillars

**Pillar 1 — Automation.** Every hour-intensive manual task in the current AEO/GEO workflow should be automatable. Question mining, content scoring, schema generation, citation monitoring, and report generation must all operate without human intervention once configured.

**Pillar 2 — Framework, not features.** The platform must guide users through a structured process — not present a set of disconnected tools. The UX must reflect the AEO/GEO methodology and teach it by doing.

**Pillar 3 — Client-ready outputs.** Everything the platform produces must be ready to hand to a client. White-label reports, exportable schema code, content briefs — outputs that create immediate agency value.

**Pillar 4 — Multi-platform coverage.** The platform must monitor and optimise for all major AI surfaces: Google AI Overviews, ChatGPT (Browse), Perplexity, Gemini, Bing Copilot, and Grok — not just Google.

---

## 4. Market Context

### 4.1 Market Size

- Global SEO services market: $122 billion (2024), growing at 17.6% CAGR
- Digital marketing agency market: $460 billion globally
- AI search optimization is an emergent sub-segment with no dominant player as of 2026
- Estimated addressable market for AEO/GEO tooling: $4–8 billion by 2028

### 4.2 Urgency Drivers

- Google AI Overviews are now shown in 16%+ of all searches
- Zero-click searches reached 69% in 2025
- AI referral traffic is growing ~1% MoM — compounding advantage for early adopters
- LLM visibility follows winner-takes-most dynamics — early agency adopters build client moats

### 4.3 Competitive Landscape

| Tool | Category | AEO/GEO Capability | Gap |
|---|---|---|---|
| Semrush | SEO platform | Limited — AI Overview tracking in beta | Not framework-based; no question auto-discovery |
| Ahrefs | SEO platform | Minimal | No AEO/GEO features as of 2026 |
| Moz | SEO platform | Minimal | Legacy architecture, slow to adapt |
| Profound | AI citation monitoring | Citation tracking only | No content workflow; no question discovery |
| Promptmonitor | AI brand monitoring | Brand mentions only | No optimization guidance |
| BrightEdge | Enterprise SEO | Some AI Overview tracking | Enterprise-only, expensive, not AEO-native |
| **AOE-App** | **AEO/GEO platform** | **Full stack** | **The gap to fill** |

---

## 5. Target Users & Personas

### Persona 1 — The Agency SEO Lead

**Name:** Jordan, Head of SEO, mid-sized digital agency (12 staff, 40 clients)

**Context:** Responsible for delivering organic results across a mixed client portfolio spanning e-commerce, SaaS, local services, and B2B. Has noticed a 15–25% drop in organic click-through rates over 18 months despite stable rankings.

**Jobs to be done:**
- Deliver a new "AI visibility" service to retain clients questioning SEO value
- Scale AEO/GEO work across 40 clients without hiring more staff
- Produce monthly reports that demonstrate AI presence to clients

**Pain points:**
- Current tools don't surface which questions to target for AI answers
- No visibility into whether client content is being cited by ChatGPT
- Can't afford 10+ hours per client per month of manual work

**What success looks like:** A complete AEO/GEO audit for a new client in under 2 hours; automated monthly monitoring reports ready to send.

---

### Persona 2 — The Content Strategist

**Name:** Priya, Senior Content Strategist, boutique content agency (6 staff, 15 clients)

**Context:** Builds content strategies and briefs for clients' content teams. Has good intuition about what to write but lacks data on which questions AI engines are actually answering about her clients.

**Jobs to be done:**
- Build content briefs that target AI answer selection, not just keyword ranking
- Identify content gaps where competitors are being cited but her clients are not
- Give writers clear, actionable guidance on answer-first structure

**Pain points:**
- No tool tells her the 40–60 most important questions to answer for a given topic cluster
- Content performance in AI is invisible without hours of manual testing
- Schema markup feels technical and outside her comfort zone

**What success looks like:** A content brief generated in minutes that includes the top questions, the ideal answer structure for each, and ready-to-use schema markup.

---

### Persona 3 — The Agency Owner / Account Director

**Name:** Marcus, Founder, performance marketing agency (20 staff)

**Context:** Runs client relationships and pitches new business. Needs to demonstrate value in an era when clients are questioning traditional SEO spend. Wants to offer "AI SEO" as a premium service tier.

**Jobs to be done:**
- Package AEO/GEO as a productised, billable service
- Have client-facing reports that clearly show AI visibility progress
- Justify premium pricing with differentiated methodology

**Pain points:**
- No data to show clients their "AI Share of Voice"
- Can't confidently pitch AI visibility services without robust tooling to back it up
- White-labelling generic reports doesn't reflect well on the agency brand

**What success looks like:** A white-label dashboard clients can log into; monthly AI visibility reports that make the agency look cutting-edge.

---

## 6. Goals & Success Metrics

### 6.1 Business Goals

| Goal | Target | Timeframe |
|---|---|---|
| Reach 500 paying agency seats | 500 active subscriptions | 12 months post-launch |
| Achieve monthly recurring revenue of $150K | $150,000 MRR | 18 months post-launch |
| Maintain gross margin above 70% | ≥70% gross margin | Ongoing |
| NPS above 50 | NPS ≥ 50 | 6 months post-launch |

### 6.2 Product Goals

| Goal | Metric | Target |
|---|---|---|
| Question discovery automation | Avg. time to generate 50-question map | < 3 minutes |
| Content audit automation | Avg. time for full AEO audit, per URL | < 30 seconds |
| Schema generation accuracy | Valid schema output rate (Rich Results Test pass) | > 98% |
| AI citation monitoring | Citation coverage across 5 platforms | ChatGPT, Perplexity, AI Overviews, Gemini, Copilot |
| Report generation | Time to generate white-label client report | < 60 seconds |

### 6.3 User Outcome Goals

- Agencies using AOE-App should be able to deliver AEO/GEO services to clients without needing specialist AEO knowledge on day one
- Clients of agencies using AOE-App should see measurable improvement in AI citation rates within 90 days of strategy implementation

---

## 7. Feature Inventory & Functional Requirements

---

### 7.1 Question Intelligence Engine

**Description:** The core automation module. Given a brand, domain, or topic cluster, the system automatically discovers, clusters, and prioritises the 40–60 most important questions the brand needs to answer to win AI visibility.

**Business rationale:** This is the most time-consuming manual step in current agency workflows. Automating it is the platform's primary value proposition.

#### Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| QIE-001 | Accept a domain URL or topic cluster as input and return a minimum of 40 questions ranked by AI-answer probability | Must Have |
| QIE-002 | Source questions from minimum 6 data sources: Google PAA (People Also Ask), Google Autocomplete, Google Search Console (via OAuth integration), Reddit threads, Quora, and YouTube comment clusters | Must Have |
| QIE-003 | Classify each question by intent type: Informational, Comparison, How-To, Definition, Transactional | Must Have |
| QIE-004 | Assign each question an "AI Answer Likelihood Score" (0–100) based on whether the query type typically triggers AI Overviews or generative responses | Must Have |
| QIE-005 | Cluster related questions into semantic topic groups automatically | Must Have |
| QIE-006 | Flag questions where competitor content is currently winning AI answers | Must Have |
| QIE-007 | Allow manual addition and editing of questions within a project | Must Have |
| QIE-008 | Export question sets to CSV and formatted content brief PDF | Must Have |
| QIE-009 | Track question sets over time — detect new questions entering the space, and questions becoming less relevant | Should Have |
| QIE-010 | Identify "quick win" questions where no quality answer currently exists in AI responses | Should Have |
| QIE-011 | Support question discovery in 10+ languages for international clients | Could Have |
| QIE-012 | Allow agency to build a custom question library that is reusable across clients in the same industry vertical | Could Have |

#### Technical Approach Notes

The Question Intelligence Engine will be built as a data pipeline:

1. **Input layer:** Domain URL or seed keywords → triggers multi-source scraping and API calls
2. **Extraction layer:** Scrape Google PAA trees (recursive — up to 3 levels deep); call Google Suggest API; pull Reddit via API; scrape Quora question pages
3. **Deduplication layer:** Semantic similarity embedding (e.g. sentence-transformers / OpenAI embeddings) to cluster near-duplicate questions
4. **Scoring layer:** Rule-based + ML model to predict AI-answer likelihood based on query type, word count, presence of interrogatives, and historical PAA data
5. **Output layer:** Ranked, clustered question map displayed in the UI and exportable

---

### 7.2 Content Analysis & Scoring

**Description:** For any URL, the system crawls, parses, and scores the page against the full AEO/GEO content checklist — producing an "AI Readiness Score" and a prioritised list of fixes.

**Business rationale:** Agencies need to know where client content currently stands before they can prioritise optimisation. Manual content audits are slow and subjective.

#### Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| CAE-001 | Accept a URL input and return a structured AEO/GEO audit report within 30 seconds | Must Have |
| CAE-002 | Score the page on an "AI Readiness Score" (0–100) composed of weighted sub-scores across: content structure, answer presence, schema markup, technical health, authority signals, and freshness | Must Have |
| CAE-003 | Detect whether each section of the page contains a direct answer within the first 60 words following a question-format heading | Must Have |
| CAE-004 | Identify all H1/H2/H3 headings and flag any not phrased as questions or direct statements | Must Have |
| CAE-005 | Detect presence and correctness of JSON-LD schema markup (FAQPage, HowTo, Article, Organization, Person) | Must Have |
| CAE-006 | Detect missing or thin FAQ sections and flag specific questions from the client's Question Map that are unanswered | Must Have |
| CAE-007 | Check content freshness: publication date, last-modified date, and whether statistics or data points appear to be older than 24 months | Must Have |
| CAE-008 | Detect author bio presence, author credential information, and links to author profiles | Must Have |
| CAE-009 | Check page load speed, mobile responsiveness indicator, and Core Web Vitals status (via PageSpeed Insights API) | Must Have |
| CAE-010 | Flag keyword stuffing patterns that negatively impact LLM selection probability | Should Have |
| CAE-011 | Identify the single most "extractable" passage on the page — the paragraph most likely to be selected as an AI answer verbatim | Should Have |
| CAE-012 | Run bulk audits across all URLs in a sitemap (up to 500 URLs per batch) | Must Have |
| CAE-013 | Track score changes over time with an audit history view | Must Have |
| CAE-014 | Compare client AI Readiness Score against a competitor benchmark | Should Have |
| CAE-015 | Generate a prioritised fix list ordered by estimated impact × implementation effort | Must Have |

#### AI Readiness Score Breakdown

| Dimension | Weight | Sub-factors |
|---|---|---|
| Answer-first structure | 25% | Direct answer within 60 words, question-format headings, FAQ presence |
| Schema markup | 20% | FAQPage, HowTo, Article, Organization present and valid |
| Authority signals | 20% | Author bio, credentials, internal citations, external links to reputable sources |
| Content freshness | 15% | Publication date, last update, data recency |
| Technical health | 10% | Page speed, mobile, crawlability, sitemap |
| Completeness | 10% | Covers all mapped questions in the topic cluster |

---

### 7.3 Schema Markup Generator

**Description:** Automatically generate valid, ready-to-deploy JSON-LD schema markup for any page — based on the content audit results and the page's actual content.

**Business rationale:** Schema markup is a critical AEO signal but technically complex for non-developers. Agencies need to generate it instantly and hand it to client dev teams without manual coding.

#### Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| SMG-001 | Generate FAQPage JSON-LD from detected or user-input Q&A pairs on a page | Must Have |
| SMG-002 | Generate HowTo JSON-LD from detected numbered step sequences on a page | Must Have |
| SMG-003 | Generate Article JSON-LD with detected author, publication date, and headline | Must Have |
| SMG-004 | Generate Organization JSON-LD with sameAs property linking to auto-detected social/directory profiles | Must Have |
| SMG-005 | Generate Person JSON-LD for detected authors | Must Have |
| SMG-006 | Allow manual editing of all generated schema fields in a user-friendly form interface (not raw JSON) | Must Have |
| SMG-007 | Validate all generated schema against schema.org spec and Google Rich Results Test criteria before display | Must Have |
| SMG-008 | Output schema in copy-ready JSON-LD format with implementation instructions | Must Have |
| SMG-009 | Generate WordPress/Shopify/Webflow specific implementation instructions alongside schema code | Should Have |
| SMG-010 | Detect and flag conflicting or duplicate schema if schema already exists on the page | Must Have |
| SMG-011 | Provide one-click export of all schema blocks for a project as a ZIP of .json files | Should Have |
| SMG-012 | Allow bulk schema generation across an entire site's FAQ pages from a crawl | Should Have |

---

### 7.4 AI Visibility Monitor

**Description:** Continuously monitor whether a brand is being cited or recommended across the major AI platforms — ChatGPT (Browse), Perplexity, Google AI Overviews, Gemini, and Bing Copilot — by running a defined set of tracked prompts on a scheduled basis.

**Business rationale:** Agencies currently have no systematic way to track AI citations. This module transforms an invisible brand signal into a measurable, reportable metric.

#### Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| AVM-001 | Allow the user to define a "Prompt Set" — a list of 10–100 queries relevant to their client's domain | Must Have |
| AVM-002 | Run each prompt against minimum 3 AI platforms on a weekly scheduled basis (with daily option on higher tiers) | Must Have |
| AVM-003 | Detect whether the client's brand name is mentioned in the AI response | Must Have |
| AVM-004 | Detect whether the client's domain URL is cited as a source | Must Have |
| AVM-005 | Detect whether competitor brands appear in responses where the client does not | Must Have |
| AVM-006 | Record and store the full AI response text for audit/review purposes | Must Have |
| AVM-007 | Calculate "AI Share of Voice" — the percentage of relevant queries where the client brand appears | Must Have |
| AVM-008 | Track AI Share of Voice over time with trend charts | Must Have |
| AVM-009 | Generate alerts when AI Share of Voice drops by more than 10% week-over-week | Must Have |
| AVM-010 | Classify the sentiment of the AI response when the brand is mentioned (positive / neutral / negative) | Should Have |
| AVM-011 | Detect brand misinformation — cases where the AI response contains incorrect facts about the client | Should Have |
| AVM-012 | Allow prompt set to be auto-generated from the client's Question Intelligence Map | Must Have |
| AVM-013 | Show which specific content pages are being cited as sources and their citation frequency | Should Have |
| AVM-014 | Compare AI Share of Voice across up to 5 competitor domains | Should Have |
| AVM-015 | Support monitoring across: ChatGPT (GPT-4o Browse), Perplexity, Google AI Overviews, Gemini, Bing Copilot, Grok | Must Have (min. 3 at MVP) |

#### Technical Approach Notes

The AI Visibility Monitor is the most architecturally complex module. Key considerations:

- **ChatGPT and Gemini** do not offer official APIs for browse/search mode. The platform will use a combination of: official APIs where available (Perplexity API, Google AI Overview API if accessible), headless browser automation for others, and provider partnerships where feasible
- **Rate limiting** must be handled gracefully — monitoring jobs should run as async background tasks with exponential backoff
- **Response storage** must be carefully designed for privacy compliance — full AI response text is stored per-query per-run
- **Cost management**: LLM API calls at scale are expensive. Tiered pricing should reflect actual per-prompt monitoring costs

---

### 7.5 GEO Authority Builder

**Description:** An action plan module that identifies specific off-site authority opportunities — review platforms, community mentions, PR targets, entity profiles — and guides the agency through building the ecosystem presence that LLMs use as trust signals.

**Business rationale:** GEO requires off-site actions as much as on-site content changes. Agencies need a prioritised action plan, not just a list of best practices.

#### Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| GAB-001 | Scan the web for existing brand mentions across Reddit, Quora, G2, Trustpilot, Capterra, and industry directories — and report gaps vs. competitors | Must Have |
| GAB-002 | Check whether the client has a Wikipedia page and assess its accuracy and completeness | Should Have |
| GAB-003 | Detect consistency of brand information (name, address, description) across all found profiles | Must Have |
| GAB-004 | Check for sameAs profile links in the client's Organization schema | Must Have |
| GAB-005 | Generate a prioritised "Authority Action Plan" — a ranked list of off-site opportunities sorted by estimated GEO impact | Must Have |
| GAB-006 | Track which action plan items have been completed over time | Should Have |
| GAB-007 | Identify which platform-specific citations (Reddit, G2, etc.) are appearing in competitor AI responses | Should Have |
| GAB-008 | Suggest specific subreddits and Quora topics where the client should build authentic presence | Could Have |

---

### 7.6 Content Brief Generator

**Description:** Generate structured, AI-optimised content briefs that writers can use to create or rewrite content to maximise AEO/GEO selection probability.

**Business rationale:** Agencies frequently need to brief freelancers or in-house writers. The content brief is the primary handoff document and must encode AEO/GEO requirements without requiring the writer to understand the underlying strategy.

#### Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| CBG-001 | Generate a full content brief for any topic/question cluster, including: target questions, ideal answer structure, recommended word count per section, schema type to include, and authority signals to add | Must Have |
| CBG-002 | Include an "Answer Block Template" — a fill-in-the-blanks structure showing exactly where the direct answer should appear relative to the heading | Must Have |
| CBG-003 | Include a "Do/Don't" list of content style rules specific to the target AI platform (e.g. Perplexity prefers cited statistics; ChatGPT Browse prefers structured bullet formats) | Should Have |
| CBG-004 | Allow agency to add brand-specific guidelines to be appended to every brief | Must Have |
| CBG-005 | Export briefs as PDF and Google Docs compatible format | Must Have |
| CBG-006 | Include a content quality checklist that writers complete before submission | Should Have |
| CBG-007 | Generate a "Rewrite Brief" for existing pages — with specific line-by-line recommendations | Should Have |

---

### 7.7 Reporting & Client Dashboard

**Description:** White-label reporting module that produces client-facing monthly reports and provides a branded dashboard clients can log in to directly.

**Business rationale:** Agencies sell their AEO/GEO work to clients. Without clear, visual proof of progress, clients will not renew. This module turns platform data into agency revenue.

#### Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| RPT-001 | Generate a monthly AI Visibility Report per client, including: AI Share of Voice trend, citation count by platform, AI Readiness Score change, and actions taken | Must Have |
| RPT-002 | White-label all reports with agency logo, brand colours, and custom domain | Must Have |
| RPT-003 | Allow agency to add commentary sections and custom slides to reports before sharing | Must Have |
| RPT-004 | Provide a client-facing read-only dashboard showing their AI visibility metrics in real time | Should Have |
| RPT-005 | Send automated monthly report emails to clients from the agency's email address (via SendGrid or Mailgun integration) | Should Have |
| RPT-006 | Include competitive AI Share of Voice comparison (vs. up to 3 competitors) in reports | Should Have |
| RPT-007 | Export all reports as PDF and PowerPoint | Must Have |
| RPT-008 | Provide an embeddable widget showing AI visibility score that can be placed on the agency's client portal | Could Have |

---

### 7.8 Workspace, Workflow & Collaboration

**Description:** The project management layer that organises work across multiple client workspaces and team members.

#### Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| WRK-001 | Multi-tenant architecture: each agency gets a workspace; each client gets a sub-workspace | Must Have |
| WRK-002 | Role-based access control: Owner, Manager, Analyst, Client (read-only) roles | Must Have |
| WRK-003 | Project-level to-do list for AEO/GEO implementation tasks with assignee and due date | Should Have |
| WRK-004 | Activity log per client project (what changed, when, by whom) | Must Have |
| WRK-005 | In-app notification system for monitoring alerts, score changes, and task deadlines | Should Have |
| WRK-006 | Client onboarding wizard that walks through setup: connect domain, generate question map, run first audit | Must Have |
| WRK-007 | Bulk client import from CSV for agencies migrating from other tools | Should Have |

---

## 8. System Architecture Overview

The following describes the high-level technical architecture. This section is intended as a starting point for engineering design; a separate Technical Architecture Document (TAD) should be produced before development begins.

### 8.1 High-Level Components

```
┌─────────────────────────────────────────────────────────────┐
│                      AOE-App Platform                        │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   Web App     │  │  API Layer   │  │  Background Jobs  │  │
│  │  (Next.js)    │  │  (FastAPI)   │  │  (Celery/Redis)   │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                   Core Services                        │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌────────────┐  │  │
│  │  │  Question     │  │  Content     │  │  AI Vision │  │  │
│  │  │  Intelligence │  │  Analysis    │  │  Monitor   │  │  │
│  │  └──────────────┘  └──────────────┘  └────────────┘  │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌────────────┐  │  │
│  │  │  Schema       │  │  GEO Auth    │  │  Report    │  │  │
│  │  │  Generator    │  │  Builder     │  │  Engine    │  │  │
│  │  └──────────────┘  └──────────────┘  └────────────┘  │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                   Data Layer                           │  │
│  │  PostgreSQL (primary)  │  Redis (cache/queue)          │  │
│  │  Pinecone/pgvector (embeddings)  │  S3 (assets/reports) │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
           │                    │                   │
    External APIs         Web Crawlers        AI Platforms
    (GSC, PageSpeed,      (Scrapy/            (OpenAI, Gemini,
     Reddit, etc.)         Playwright)         Perplexity API)
```

### 8.2 Core Technical Decisions

| Layer | Recommended Stack | Rationale |
|---|---|---|
| Frontend | Next.js 14 (App Router) | Server components, strong ecosystem, easy SEO |
| API Layer | FastAPI (Python) | Native Python ML/NLP library support; high performance |
| Background Jobs | Celery + Redis | Reliable async task queue; supports retry/scheduling |
| Database | PostgreSQL + pgvector | Relational + vector embedding support in single DB |
| AI/NLP | OpenAI API (GPT-4o) + sentence-transformers | Question clustering, content scoring, response analysis |
| Web Crawling | Playwright (headless Chromium) | Dynamic JS sites; handles modern SPAs |
| Hosting | AWS (ECS + RDS + ElastiCache) | Scalable; supports multi-tenant isolation |
| Auth | Clerk or Auth0 | SSO, multi-tenant, roles out of the box |

---

## 9. Technical Requirements

### 9.1 Question Intelligence Engine

- Must support recursive PAA scraping up to 3 levels deep (Google PAA trees branch: one seed → 4 questions → 4 × 4 = 16 second-level → etc.)
- Embedding model must cluster semantically similar questions with >90% precision (human-evaluated benchmark test)
- AI Answer Likelihood Score model must be validated against a manually labelled test set of 1,000 queries before production deployment
- Full question map generation (50 questions, 6 sources) must complete within 3 minutes under standard load

### 9.2 Content Analysis Engine

- Page crawl must handle JavaScript-rendered content (SPA-compatible crawler)
- Answer detection algorithm must achieve >85% precision on a labelled test set of 500 pages
- Schema validation must use the official schema.org JSON-LD validator endpoint or equivalent
- Bulk audit of 500 URLs must complete within 15 minutes using parallelised crawl workers

### 9.3 AI Visibility Monitor

- Each AI platform query must be retried up to 3 times with exponential backoff on timeout or rate-limit errors
- Response storage: AI response text must be stored encrypted at rest (AES-256) due to potential PII in generated responses
- Citation detection must use named entity recognition (NER) and fuzzy matching — not just exact string match — to handle brand name variations
- Monitor scheduler must support weekly (default), daily (higher tiers), and manual on-demand runs

### 9.4 Schema Generator

- All generated schema must pass Google's Rich Results Test API validation programmatically before being shown to the user
- Schema generation must handle edge cases: pages with multiple authors, pages with mixed content types, pages with conflicting existing schema

### 9.5 Multi-tenancy

- All client data must be fully isolated at the database row level using a `workspace_id` tenant key on all relevant tables
- Workspace data must not be accessible across agency accounts under any circumstances
- Row-level security must be enforced at the database layer, not only the application layer

---

## 10. Data Requirements

### 10.1 Data Sources

| Source | Usage | Access Method | Rate Limit Considerations |
|---|---|---|---|
| Google Search (PAA) | Question discovery | Playwright scraping | Must rotate IPs; respect robots.txt; human-like delays |
| Google Autocomplete | Question expansion | Public API endpoint | Low risk; cacheable |
| Google Search Console | Client keyword data | OAuth 2.0 API | Per-account quota; client must authorize |
| Google PageSpeed Insights | Technical scoring | REST API | 25,000 queries/day free tier |
| Reddit API | Community questions | OAuth API (v2) | 100 queries/minute per OAuth token |
| Quora | Question data | Playwright scraping | Respect ToS; use sparingly |
| schema.org | Schema validation | JSON-LD context files | No rate limits; static |
| OpenAI API | Embeddings + scoring | REST API | Token-based cost; must be metered |
| Perplexity API | AI monitoring | REST API | Per-request pricing; monitor costs |
| Google AI (Gemini) | AI monitoring | Gemini API | Per-request pricing |
| Bing/Copilot | AI monitoring | Playwright or Azure API | TBD per access method |
| G2 / Capterra | Authority scanning | Playwright scraping | Respectful; low frequency |

### 10.2 Data Retention Policy

| Data Type | Retention Period | Justification |
|---|---|---|
| Question maps | Indefinite (while client workspace active) | Historical comparison |
| Content audit history | 24 months rolling | Trend analysis |
| AI monitoring responses (full text) | 12 months rolling | Audit trail; storage cost |
| Client workspace data | 30 days post-subscription cancellation | Recovery window |
| Analytics/usage data | 36 months | Product improvement |

### 10.3 Data Privacy Considerations

- AI monitoring responses may contain user-generated content scraped from third-party platforms — must review storage against GDPR and CCPA requirements
- Google Search Console integration requires explicit OAuth consent; client tokens must be stored encrypted
- No personally identifiable information (PII) from the brand's end-customers should be collected or stored
- Platform must comply with GDPR (EU/UK), CCPA (California), and Australian Privacy Act requirements given the founding team's location

---

## 11. Integration Requirements

### 11.1 Required Integrations (MVP)

| Integration | Purpose | Auth Type |
|---|---|---|
| Google Search Console | Import client keyword and click data | OAuth 2.0 |
| Google PageSpeed Insights API | Technical scoring sub-component | API Key |
| OpenAI API (GPT-4o) | Embeddings, content scoring, question clustering | API Key |
| Perplexity API | AI visibility monitoring | API Key |
| Google Gemini API | AI visibility monitoring | API Key |

### 11.2 Planned Integrations (Post-MVP)

| Integration | Purpose | Priority |
|---|---|---|
| Google Analytics 4 | Import AI referral traffic data for reporting | High |
| Semrush API | Import existing keyword rank data | Medium |
| Ahrefs API | Import backlink authority data | Medium |
| HubSpot / Salesforce | Push AI visibility alerts to CRM | Low |
| Slack | Alert notifications for monitoring changes | High |
| Zapier | General-purpose automation connector | Medium |
| WordPress Plugin | In-CMS schema deployment workflow | High |
| Shopify App | Schema deployment for e-commerce clients | Medium |

### 11.3 Export Requirements

- All data tables must be exportable to CSV
- All reports must be exportable to PDF (using headless Chromium PDF generation)
- Reports must be exportable to PowerPoint (PPTX) for slide deck presentations
- Schema markup must be exportable as raw JSON-LD code snippets with copy functionality
- Content briefs must be exportable as formatted PDF and plain Markdown

---

## 12. Non-Functional Requirements

### 12.1 Performance

| Requirement | Target |
|---|---|
| Page load time (web app) | < 1.5 seconds (LCP) |
| API response time (p95) | < 500ms for UI requests |
| Question map generation | < 3 minutes end-to-end |
| Content audit (single URL) | < 30 seconds |
| Report generation | < 60 seconds |
| Concurrent active users supported at launch | 500 simultaneous |

### 12.2 Availability

- Platform availability SLA: 99.5% uptime (allows ~44 hours downtime/year)
- Background monitoring jobs must have independent uptime guarantee — AI monitoring must not be blocked by frontend outages
- Planned maintenance windows must be communicated 48 hours in advance

### 12.3 Security

- All data in transit: TLS 1.3 minimum
- All data at rest: AES-256 encryption
- Authentication: MFA enforced for agency owner accounts
- API keys (for external integrations) must be stored encrypted and never exposed in UI
- Regular dependency vulnerability scanning (e.g. Snyk) in the CI/CD pipeline
- SOC 2 Type II compliance targeted within 18 months of launch

### 12.4 Scalability

- Architecture must support horizontal scaling of background workers independently from the web layer
- Database design must support 10,000+ client workspaces within a single instance without query performance degradation
- AI monitoring queue must support burst scheduling without data loss (Redis-based queue with persistence)

### 12.5 Accessibility

- Web app must meet WCAG 2.1 Level AA compliance
- All data tables and charts must be accessible via keyboard navigation
- Reports must be screen-reader compatible (PDF accessibility tagging)

---

## 13. User Stories

The following user stories represent the highest-priority user workflows. Each story follows the format: "As a [persona], I want to [action] so that [outcome]."

### Onboarding & Setup

> As a **agency SEO lead**, I want to connect a new client's Google Search Console account and have the platform automatically generate a starting question map, so that I can begin the AEO audit within the first session without manual data entry.

> As an **agency owner**, I want to add my agency logo and brand colours to the platform's reporting module, so that every client report appears to come from my agency rather than a third-party tool.

### Question Discovery

> As a **content strategist**, I want to enter a topic cluster (e.g. "project management software") and receive a ranked list of 50 questions automatically sourced from PAA, Reddit, and Autocomplete, so that I can build a content brief without spending 3 hours on manual research.

> As an **SEO lead**, I want each question in the map to show its AI Answer Likelihood Score and flag whether a competitor currently owns the answer, so that I can prioritise quick-win opportunities first.

### Content Auditing

> As an **SEO lead**, I want to run a bulk audit of all 120 pages on a client's blog and see which ones have the lowest AI Readiness Score, so that I can create a prioritised optimisation backlog.

> As a **content strategist**, I want to see the exact sentence on a client's page that an AI is most likely to extract as an answer, so that I can review whether it accurately represents the brand.

### Schema Markup

> As a **content strategist**, I want to click "Generate Schema" on any audited page and receive valid JSON-LD markup that I can copy and paste into a Jira ticket for the client's developer, without writing any code myself.

> As an **SEO lead**, I want the platform to alert me if schema I previously generated is now missing or broken on the client's live page, so that I can re-deploy it immediately.

### AI Monitoring

> As an **agency owner**, I want to see a graph of my client's AI Share of Voice across ChatGPT, Perplexity, and Google AI Overviews over the last 6 months, so that I can demonstrate the impact of our AEO strategy to the client.

> As an **SEO lead**, I want to receive a Slack notification whenever my client stops appearing in AI answers for one of their top 10 monitored queries, so that I can investigate and act quickly.

### Reporting

> As an **agency owner**, I want to generate a white-label monthly AI visibility report for a client in under 2 minutes, so that I can send it to the client alongside my regular SEO report without it adding significant time to my workflow.

---

## 14. MVP Definition

The MVP must validate the core value proposition — automated question discovery, content auditing, and AI citation monitoring — with a small beta cohort of 20–30 agencies before public launch.

### MVP Scope (Target: 4 months from project start)

| Feature | Included in MVP | Notes |
|---|---|---|
| Question Intelligence Engine (QIE-001 to QIE-008) | Yes | PAA + Autocomplete + Reddit. Quora deferred. |
| Content Analysis & Scoring (CAE-001 to CAE-009, CAE-012, CAE-015) | Yes | Single URL and bulk up to 100 URLs |
| Schema Generator (SMG-001 to SMG-008, SMG-010) | Yes | FAQ, HowTo, Article, Organization schemas |
| AI Visibility Monitor — 3 platforms (AVM-001 to AVM-009, AVM-012) | Yes | ChatGPT, Perplexity, Google AI Overviews |
| GEO Authority Builder | No | Deferred to Phase 2 |
| Content Brief Generator (CBG-001, CBG-002, CBG-004, CBG-005) | Partial | Basic brief without platform-specific rules |
| Reporting — PDF export (RPT-001, RPT-002, RPT-007) | Yes | White-label PDF report |
| Client-facing dashboard | No | Deferred to Phase 2 |
| Multi-workspace (WRK-001 to WRK-004) | Yes | Required for agency use from day one |
| Google Search Console integration | Yes | Core data source |

### MVP Success Criteria

The MVP is considered successful if, after a 60-day beta with 20 agencies:
- 80%+ of beta users generate at least one question map per client per week
- 70%+ of beta users run at least one content audit per client per week
- Net Promoter Score (NPS) ≥ 40 from beta cohort
- Zero critical data privacy incidents
- At least 10 beta users confirm willingness to pay at target pricing

---

## 15. Product Roadmap

### Phase 1 — MVP (Months 1–4)

**Goal:** Prove core value proposition with beta cohort

- Question Intelligence Engine (PAA + Autocomplete + Reddit + Google Suggest)
- Content Analysis & Scoring with AI Readiness Score
- Schema Generator (FAQ, HowTo, Article, Organization)
- AI Visibility Monitor (ChatGPT, Perplexity, Google AI Overviews)
- White-label PDF reports
- Multi-tenant workspace architecture
- Google Search Console OAuth integration
- Beta onboarding with manual assisted setup

---

### Phase 2 — Public Launch (Months 5–8)

**Goal:** GA launch; first 100 paying agency seats

- GEO Authority Builder (off-site scan + action plan)
- Client-facing read-only dashboard
- Gemini + Bing Copilot monitoring added
- Content Brief Generator (full version)
- Bulk schema generation across sitemaps
- Slack and email alert integrations
- WordPress plugin for schema deployment
- GA4 integration for AI referral traffic reporting
- Competitor AI Share of Voice comparisons

---

### Phase 3 — Scale & Differentiate (Months 9–16)

**Goal:** Reach 500 agency seats; establish market leadership

- Multi-language support (10 languages)
- AI Readiness Score benchmarking by industry vertical
- Predictive modeling: "If you fix these 3 pages, estimated AI citation improvement: +18%"
- Shopify and Webflow native integrations
- API access tier (agencies building custom workflows)
- SOC 2 Type II compliance audit
- Enterprise tier with custom SLAs and dedicated onboarding
- Community and education layer (AEO/GEO certification for agency teams)

---

### Phase 4 — Platform & Ecosystem (Months 17–24)

**Goal:** Establish AOE-App as the standard for AI visibility tooling

- Open data program — aggregate anonymised AI Share of Voice benchmarks by industry (published as quarterly reports)
- Partner agency directory (agencies verified as AOE-App-certified)
- White-label platform offering (agencies resell AOE-App under their own brand)
- Advanced AI citation analysis: which specific content passages are being extracted
- Predictive content performance scoring pre-publication

---

## 16. Risk Register

| ID | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R-001 | AI platforms change their access/API terms, blocking monitoring capability | High | High | Build modular platform adaptors; monitor ToS actively; maintain multiple access paths per platform |
| R-002 | Google changes PAA structure, breaking question discovery pipeline | Medium | High | Implement multiple fallback sources; invest in resilient parsing |
| R-003 | OpenAI API costs escalate beyond projections at scale | Medium | High | Implement aggressive caching of embeddings; evaluate open-source embedding alternatives (sentence-transformers) |
| R-004 | Established SEO tools (Semrush, Ahrefs) launch competing AEO features | High | Medium | Move faster; build deeper framework; community and education moat |
| R-005 | Web scraping activities (PAA, Quora) violate platform ToS | Medium | High | Legal review before production deployment; consider data licensing agreements; build user-agent transparency |
| R-006 | LLM answer quality and citation behaviour changes materially | Medium | Medium | Monitor platform behaviour monthly; adapt scoring models accordingly |
| R-007 | Privacy regulatory action against storage of AI-generated response text | Low | High | GDPR/CCPA compliance from day one; consult data privacy solicitor pre-launch |
| R-008 | Low conversion from free trial due to high setup complexity | Medium | High | Invest heavily in onboarding wizard and first-run experience; measure time-to-value in beta |
| R-009 | AI search itself becomes irrelevant (contrarian risk) | Low | High | Monitor trend data quarterly; pivot strategy if AI search adoption reverses |

---

## 17. Assumptions & Constraints

### Assumptions

- Digital marketing agencies will pay a premium for AI visibility tooling as a category, consistent with patterns seen in the early SEO tool market (2005–2012)
- The major AI platforms (ChatGPT, Perplexity, Gemini) will continue to increase their share of information-seeking queries through 2026–2028
- Google AI Overviews will remain a significant share of SERP real estate and not be pulled back materially
- The founding team has sufficient AI and software engineering capability to build the MVP internally without external development hires in Phase 1
- API access costs (OpenAI, Gemini, Perplexity) will remain within the $0.05–$0.20 per monitored query range, making per-client monitoring economically viable at target pricing

### Constraints

- **Budget:** MVP must be buildable within a solo or 2-person founding team working at full capacity for 4 months
- **Compliance:** All web scraping must respect robots.txt and rate limits; legal review required before deployment
- **Platform dependency:** Monitoring accuracy is constrained by what AI platforms make accessible; where headless browser access is required, platform policy changes can break functionality with limited notice
- **Data freshness:** PAA scraping does not guarantee real-time freshness — question maps will reflect a snapshot at time of generation; this must be clearly communicated to users
- **AI monitoring latency:** Weekly monitoring cadence at MVP tier is driven by cost constraints; daily monitoring requires a higher-cost API consumption model

---

## 18. Appendix

### Appendix A — Glossary

| Term | Definition |
|---|---|
| AEO | Answer Engine Optimization — optimising content to be selected as the direct answer by AI-powered search and assistant platforms |
| GEO | Generative Engine Optimization — optimising brand presence and content so that large language models cite or recommend the brand in generated responses |
| AI Share of Voice | The percentage of a defined set of monitored queries in which a brand's name or domain appears in an AI-generated response |
| PAA | People Also Ask — Google's dynamic question box showing related questions for a search query |
| RAG | Retrieval-Augmented Generation — an AI architecture where an LLM retrieves relevant web content before generating a response |
| E-E-A-T | Experience, Expertise, Authoritativeness, Trustworthiness — Google's quality evaluation framework |
| JSON-LD | JavaScript Object Notation for Linked Data — the recommended format for schema.org structured data markup |
| AI Readiness Score | AOE-App's proprietary composite score (0–100) measuring how well a content page is optimised for AI answer selection |
| Question Map | The output of the Question Intelligence Engine — a ranked, clustered set of 40–60 questions a brand should answer to win AI visibility |
| Zero-click search | A search that is answered directly in the SERP without the user clicking through to a website |

### Appendix B — AEO/GEO Methodology Summary

The AOE-App platform is built on a six-stage methodology:

1. **Discover** — Mine the 40–60 questions that define a brand's AI visibility landscape
2. **Audit** — Score all existing content against AEO/GEO best practices
3. **Optimise** — Generate schema markup and content briefs to fix gaps
4. **Build** — Develop off-site authority through structured GEO actions
5. **Monitor** — Track AI citation rates across platforms over time
6. **Report** — Prove impact to clients with transparent, white-label reporting

### Appendix C — Pricing Framework (Draft)

| Tier | Price/month | Clients | Monitoring | Question Maps |
|---|---|---|---|---|
| Starter | $149 | Up to 5 clients | Weekly, 3 platforms | 5/month |
| Growth | $399 | Up to 20 clients | Weekly, 5 platforms | 25/month |
| Agency | $899 | Up to 60 clients | Daily, 6 platforms | Unlimited |
| Enterprise | Custom | Unlimited | Custom | Unlimited |

All tiers include: white-label reports, full schema generator, content audit, multi-user seats (up to 3 on Starter, unlimited on Agency+).

### Appendix D — Key References

- Princeton GEO Research Paper — Pradeep Garigipati et al. (2023), "Generative Engine Optimization"
- Conductor AEO/GEO Benchmarks Report (2025) — 3.3 billion sessions across 13,770 domains
- Google Quality Evaluator Guidelines — E-E-A-T framework documentation
- schema.org — Official structured data vocabulary reference
- Semrush Zero-Click Study (2025) — 69% zero-click rate finding
- SparkToro — AI referral traffic analysis, 4.4× conversion premium finding

---

*End of Document — AOE-App Business Requirements Document v1.0*

*This document is confidential. Do not distribute without the express permission of the document owner.*
