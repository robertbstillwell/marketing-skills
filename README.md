# Marketing Skills Collection

A curated collection of marketing and growth skills for AI coding agents. Each skill is a self-contained directory with a `SKILL.md` file that teaches an AI agent how to perform a specific marketing task.

Designed for **Claude Code** and **OpenClaw**, but compatible with any agent framework that reads `SKILL.md` files.

---

## Table of Contents

- [Core Skills](#core-skills)
- [Third-Party Skill Packs](#third-party-skill-packs)
- [Directory Structure](#directory-structure)
- [Usage](#usage)
- [Credits](#credits)

---

## Core Skills

### Content & Copy

| Skill | Description |
|-------|-------------|
| **copywriting** | Write or rewrite marketing copy for homepages, landing pages, pricing pages, and more with a conversion focus |
| **copy-editing** | Edit and improve existing marketing copy through seven focused editing sweeps |
| **content-strategy** | Plan content strategy and decide what topics to cover for searchable and shareable content |
| **content-repurposing** | Repurpose and atomize content across platforms using the content pyramid methodology |
| **write-landing** | Create high-converting landing page copy using conversion copywriting frameworks |
| **social-content** | Create and optimize social media content for LinkedIn, Twitter/X, Instagram, TikTok, and Facebook |
| **email-sequence** | Create and optimize email sequences, drip campaigns, and lifecycle email programs |

### SEO & Search

| Skill | Description |
|-------|-------------|
| **seo-audit** | Audit and diagnose SEO issues across technical SEO, on-page SEO, and content quality |
| **keyword-research** | Perform keyword research using SemRush API to find and organize keywords into strategies |
| **programmatic-seo** | Create SEO-optimized pages at scale using templates and data |
| **schema-markup** | Add, fix, or optimize schema markup and structured data (JSON-LD) for rich snippets |
| **competitor-alternatives** | Create competitor comparison and alternative pages for SEO and sales enablement |

### Conversion Rate Optimization (CRO)

| Skill | Description |
|-------|-------------|
| **page-cro** | Analyze marketing pages and recommend improvements via the CRO Analysis Framework |
| **form-cro** | Optimize lead capture, contact, and checkout forms to maximize completion rates |
| **onboarding-cro** | Optimize post-signup onboarding, user activation, and time-to-value |
| **signup-flow-cro** | Optimize signup and registration flows to reduce friction |
| **paywall-upgrade-cro** | Optimize in-app paywalls, upgrade screens, and feature gates for freemium conversion |
| **popup-cro** | Create or optimize popups, modals, and overlays without annoying users |
| **ab-test-setup** | Plan and design A/B tests with statistical rigor and hypothesis-driven testing |

### Strategy & Growth

| Skill | Description |
|-------|-------------|
| **marketing-ideas** | Generate strategies from a library of 139 proven marketing approaches |
| **marketing-psychology** | Apply 70+ psychological frameworks and behavioral science to marketing decisions |
| **launch-strategy** | Plan product launches and release strategies using the ORB framework |
| **pricing-strategy** | Help with pricing, packaging, and monetization strategy for SaaS products |
| **referral-program** | Create and optimize referral programs and word-of-mouth growth strategies |
| **free-tool-strategy** | Plan and build free tools (calculators, generators) for lead gen and brand awareness |
| **lead-magnet** | Create lead magnets and gated content to capture email subscribers |
| **icp-builder** | Define ideal customer profiles and buyer personas with B2B/B2C frameworks |

### Infrastructure

| Skill | Description |
|-------|-------------|
| **analytics-tracking** | Set up and audit analytics tracking across GA4, UTM parameters, and tag managers |
| **paid-ads** | Create and optimize paid ad campaigns on Google Ads, Meta, LinkedIn, and Twitter/X |
| **product-marketing-context** | Create and maintain product marketing context documents for other skills to reference |
| **orchestrator** | Route marketing requests to the right skill and manage multi-skill workflows |

---

## Third-Party Skill Packs

### alirezarezvani

A comprehensive **Claude Skills Library** with 53+ production-ready skills across 8 domains. Included here for its marketing-relevant skills, though it also covers engineering, product, finance, and more.

**Domains included:** marketing (6 skills), engineering (18), product (5), C-level advisory (2), project management (6), RA/QM compliance (12), business growth (3), finance (1) -- plus standards, templates, and documentation.

### openclaudia

An open-source marketing skills library with **55+ marketing-specific skills** covering SEO, content writing, email marketing, social media, paid advertising, analytics, growth strategy, and integrations (HubSpot, Slack, Discord, Telegram).

### rankinpublic-submit

Programmatic SaaS & web product directory submission skill ([`sonnet35/rankinpublic-agents`](https://github.com/sonnet35/rankinpublic-agents)) for [RankInPublic](https://rankinpublic.xyz) (DR 55) via keyless JSON API (`POST /api/agent/submit`, `/llms.txt`).

---

## Directory Structure

```
marketing-skills/
├── ab-test-setup/
├── alirezarezvani/          # Third-party: multi-domain skill pack
├── analytics-tracking/
├── competitor-alternatives/
├── content-repurposing/
├── content-strategy/
├── copy-editing/
├── copywriting/
├── email-sequence/
├── form-cro/
├── free-tool-strategy/
├── icp-builder/
├── keyword-research/
├── launch-strategy/
├── lead-magnet/
├── marketing-ideas/
├── marketing-psychology/
├── onboarding-cro/
├── openclaudia/             # Third-party: marketing skill pack
├── orchestrator/
├── page-cro/
├── paid-ads/
├── paywall-upgrade-cro/
├── popup-cro/
├── pricing-strategy/
├── product-marketing-context/
├── programmatic-seo/
├── referral-program/
├── schema-markup/
├── seo-audit/
├── signup-flow-cro/
├── social-content/
└── write-landing/
```

---

## Usage

Each skill directory contains a `SKILL.md` that an AI agent reads to understand how to perform the task. Point your agent at the relevant skill directory or install through your agent's skill system.

**Claude Code / OpenClaw:**
```bash
# Install a skill
openclaw skill install marketing-skills/copywriting

# Or reference the whole collection
openclaw skill install marketing-skills
```

**Other agents:** Copy the `SKILL.md` file from any skill directory into your agent's context or prompt.

---

## Credits

- **Core skills** maintained in this repository
- **[alirezarezvani](https://github.com/alirezarezvani)** -- Claude Skills Library included as a third-party skill pack for convenience
- **[openclaudia](https://github.com/openclaudia)** -- Open-source marketing skills library included as a third-party skill pack for convenience

---

## License

Individual skill packs may have their own licenses. Check each directory for details.
