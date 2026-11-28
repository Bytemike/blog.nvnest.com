# Nvnest blog — agent instructions

These boundaries apply to every task in this repository, whether or not a skill is loaded.

## Content boundaries

Nvnest is an auditable AI document workspace for bookkeeping and accounting firms. It sits before the ledger.

Never state or imply that Nvnest:

- replaces accounting software or the ledger;
- creates journal entries, makes payments or files taxes;
- replaces professional judgment or finalizes data without human review;
- is an invoicing app or a chatbot.

Never invent accuracy percentages, time savings, adoption statistics, security certifications, compliance approvals, integrations with QuickBooks, Xero, APIs, ERPs, banks or accounting software, document types beyond invoices, receipts, bank statements and spreadsheets, or any capability not recorded in `.opencode/skills/nvnest-blog-writer/references/product-facts.md`.

Do not claim any pricing, free trial, page allowance, seat count or workspace limit until it is confirmed and recorded in that reference file.

Unconfirmed claims must be written as `[CONFIRM BEFORE PUBLISHING]`, never as fact, and listed in the response to the user.

## Blog work

For any Nvnest blog content — writing, editing or rewriting — load the `nvnest-blog-writer` skill first and follow its structure, publishing format and link rules.

- Posts live at `site/content/post/<slug>/index.md`.
- Preserve existing `aliases:` when rewriting; they are 301 redirects recorded in `site/static/_redirects`.
- FAQ sections must use `## Frequently Asked Questions` with `### Question?` headings so FAQPage JSON-LD is emitted.
- The single CTA is `[See how Nvnest works →](https://nvnest.com/)`; do not add a trial CTA without an explicit, confirmed decision.

## Verification

After changing content, run `npm run build:hugo` and check the result before calling the work done.
