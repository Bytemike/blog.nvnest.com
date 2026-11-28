# Nvnest product facts — single source of truth

This file is the ceiling of what may be stated as fact in Nvnest content. It is derived from:

- `site/hugo.toml` — `params.organizationDescription`, `params.slogan`, `baseURL`
- `site/content/about.md`
- the five published posts in `site/content/post/`

If a claim is not on this page, it is unconfirmed. Write it as `[CONFIRM BEFORE PUBLISHING]` and do not publish it as fact.

## Canonical definition

Use this verbatim in the About footer of every post; it is also used in `/about/`, `llms.txt` and Organization JSON-LD:

> Nvnest is an auditable AI document workspace for bookkeeping & accounting firms. Clients send documents via WhatsApp, Nvnest files and extracts them with masked data and source citations, a human approves everything, and approved documents export as one CSV per client.

Slogan: **Turn documents into verified data**

Note: use this exact wording everywhere — post About footers, `/about/`, `llms.txt` and Organization JSON-LD. Do not reintroduce the longer mechanism-by-mechanism version.

## What Nvnest is

An auditable AI document workspace for bookkeeping and accounting firms. A document-intake, extraction, review and audit layer that sits before the ledger. It produces reviewed, cited documents and exports for the accounting system; it does not post into one.

## Confirmed workflow

1. Clients send business documents to one Nvnest WhatsApp number. Nvnest accepts PDF, PNG, JPG, DOCX and XLSX files, up to 25 MB and 50 pages per document. There is no client app or portal to learn; the WhatsApp number is intake, not a conversation.
2. Nvnest recognises the sender and files each document into that client's encrypted workspace.
3. Before any AI reads the file, Nvnest replaces names, tax IDs, bank numbers and emails with tokens such as `supplier_18`. Files are encrypted in transit and at rest.
4. Invoices are the first fully modelled document type: Nvnest extracts invoice numbers, dates, suppliers, totals and line items, and links every value to its exact page and position on the source document. Other business documents are recognised by the same document-generic pipeline.
5. Low-confidence or conflicting fields are flagged "needs your eyes" with candidate values and source locations. Nvnest holds those fields out of the export until a person approves or corrects them.
6. A person reviews, corrects and approves the data. Corrections preserve both the old and the new value.
7. Approved documents are filed into one of six folders — Sales, Purchases, Banking, Tax, Corporate or Unsorted — in the right client workspace. A shared claim/to-do pile lets colleagues claim or hand off work, and Cmd+K search finds documents across the workspace.
8. Nvnest records every upload, claim, correction, approval, move and export with document, actor and timestamp in a read-only history.
9. The firm exports one clean CSV per client for its accounting software; the source document remains available in the workspace.

## Confirmed differentiators

- **Read-only audit trail** covering uploads, claims, corrections, approvals, moves and exports, with actor and timestamp; corrections retain old and new values.
- **Click-to-source references** for extracted values: page and position, with the raw source text retained.
- **Tokenization** of names, tax IDs, bank numbers and emails before AI reads a document.
- **Separate encrypted workspace per client**; files encrypted in transit and at rest.
- **WhatsApp-first intake** through one number, with sender identification.
- **Human review loop**: nothing is final until a person approves.
- **One clean CSV per client** for the firm's accounting workflow.
- **Invoices are the first fully modelled document type; the pipeline is document-generic, not limited to a fixed set of document types.**
- **Not an invoicing app and not a chatbot; no purchase-order or goods-receipt matching.**

## Product boundaries

Nvnest is an auditable AI document workspace for bookkeepers and accounting firms.

It sits before the ledger. It produces reviewed, cited documents and exports for the accounting system; it does not post into one.

Nvnest does not:

- Create journal entries
- Pay bills
- Move client money
- File tax returns
- Replace accounting software

It also does not replace professional judgment or finalize data without human review.

## Document support

Nvnest accepts:

- PDF
- PNG
- JPG
- DOCX
- XLSX

Limits:

- Maximum file size: 25 MB
- Maximum document length: 50 pages

Document recognition:

- Invoices are the first fully modelled document type.
- Receipts, bank statements, bills of lading, packing lists, contracts, tax forms, and other business documents are also recognised.
- The pipeline is document-generic, not limited to a fixed set of document types.

## Claims rules

Do not claim:

- Integrations with QuickBooks, Xero, APIs, ERPs, banks, or accounting software unless explicitly confirmed
- Specific accuracy percentages
- Specific time savings
- Security certifications or compliance approvals
- Features not explicitly confirmed by the user

If a claim is not listed or confirmed, mark it as:

`[CONFIRM BEFORE PUBLISHING]`

Do not publish the claim as fact.

Also out of scope (unchanged): purchase-order or goods-receipt matching, creating invoices, acting as a conversational assistant, and any pricing, trial length, page allowance, seat count or client-workspace limit. These boundaries and document limits were confirmed by the user on 2026-11-28; update this file when they change.

## Pricing

**No pricing information is confirmed in this repository.** Do not state a free-trial length, monthly fee, page allowance, seat count or workspace cap. If the user supplies pricing, add it here with a source URL and verification date, and re-verify before publishing.

## Audience

Malaysian bookkeeping and accounting firms, especially firms handling several clients' paperwork. "1 to 10 client workspaces" is an audience description from the brief, **not** a confirmed product limit.

## External sources currently used

Three published posts link to US IRS recordkeeping guidance, always with "your own policies and local requirements take precedence." Prefer authoritative local sources for new posts and never invent regulatory claims.
