# How the AI Marketing Suite Works

A detailed guide to the architecture, data flow, and internals of the AI Marketing Suite for Claude Code.

---

## Overview

The AI Marketing Suite is a collection of **skill files** (Markdown-based instructions) that Claude Code reads and executes. When you type a `/market` command, Claude interprets the instructions in these files and carries out multi-step marketing analysis using its built-in tools: web fetching, file writing, subagent orchestration, and Python script execution.

There is no traditional backend server or database. Claude itself is the execution engine -- the skill files are the "source code" that tell Claude what to do, step by step.

---

## Core Concepts

### Skills

A **skill** is a Markdown file (`SKILL.md`) that contains structured instructions for Claude Code. Each skill defines:

- **When it triggers** -- which command activates it
- **What to analyze** -- what data to fetch and evaluate
- **How to score** -- the criteria and methodology
- **What to output** -- the format and structure of the deliverable

Skills live in `~/.claude/skills/` after installation. Claude Code automatically discovers and loads them when the matching command is invoked.

### Agents (Subagents)

**Agents** are Markdown files that define specialized analysis personas. Unlike skills (which are user-facing commands), agents are launched programmatically by skills to run analysis in parallel.

The 5 agents used by `/market audit` each focus on one marketing dimension:

| Agent File | Specialization |
|-----------|---------------|
| `market-content.md` | Content quality, messaging, copy effectiveness |
| `market-conversion.md` | CRO, funnels, forms, signup flows |
| `market-competitive.md` | Competitive positioning, market landscape |
| `market-technical.md` | Technical SEO, site architecture, performance |
| `market-strategy.md` | Brand trust, pricing, growth opportunities |

Agents live in `~/.claude/agents/` after installation.

### Templates

Pre-built Markdown templates that provide structure for generated content (email sequences, content calendars, proposals, launch checklists). Skills reference these templates when generating output.

---

## How a Command Executes

Here is what happens when you type a command like `/market audit https://example.com`:

### Step 1: Routing

Claude Code loads `market/SKILL.md` (the main orchestrator). This file contains a routing table that maps subcommands to their corresponding sub-skills:

```
/market audit   -->  skills/market-audit/SKILL.md
/market copy    -->  skills/market-copy/SKILL.md
/market emails  -->  skills/market-emails/SKILL.md
...
```

### Step 2: Discovery

The sub-skill instructs Claude to gather data about the target:

1. **Fetch pages** -- Claude uses `WebFetch` to retrieve the homepage and up to 5 key interior pages (pricing, about, features, blog, contact)
2. **Detect business type** -- Based on page content, Claude classifies the business (SaaS, E-commerce, Agency, Local Business, Creator, or Marketplace). This classification shapes the entire analysis
3. **Map site architecture** -- Claude identifies the key pages and their roles in the marketing funnel

### Step 3: Analysis

For the flagship `/market audit`, Claude launches **5 subagents in parallel**. Each agent receives the business type, page map, and fetched content, then independently evaluates its assigned dimension.

```
         +--> market-content     (Content & Messaging)
         |
         +--> market-conversion  (Conversion Optimization)
         |
Claude --+--> market-competitive (Competitive Positioning)
         |
         +--> market-technical   (SEO & Discoverability)
         |
         +--> market-strategy    (Brand & Trust + Growth)
```

For simpler commands (like `/market copy` or `/market seo`), Claude runs the analysis directly without subagents.

Python utility scripts may also run during this phase:

- `analyze_page.py` -- Parses HTML to extract marketing-relevant elements (headings, CTAs, images, forms, schema markup, links)
- `competitor_scanner.py` -- Automates competitor website data collection
- `social_calendar.py` -- Generates structured calendar data
- `generate_pdf_report.py` -- Creates professional PDF reports with charts and visual gauges

### Step 4: Scoring

Each subagent returns a score (0-100) for its dimension. The orchestrator computes a weighted composite:

```
Marketing Score = Content       x 0.25
               + Conversion     x 0.20
               + SEO            x 0.20
               + Competitive    x 0.15
               + Brand & Trust  x 0.10
               + Growth         x 0.10
```

Scores map to letter grades:

| Score | Grade | Meaning |
|-------|-------|---------|
| 85-100 | A | Excellent -- minor optimizations only |
| 70-84 | B | Good -- clear opportunities for improvement |
| 55-69 | C | Average -- significant gaps to address |
| 40-54 | D | Below average -- major overhaul needed |
| 0-39 | F | Critical -- fundamental marketing issues |

### Step 5: Synthesis

Claude aggregates findings from all subagents and organizes recommendations into three tiers:

- **Quick Wins** (< 1 week) -- Low-effort, high-impact changes like copy tweaks, missing meta descriptions, adding trust signals near CTAs
- **Strategic Recommendations** (1-4 weeks) -- Medium-effort changes like pricing page redesigns, comparison pages, email sequences
- **Long-Term Initiatives** (1-3 months) -- High-effort transformations like content strategy overhauls, funnel redesigns, brand repositioning

Each recommendation includes an estimated revenue impact:

