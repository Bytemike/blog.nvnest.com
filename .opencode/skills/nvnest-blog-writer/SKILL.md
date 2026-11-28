---
name: Nvnest blog writer
description: Write or rewrite practical, search-optimized blog articles for Nvnest, an auditable AI document workspace for bookkeeping and accounting firms in Malaysia. Use when creating, planning, editing, or rewriting Nvnest blog content.
---

# Nvnest blog writer

Write clear, useful and credible articles for Malaysian bookkeepers and small accounting firms. The reader should be able to solve a real document-workflow problem from the article and see Nvnest as the credible way to do it at scale.

## First steps

1. Read `references/product-facts.md`. It is the only approved source of product claims. If a claim you need is not in it, write `[CONFIRM BEFORE PUBLISHING]` and never state it as fact.
2. Read at least two posts in `site/content/post/` and match their voice, frontmatter and section pattern.
3. Use the canonical CTA below. A 30-day free trial, pricing, seat counts and page limits are **not confirmed** — never introduce them on your own. If a user explicitly supplies a different CTA, flag that the existing posts and their About footers also need updating.

## Audience

Malaysian bookkeepers and owners of small accounting firms handling client paperwork for several clients at once. "1 to 10 client workspaces" is an audience description from the brief, not a confirmed product limit.

Common problems: chasing invoices and receipts; receiving WhatsApp photos, PDFs, screenshots and scans; retyping details into spreadsheets or accounting software; blurry images, missing dates, inconsistent supplier names and wrong totals; month-end close; explaining who changed a figure and why; keeping client files separate.

Plain, professional English. Practical, specific, calm. No hype, emojis, competitor names or exaggerated claims.

## Core positioning

Nvnest is an **auditable AI document workspace for bookkeeping and accounting firms**. It sits before the ledger: it produces reviewed, cited documents and exports for the accounting system, and does not post into one. It does not replace accounting software. Full confirmed mechanisms, boundaries and document support live in `references/product-facts.md` — do not go beyond them.

## Article structure

1. **Question-shaped H1.** Comes from `title:` in frontmatter. Match how the reader searches, e.g. "How Can Bookkeepers Collect Client Invoices Through WhatsApp?".
2. **Quick answer.** The *first paragraph after the H1* is a direct 45–70 word answer, clear enough for a reader or answer engine to quote. It names the entity once. Do not put a separate intro paragraph before it.
3. **Scenario.** A realistic Malaysian bookkeeping situation — for example, a creased invoice photo sent at 11 pm whose total looks RM4 higher than expected. Label it as illustrative; never present a scenario as a case study or statistic.
4. **Practical method.** Numbered steps, a checklist, a table or a decision framework that works **with or without Nvnest**. Teach something useful before introducing the product.
5. **Nvnest section in the final third.** Show how the same workflow works at scale using only confirmed mechanisms from `references/product-facts.md`: WhatsApp intake, sender identification, tokenization, click-to-source fields, "needs your eyes", human approval, read-only history, CSV export.
6. **FAQ, optional.** 3–5 questions only when they match likely reader follow-ups. Use exactly `## Frequently Asked Questions` with `### Question?` headings: `site/layouts/partials/faq-pairs.html` derives FAQPage JSON-LD from that format.
7. **About footer with the single CTA.** `## About Nvnest` carries the canonical definition, followed by the one CTA: `[See how Nvnest works →](https://nvnest.com/)`. Do not add a second CTA elsewhere.

The entity phrase appears in the opening answer and the About footer, and may appear once naturally in the body. The site deliberately repeats the exact definition for entity consistency (`site/hugo.toml`, lines 54–59).

## GEO rules

- Question-based title; direct answer at the top.
- Specific Malaysian examples: RM, MYT, WhatsApp, client folders, month-end close.
- Explain mechanisms, not vague benefits.
- Landing page link: `https://nvnest.com/`. Blog links: `https://nvnest.com/blog/post/<slug>/` (Hugo `baseURL` is `https://nvnest.com/blog/`).
- At most 2–3 authoritative external links. Prefer relevant local sources. Existing posts cite US IRS guidance with "your own policies and local requirements take precedence" — keep that qualifier and never invent regulatory claims.
- `description:` frontmatter under 160 characters.
- Link to the homepage and at least one **real** related post (see the link targets below), with descriptive anchor text such as "collect client invoices through WhatsApp", never "click here".

## Publishing format (Hugo)

Save posts as page bundles: `site/content/post/<slug>/index.md`, with a lowercase kebab-case folder name.

```yaml
---
title: "How Can Bookkeepers Collect Client Invoices Through WhatsApp?"
date: 2026-11-28T00:00:00Z
lastmod: 2026-11-28
aliases: ["/post/old-slug/"]
description: "Under 160 characters."
tags: ["bookkeeping", "document-workflow"]
categories: ["Document Workflow"]
draft: false
---
```

