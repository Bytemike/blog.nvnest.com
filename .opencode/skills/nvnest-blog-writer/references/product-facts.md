# Nvnest product facts — single source of truth

This file is the ceiling of what may be stated as fact in Nvnest content. It is derived from:

- `site/hugo.toml` — `params.organizationDescription`, `params.slogan`, `baseURL`
- `site/content/about.md`
- the five published posts in `site/content/post/`

If a claim is not on this page, it is unconfirmed. Write it as `[CONFIRM BEFORE PUBLISHING]` and do not publish it as fact.

## Canonical definition

Use this verbatim in the About footer of every post; it is also used in `/about/`, `llms.txt` and Organization JSON-LD:

> Nvnest is an auditable AI document workspace for bookkeeping and accounting firms. Clients send invoices, receipts, bank statements and spreadsheets to one Nvnest WhatsApp number — no app or portal for them to learn. Nvnest files each document in the right client workspace, swaps names, tax IDs, bank numbers and emails for tokens before any AI reads it, and extracts fields with click-to-source citations. Uncertain values are flagged “needs your eyes” — nothing is final until a person approves it. Every upload, correction, approval, move and export is recorded in a read-only history with actor and timestamp. Approved documents are filed into client folders and exported as one clean CSV per client for your accounting software. Nvnest sits between your documents and your ledger: it does not create journal entries, make payments or file taxes. Invoices are the first document type wired up; the pipeline is document-generic.

Slogan: **Turn documents into verified data**

Note: published posts use straight quotes around "needs your eyes"; `hugo.toml` uses curly quotes. Both are in use.

## What Nvnest is

An auditable AI document workspace for bookkeeping and accounting firms. A document-intake, extraction, review and audit layer that sits before the ledger. It sits between documents and accounting software.

## Confirmed workflow

1. Clients send invoices, receipts, bank statements and spreadsheets to one Nvnest WhatsApp number. There is no client app or portal to learn; the WhatsApp number is intake, not a conversation.
2. Nvnest recognises the sender and files each document into that client's encrypted workspace.
3. Before any AI reads the file, Nvnest replaces names, tax IDs, bank numbers and emails with tokens such as `supplier_18`. Files are encrypted in transit and at rest.
4. Nvnest extracts invoice numbers, dates, suppliers, totals and line items, and links every value to its exact page and position on the source document.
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
- **Invoices are the first document type wired up; the pipeline is document-generic.**
- **Not an invoicing app and not a chatbot; no purchase-order or goods-receipt matching.**

## What Nvnest does not do

- Replace accounting software or the ledger.
- Create journal entries.
- Make payments.
- File taxes.
- Replace the bookkeeper's professional judgment.
- Finalize data without human review.
- Run purchase-order or goods-receipt matching.
- Create invoices or act as a conversational assistant.

## Unsupported claims — do not make

- Direct integrations with QuickBooks, Xero, APIs, ERPs, banks or accounting software.
- Specific accuracy percentages, time savings or adoption statistics.
- Specific security certifications or compliance approvals.
- Any document type beyond invoices, receipts, bank statements and spreadsheets.
- Any feature not listed on this page.
- Any pricing, trial length, page allowance, seat count or client-workspace limit.

## Pricing

**No pricing information is confirmed in this repository.** Do not state a free-trial length, monthly fee, page allowance, seat count or workspace cap. If the user supplies pricing, add it here with a source URL and verification date, and re-verify before publishing.

## Audience

Malaysian bookkeeping and accounting firms, especially firms handling several clients' paperwork. "1 to 10 client workspaces" is an audience description from the brief, **not** a confirmed product limit.

## External sources currently used

Three published posts link to US IRS recordkeeping guidance, always with "your own policies and local requirements take precedence." Prefer authoritative local sources for new posts and never invent regulatory claims.