```
Revenue Impact = Monthly Traffic x Conversion Rate Improvement x Average Deal Value
```

### Step 6: Output

Claude writes the final deliverable to a file in your current directory:

- **Terminal summary** -- A condensed scorecard with the top findings, displayed immediately
- **Markdown report** -- A comprehensive, client-ready document (e.g., `MARKETING-AUDIT.md`)
- **PDF report** (optional) -- A professionally formatted PDF with charts and visual design, generated via `generate_pdf_report.py`

---

## Business Type Detection

Before any analysis begins, the suite detects what kind of business the target website represents. This is critical because marketing best practices differ significantly by business type:

| Business Type | Detection Signals | Analysis Focus |
|--------------|-------------------|----------------|
| **SaaS/Software** | Free trial CTA, pricing tiers, login link, API docs | Trial-to-paid conversion, onboarding, feature differentiation |
| **E-commerce** | Product listings, cart, checkout, product categories | Product pages, cart abandonment, upsells, AOV optimization |
| **Agency/Services** | Case studies, portfolio, "work with us", contact forms | Trust signals, case studies, positioning, lead qualification |
| **Local Business** | Address, phone, hours, Google Maps embed | Local SEO, Google Business Profile, reviews, NAP consistency |
| **Creator/Course** | Lead magnets, email capture, course listings | Email capture rate, funnel design, testimonials |
| **Marketplace** | Two-sided messaging, buyer/seller flows, listings | Supply/demand balance, trust mechanisms, network effects |

---

## Data Flow Diagram

```
User types: /market audit https://example.com
                    |
                    v
    +-------------------------------+
    |   market/SKILL.md             |
    |   (Main Orchestrator)         |
    |   Routes to sub-skill         |
    +-------------------------------+
                    |
                    v
    +-------------------------------+
    |   skills/market-audit/SKILL.md|
    |   (Audit Orchestrator)        |
    +-------------------------------+
                    |
        +-----------+-----------+
        |                       |
        v                       v
  +-----------+     +-----------------------+
  | WebFetch  |     | scripts/              |
  | (pages)   |     | analyze_page.py       |
  +-----------+     +-----------------------+
        |                       |
        +-------+-------+-------+
                |
                v
    +-------------------------------+
    |   Phase 2: Parallel Agents    |
    |                               |
    |   [content] [conversion]      |
    |   [competitive] [technical]   |
    |   [strategy]                  |
    +-------------------------------+
                |
                v
    +-------------------------------+
    |   Phase 3: Scoring            |
    |   Weighted composite score    |
    |   Recommendation tiers        |
    |   Revenue impact estimates    |
    +-------------------------------+
                |
        +-------+-------+
        |               |
        v               v
  +-----------+   +------------------+
  | Terminal  |   | MARKETING-AUDIT  |
  | Summary   |   | .md / .pdf       |
  +-----------+   +------------------+
```

---

## Cross-Skill Integration

Skills are aware of each other's output files. If a previous analysis exists in your working directory, subsequent commands will incorporate those findings:

- Running `/market audit` after `/market competitors` incorporates the competitor data
- Running `/market audit` after `/market brand` uses the brand voice analysis for context
- The audit report suggests follow-up commands for deeper dives (e.g., `/market copy`, `/market funnel`)

This means you can build up a progressively richer picture by running multiple commands on the same target.

---

## Installation Internals

The `install.sh` script copies files to Claude Code's configuration directory:

```
~/.claude/
├── skills/
│   ├── market/SKILL.md              # Main orchestrator
│   ├── market-audit/SKILL.md        # Full audit
│   ├── market-copy/SKILL.md         # Copywriting
│   ├── market-emails/SKILL.md       # Email sequences
│   └── ...                          # (14 sub-skills total)
│
└── agents/
    ├── market-content.md            # Content analysis agent
    ├── market-conversion.md         # Conversion analysis agent
    ├── market-competitive.md        # Competitive analysis agent
    ├── market-technical.md          # Technical SEO agent
    └── market-strategy.md           # Strategy analysis agent
```

Python scripts and templates remain in the cloned repository directory and are referenced by path during execution.

---

## Error Handling

The suite handles common failure modes gracefully:

- **Unreachable URL** -- Reports the error and suggests checking the URL
- **Subagent failure** -- Continues with remaining subagents and notes the gap in the report
- **Authenticated content** -- Notes what was accessible and recommends manual review for gated pages
- **Minimal content** (single-page sites) -- Adapts the analysis scope and notes limited coverage
- **Missing Python dependencies** -- PDF generation falls back to Markdown output if `reportlab` is not installed

---

## Summary

The AI Marketing Suite works by combining three things:

1. **Structured skill files** that encode marketing analysis frameworks and best practices into step-by-step instructions Claude can follow
2. **Parallel subagent orchestration** that lets Claude run multiple independent analyses simultaneously for comprehensive coverage
3. **Python utility scripts** that handle structured data extraction and professional document generation

The result is a system where typing a single terminal command produces the same deliverable that a marketing consultant would spend hours creating -- scored, prioritized, actionable, and client-ready.