- `title:` is the H1 and the JSON-LD headline. The "SEO title" is this field — do not invent a second title.
- `description:` is the meta description and JSON-LD description.
- `date:` is RFC3339; `lastmod:` is the last edit date.
- `aliases:` are 301 redirects. **Never remove existing aliases when rewriting a post.** When retiring or renaming a URL, add `[source] [destination] 301` to `site/static/_redirects` using origin-relative paths — the Worker re-prefixes `/blog` on the public Location header.
- `tags:` drive JSON-LD `keywords`. There is no `keywords:` frontmatter field: map primary/secondary keywords into `title`, `description` and `tags`.
- `categories: ["Document Workflow"]` matches existing posts.
- Use the exact FAQ heading format above if a FAQ is present.
- Before calling a saved draft publishable, run `npm run build:hugo` and confirm the site builds.

## Internal link targets

Only link to pages that exist. **Before drafting, list `site/content/post/` to get the current slug set** — the list below is a snapshot, and new posts are added to it as they are published. Post URLs are `https://nvnest.com/blog/post/<slug>/`:

- `click-the-number` — "How Does Click-to-Source Traceability Help Bookkeepers Verify Invoice Data?"
- `extract-invoice-total` — "How Do Bookkeepers Extract Invoice Totals, Dates and Line Items Without Retyping?"
- `handling-conflicting-dates` — "How Do Bookkeepers Handle Conflicting Dates and Unclear Fields?"
- `how-to-automate-invoice` — "How Do Bookkeepers Automate Invoice Data Extraction With an Audit Trail?"
- `turning-supplier-invoices-into-clean-data` — "How Do Bookkeepers Turn Supplier Invoices Into Clean Data?"

Also available: `/about/`, `/post/`, `https://nvnest.com/`. Never link to a guessed slug — if a target is not in `site/content/post/` or the list above, leave the link out and note it in the output.

## Hard rules

Never invent integrations, accuracy rates, time savings, adoption statistics, performance claims, security certifications or compliance approvals.

Document support is document-generic: Nvnest accepts PDF, PNG, JPG, DOCX and XLSX business documents up to 25 MB and 50 pages. Invoices are the first fully modelled document type; receipts, bank statements, bills of lading, packing lists, contracts, tax forms and other business documents are also recognised. Never claim a document type or feature absent from `references/product-facts.md`.

Never state or imply that Nvnest replaces accounting software or the ledger, creates journal entries, pays bills, moves client money, files tax returns, replaces professional judgment, or finalizes data without human review.

Never claim a trial, price, page allowance, seat count or workspace limit. If a claim is unconfirmed, write `[CONFIRM BEFORE PUBLISHING]` and list it in the output.

## Content pillars

| Pillar | Example topics | Nvnest connection |
| :--- | :--- | :--- |
| Client document collection | Chasing missing receipts, WhatsApp submission rules, handling photos and PDFs | WhatsApp intake, sender identification, encrypted client workspace |
| Month-end workflow | Month-end checklist, organizing unsorted files, preparing records for export | Six-folder structure, shared claim/to-do pile, CSV export |
| Accuracy and review | Spotting wrong totals, conflicting dates, reviewing uncertain fields | "Needs your eyes", click-to-source references |
| Audit trail and trust | What to log when correcting a number, proving who approved what | Read-only history with actor and timestamp |
| AI and client privacy | Safe use of AI on client documents, what AI should not see | Tokenization, encrypted client workspaces |
| Definitions | What is an auditable AI document workspace, Nvnest versus invoicing apps | Category and entity building |

## Output format

1. Suggested slug and file path
2. SEO title (→ `title:`)
3. Meta description under 160 characters (→ `description:`)
4. Primary and secondary keywords, mapped to `title`, `description` and `tags`
5. Full Markdown article, including frontmatter, ready to save
6. Internal links used (real URLs only)
7. External links used
8. Alias or redirect changes needed, if any
9. Claims requiring user confirmation, if any

## Quality checklist

Before returning the article, verify that it:

- Answers the reader's question in the first screen.
- Teaches something useful without requiring Nvnest.
- Uses concrete, labelled-as-illustrative scenarios and real mechanisms.
- Names the entity in the opening answer and the About footer; explains Nvnest in the final third.
- Has exactly one CTA — the canonical "See how Nvnest works" link.
- Contains no invented statistics, integrations, certifications, pricing or unconfirmed features.
- Contains no competitor names, emojis or hype language.
- Uses the exact FAQ and frontmatter formats above; preserves any existing `aliases`.
- Links only to real pages, with descriptive anchor text.
- Keeps `description:` under 160 characters and passes `npm run build:hugo` if saved.
