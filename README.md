# Business Skills Library

**69 operational skills** covering every function of running a business — sales, marketing, SEO, paid ads, analytics, social, content, video, email, customer success, ops, product, hiring, and PR. Each skill is a self-contained playbook in the [Agent Skills](https://docs.claude.com) format: an AI agent (or a human) can open any `SKILL.md` and execute the job end-to-end — inputs to gather, step-by-step process, fill-in templates, output format, and a quality checklist.

- **[AGENTS.md](AGENTS.md)** — how AI agents should discover, invoke, and *chain* these skills into engines (start here if you are an agent)
- **[MINDMAP.md](MINDMAP.md)** — the whole library on one map

## Using the skills

**Claude Code** — skills are already wired into `.claude/skills/` (symlinks), so any session in this repo can auto-invoke them via the Skill tool. To make them available in *every* project, run `./install.sh` (symlinks into `~/.claude/skills/`).

**Any other agent** — read the target `<skill>/SKILL.md` into context and follow it. Discovery: parse the `description:` frontmatter of `*/SKILL.md` and match the user's ask against its trigger phrases. See [AGENTS.md](AGENTS.md).

## The skills

### 🤝 Sales

| Skill | What it does |
|---|---|
| [`cold-email-outreach`](cold-email-outreach/SKILL.md) | Plans and writes complete cold email campaigns: prospect targeting, personalization strategy, 3-6 step sequences with send timing, subject lines, reply handling, and deliverability guardrails. |
| [`linkedin-outreach`](linkedin-outreach/SKILL.md) | Builds LinkedIn prospecting and social-selling systems: seller profile optimization, connection request notes, non-spammy DM sequences, InMail and voice-note variants, content-assisted warm-up, and daily activity plans that respect LinkedIn limits. |
| [`sales-call-scripts`](sales-call-scripts/SKILL.md) | Writes word-for-word sales call scripts and talk tracks for discovery, demo, and closing calls — agenda openers, SPIN and gap-selling question flows, demo storytelling tied to discovered pain, trial closes, next-step locks, mid-call objection pivots, and voicemail scripts. |
| [`lead-qualification`](lead-qualification/SKILL.md) | Builds complete lead qualification systems: ideal customer profile (ICP) definitions, demographic and behavioral lead scoring models with point values and thresholds, qualification frameworks (BANT, MEDDPICC, CHAMP) with ready-to-ask question banks, plus disqualification criteria and lead routing rules with SLAs. |
| [`sales-proposals`](sales-proposals/SKILL.md) | Structures and writes sales proposals, quotes, and statements of work that close: discovery-mirroring executive summaries, good-better-best option tiers, pricing presentation psychology, social proof placement, terms and validity windows, and a post-send follow-up plan. |
| [`objection-handling`](objection-handling/SKILL.md) | Builds sales objection-handling playbooks: catalogs objections by type (price, timing, authority, competitor, status quo, risk), applies reframing frameworks like LAER and Feel-Felt-Found, matches specific proof points to each objection, and writes realistic practice scripts. |
| [`follow-up-sequences`](follow-up-sequences/SKILL.md) | Designs multi-touch sales follow-up sequences for post-meeting, proposal-sent, no-show, and gone-dark scenarios, mixing email, phone, and LinkedIn touches built around value-adds instead of check-ins, and writes breakup emails that revive dead threads. |
| [`sales-pipeline-management`](sales-pipeline-management/SKILL.md) | Designs and runs a complete sales pipeline system: stage definitions with objective exit criteria, forecast categories with roll-up math, CRM hygiene rules, a weekly pipeline review agenda, and rescue plays for stuck or aging deals. |

### 🧭 Marketing Strategy

| Skill | What it does |
|---|---|
| [`marketing-plan`](marketing-plan/SKILL.md) | Builds an annual or quarterly marketing plan end-to-end: derives marketing objectives from business goals via reverse-funnel math, selects channels and splits budget with explicit reasoning, builds a campaign calendar, plans team/agency resourcing, and sets per-channel KPI targets. |
| [`go-to-market`](go-to-market/SKILL.md) | Builds a complete go-to-market plan for a product launch or new market entry: segmentation and beachhead selection, positioning, pricing/packaging alignment, channel strategy, a phased launch plan, and success metrics with kill criteria. |
| [`customer-personas`](customer-personas/SKILL.md) | Researches and documents an ideal customer profile (ICP) and evidence-based buyer personas: data sources, customer interview scripts, persona templates covering goals, pains, triggers, objections, and watering holes, plus anti-personas and activation in copy and targeting. |
| [`competitor-analysis`](competitor-analysis/SKILL.md) | Runs a full competitive teardown: identifies direct, indirect, and substitute competitors, builds feature and pricing comparison matrices, gathers messaging and SEO/ads intelligence, maps positioning, produces sales battlecards, and sets a monitoring cadence. |
| [`market-research`](market-research/SKILL.md) | Runs end-to-end market research: sizes markets with TAM/SAM/SOM (top-down and bottom-up), designs unbiased surveys and customer interview guides, sources secondary data, analyzes trends, and synthesizes findings into an opportunity assessment. |
| [`brand-messaging`](brand-messaging/SKILL.md) | Builds a complete brand messaging system: positioning statement, value proposition hierarchy, messaging house, voice and tone guide with do/don't examples, boilerplates at multiple lengths, and tagline options. |

### 🔍 SEO

| Skill | What it does |
|---|---|
| [`keyword-research`](keyword-research/SKILL.md) | Runs end-to-end SEO keyword research: expands seed keywords, classifies search intent (informational, commercial, transactional, navigational), scores difficulty and priority, clusters keywords into page-level targets, maps them to funnel stages, and produces a keyword-to-content roadmap. |
| [`seo-content-briefs`](seo-content-briefs/SKILL.md) | Analyzes the SERP for a target keyword and builds a writer-ready content brief: search intent summary, H2/H3 outline, entities and questions to cover, internal and external link targets, title and meta suggestions, and word count and format guidance. |
| [`on-page-seo`](on-page-seo/SKILL.md) | Audits and fixes page-level SEO: title tags, meta descriptions, header hierarchy, keyword placement, image alt text, schema markup, internal links, and content freshness. Produces a prioritized audit report with rewritten elements ready to paste into a CMS. |
| [`technical-seo`](technical-seo/SKILL.md) | Runs a structured technical SEO audit covering crawlability, indexation, site architecture, Core Web Vitals, duplicate content, redirects, hreflang, and structured data, then delivers a prioritized fix list with owners and effort estimates. |
| [`link-building`](link-building/SKILL.md) | Builds a complete link acquisition campaign: prospect lists from competitor gap analysis, resource pages, unlinked mentions, and digital PR angles; qualification scoring; personalized outreach emails; anchor text plans; and a tracking system — all within Google's link spam policies. |
| [`local-seo`](local-seo/SKILL.md) | Optimizes a business's visibility in local search: Google Business Profile setup field by field, NAP citation building, review generation and response, location landing pages, and local link tactics. |

### 💰 Paid Ads

| Skill | What it does |
|---|---|
| [`google-ads`](google-ads/SKILL.md) | Plans and builds Google Ads search campaigns end-to-end: account structure, keyword match-type strategy, ad groups, responsive search ads, assets/extensions, bidding and ramp plans, negative keyword workflows, Performance Max basics, and conversion tracking checks. |
| [`meta-ads`](meta-ads/SKILL.md) | Plans and builds Facebook/Instagram ad campaigns end-to-end: campaign and ad set structure (CBO vs ABO), audience strategy, creative testing systems, ad specs, Pixel/CAPI verification, and scaling rules. |
| [`ad-copywriting`](ad-copywriting/SKILL.md) | Writes platform-ready ad copy for Google, Meta, and LinkedIn — hook and angle inventories, character-limit-compliant headlines and descriptions, CTA selection, structured variant matrices for testing, and ad policy pre-checks. |
| [`ppc-audit`](ppc-audit/SKILL.md) | Audits paid search and paid social accounts end-to-end: finds wasted spend in search terms, placements, and overlapping audiences, validates conversion tracking, reviews structure and settings, diagnoses quality and relevance problems, runs budget reallocation math, and delivers a prioritized action plan with expected impact. |
| [`landing-page-cro`](landing-page-cro/SKILL.md) | Audits and optimizes landing pages for conversion: message match with traffic source, above-the-fold structure, section-by-section page anatomy, form design, proof elements, page speed, and an ICE-prioritized test backlog. |

### 📊 Analytics

| Skill | What it does |
|---|---|
| [`analytics-reporting`](analytics-reporting/SKILL.md) | Builds recurring marketing and business reports that drive decisions: audience-matched metric sets, weekly and monthly report templates, narrative insights (what happened, so what, now what), anomaly explanations, and vanity-metric filtering. |
| [`funnel-analysis`](funnel-analysis/SKILL.md) | Analyzes conversion funnels end-to-end: maps stages and required tracking events, computes stage-to-stage conversion, pinpoints the biggest drop-offs, generates root-cause hypotheses using segment cuts, prioritizes fixes by expected lift, and defines a correct before/after measurement plan. |
| [`ab-testing`](ab-testing/SKILL.md) | Designs, sizes, and analyzes A/B tests end-to-end: hypothesis writing, primary metric and MDE selection, sample size and runtime math, guardrail metrics, and ship/kill decisions. |
| [`retention-cohort-analysis`](retention-cohort-analysis/SKILL.md) | Builds cohort retention tables and interprets retention curves, churn patterns, and LTV to show whether a business keeps the customers it acquires. |
| [`kpi-dashboard-design`](kpi-dashboard-design/SKILL.md) | Designs KPI systems and dashboards: selects a north star metric, builds a KPI tree linking input metrics to output metrics, splits leading vs lagging indicators, specifies dashboard layout with audience-appropriate hierarchy and 5-second readability, sets targets and alert thresholds, and defines review rituals. |

### 📱 Social Media

| Skill | What it does |
|---|---|
| [`social-media-strategy`](social-media-strategy/SKILL.md) | Builds a complete social media strategy: platform selection matched to audience and effort budget, content pillars, per-platform cadence and format mix, voice adaptation, growth loops, and a measurement plan that goes beyond follower count. |
| [`social-content-calendar`](social-content-calendar/SKILL.md) | Builds 30-day social media content calendars with pillar rotation, per-platform format mixes, a reusable hook bank, batching workflows, scheduling times, and a monthly review loop that recycles winning posts. |
| [`twitter-x-content`](twitter-x-content/SKILL.md) | Writes high-performing X/Twitter content: single posts, threads with hook-escalation-payoff structure, long-form posts, and reply strategies for growing reach, plus analytics reviews to double down on what works. |
| [`linkedin-content`](linkedin-content/SKILL.md) | Writes high-performing LinkedIn posts, carousels, and document posts using hook-first formatting, proven post archetypes, comment strategy, and profile-as-funnel setup. |
| [`community-management`](community-management/SKILL.md) | Builds community management operating procedures end-to-end: channel-specific response time SLAs, a tone guide for public replies, DM triage workflows, moderation and escalation rules, UGC sourcing with rights clearance, and a crisis playbook for viral negativity. |
| [`influencer-marketing`](influencer-marketing/SKILL.md) | Plans and executes influencer marketing campaigns end-to-end: finding and vetting creators (engagement math, fake-follower checks), outreach and rate negotiation, campaign briefs, usage rights and FTC disclosure compliance, UTM/promo-code tracking, and post-campaign performance evaluation. |

### ✍️ Content

| Skill | What it does |
|---|---|
| [`blog-writing`](blog-writing/SKILL.md) | Writes end-to-end SEO blog posts: selects an angle against the live SERP, researches and outlines, drafts with skimmable structure and E-E-A-T signals, applies proven intro/conclusion formulas, runs a ruthless editing pass, and delivers a pre-publish on-page checklist. |
| [`content-strategy`](content-strategy/SKILL.md) | Builds a complete content strategy: 3-5 content pillars with topic clusters mapped to funnel stages and personas, a format mix, editorial standards, a production workflow with named roles, a per-piece distribution plan, and an audit-and-refresh cycle. |
| [`email-newsletters`](email-newsletters/SKILL.md) | Designs recurring email newsletters end-to-end: issue format and recurring sections, subject line systems with A/B rotation, list growth channels, welcome sequences for new subscribers, engagement hygiene, and monetization-readiness metrics. |
| [`case-studies`](case-studies/SKILL.md) | Builds customer case studies end-to-end: scores and selects candidate customers, generates interview guides that surface hard numbers and quotable moments, structures before/during/after narratives with measurable results, curates quotes, and produces one-pager, long-form, and slide formats with a customer approval workflow. |
| [`content-repurposing`](content-repurposing/SKILL.md) | Turns one pillar content asset (long-form post, video, webinar, podcast, case study) into a full set of platform-native derivatives: social posts, threads, short video scripts, newsletter items, and carousels. Builds the extraction map, rewrites each piece to platform conventions instead of copy-pasting, sets up a batch production workflow, and defines tracking to see which derivatives perform. |
| [`website-copywriting`](website-copywriting/SKILL.md) | Writes conversion-focused website copy page by page: homepage narrative (hero, problem, solution, proof, CTA), product and feature pages built as benefit-proof blocks, pricing page psychology, about pages that sell, CTAs and microcopy, and a consistent voice across the whole site. |
| [`press-releases`](press-releases/SKILL.md) | Writes newsroom-ready press releases: applies a newsworthiness test before drafting, structures the release in inverted pyramid form, crafts headlines and ledes, writes executive quotes that sound human, builds boilerplate, and advises on distribution timing and embargoes. |

### 🎬 Video & Audio

| Skill | What it does |
|---|---|
| [`youtube-scripts`](youtube-scripts/SKILL.md) | Writes retention-optimized long-form YouTube video scripts using a packaging-first workflow: title and thumbnail concepts before scripting, engineered first-30-second hooks, open loops and pattern interrupts for retention, inline B-roll and visual direction, and CTA/end-screen strategy. |
| [`short-form-video`](short-form-video/SKILL.md) | Creates TikTok, Instagram Reels, and YouTube Shorts content: scroll-stopping hooks, scripts by format archetype with shot and text-overlay notes, captions, posting cadence plans, and remixes of proven winners. |
| [`video-production`](video-production/SKILL.md) | Plans video shoots end-to-end across pre- and post-production: creative briefs, storyboards, shot lists, location/equipment/talent checklists, filming day run sheets, and edit briefs covering pacing, cut style, captions, music direction, and review rounds. |
| [`webinar-scripts`](webinar-scripts/SKILL.md) | Designs complete webinars end-to-end: the registration page promise, minute-by-minute agenda, teaching segments with polls and chat prompts, the transition from teaching to pitch, the offer stack, Q&A handling, and the replay/follow-up sequence. |
| [`podcast-production`](podcast-production/SKILL.md) | Plans and produces podcast episodes end-to-end: show format design, guest sourcing and booking outreach, interview question arcs, recording checklists, show notes, episode titles, and social clip extraction. |

### 📧 Email Marketing

| Skill | What it does |
|---|---|
| [`email-marketing`](email-marketing/SKILL.md) | Designs lifecycle email campaigns end-to-end: welcome, nurture, promotional, cart/trial abandonment, and re-engagement sequences, including segmentation, trigger design, send timing, email anatomy, and performance benchmarks. |
| [`email-deliverability`](email-deliverability/SKILL.md) | Diagnoses and fixes email deliverability problems and builds sending infrastructure that reliably reaches the inbox: SPF/DKIM/DMARC authentication, domain and IP warm-up schedules, list hygiene and sunset policies, spam-trigger avoidance, bounce and complaint monitoring, and blacklist recovery. |

### 💚 Customer Success

| Skill | What it does |
|---|---|
| [`customer-onboarding`](customer-onboarding/SKILL.md) | Designs end-to-end customer onboarding programs: defines the activation metric, maps milestones to it, plans day 0/7/30 touchpoints, builds a combined email and in-app sequence, audits the current flow for friction, structures the sales-to-success handoff, and sets up onboarding measurement. |
| [`help-docs`](help-docs/SKILL.md) | Writes and organizes customer-facing knowledge base content: how-to guides, troubleshooting articles, FAQs, reference pages, support macros, and doc maintenance plans. |
| [`churn-prevention`](churn-prevention/SKILL.md) | Builds churn prevention and win-back systems: customer health scores, churn risk alerts, save plays matched to cancellation reasons, ethical cancellation flows, timed win-back campaigns, and exit surveys. |
| [`reviews-and-testimonials`](reviews-and-testimonials/SKILL.md) | Builds review-generation and testimonial programs end-to-end: success-moment ask timing, channel selection (Google, G2, Trustpilot, app stores), ask templates, FTC-compliant incentives, NPS surveys, testimonial interviews, and negative-review responses. |

### 🏛️ Business & Ops

| Skill | What it does |
|---|---|
| [`business-plan`](business-plan/SKILL.md) | Writes lean one-page and full-length business plans: business model canvas, market and competition sections, operations plan, financial summary, and risk analysis, with depth and emphasis tailored to bank, investor, or internal audiences. |
| [`pitch-deck`](pitch-deck/SKILL.md) | Builds investor pitch decks slide by slide: a 10-14 slide skeleton with a single job per slide, narrative arc, traction and market-sizing slides that survive diligence, the ask and use of funds, appendix strategy, and a sales-deck variant. |
| [`pricing-strategy`](pricing-strategy/SKILL.md) | Designs and evaluates pricing for products and services: selects a pricing model (flat, tiered, per-seat, usage-based, hybrid), builds packaging and feature fencing, runs pricing research (Van Westendorp, lightweight conjoint), plans price changes with grandfathering rules, and writes discount policies. |
| [`financial-projections`](financial-projections/SKILL.md) | Builds driver-based financial projections: revenue models tied to operational drivers, full cost structure, unit economics (CAC, LTV, payback period, contribution margin), cash flow and runway math, and base/bull/bear scenario cases with a documented assumptions log. |
| [`okrs-and-goals`](okrs-and-goals/SKILL.md) | Writes and audits OKRs: inspiring objectives paired with measurable key results, cascaded across teams without micromanaging, plus scoring cadences, review rituals, and anti-pattern fixes. |
| [`sop-writing`](sop-writing/SKILL.md) | Writes standard operating procedures, playbooks, and checklists that people actually follow: decides what deserves documentation, structures steps with owners, triggers, exceptions, and quality checks, and sets up versioning and review ownership. |

### 📦 Product

| Skill | What it does |
|---|---|
| [`product-launch`](product-launch/SKILL.md) | Plans and runs product launches end-to-end: assigns a launch tier (major/minor/silent), builds a T-minus timeline, coordinates the channel bundle (Product Hunt, email, social, PR, community, in-app), produces the asset checklist and day-of runbook with owners, and structures the post-launch review. |
| [`product-requirements`](product-requirements/SKILL.md) | Writes and reviews Product Requirements Documents (PRDs): evidence-backed problem statements, user stories with acceptance criteria, explicit scope and non-goals, measurable success metrics, edge cases, and an engineering spec-review workflow. |
| [`customer-feedback-analysis`](customer-feedback-analysis/SKILL.md) | Aggregates customer feedback from support tickets, sales calls, reviews, surveys, and community channels into a tagged, prioritized synthesis with themes, counts, severity, verbatims, and a close-the-loop plan. |

### 👥 Hiring & HR

| Skill | What it does |
|---|---|
| [`job-descriptions`](job-descriptions/SKILL.md) | Writes and rewrites job descriptions end-to-end: scopes the role before drafting, frames responsibilities as outcomes, prunes inflated requirements into true must-haves, runs inclusive-language and bias checks, handles pay transparency, and produces channel-specific variants for careers pages and job boards. |
| [`interview-kits`](interview-kits/SKILL.md) | Builds complete structured interview kits: role competency models, behavioral/situational/work-sample question banks, scorecards with anchored 1-4 rating scales, interviewer panel assignments, debrief protocols, and bias guards. |
| [`employee-onboarding`](employee-onboarding/SKILL.md) | Builds complete employee onboarding programs: 30/60/90-day plans with measurable exit criteria, first-week schedules, tooling and access checklists, buddy system design, manager check-in cadences, and onboarding feedback surveys. |

### 📣 PR & Partnerships

| Skill | What it does |
|---|---|
| [`media-outreach`](media-outreach/SKILL.md) | Plans and executes earned-media campaigns: develops coverable story angles, builds vetted journalist lists, drafts pitch emails (exclusive, embargo, newsjacking), manages follow-ups, runs expert-quote/HARO plays, and sets up relationship tracking. |
| [`partnership-development`](partnership-development/SKILL.md) | Builds business partnership programs end-to-end: identifies and scores potential partners, drafts outreach and proposals, selects the right partnership model (co-marketing, integration, reseller, referral), outlines deal terms, plans joint launches, and sets up ongoing governance and health reviews. |
| [`affiliate-program`](affiliate-program/SKILL.md) | Designs and operates affiliate programs end-to-end: commission structures, cookie windows, abuse-proof program terms, affiliate recruitment plans, promo asset packs, tracking setup, tier/bonus systems, and health metrics. |

## Anatomy of a skill

Every `SKILL.md` follows the same contract:

```
---
name: <matches the directory name>
description: <what it does + "Use when..." trigger phrases>
---
# Title & purpose
## When to use this skill   <- and when NOT to (points to adjacent skills)
## Inputs to gather         <- questions to ask, defaults to assume
## Process                  <- numbered, concrete workflow steps
## Frameworks & templates   <- fill-in templates and worked examples
## Output format            <- exactly what the deliverable looks like
## Quality checklist        <- pass/fail checks before shipping
## Common mistakes          <- domain-specific anti-patterns
```

