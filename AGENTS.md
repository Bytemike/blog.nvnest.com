# Nvnest blog — agent instructions

These boundaries apply to every task in this repository, whether or not a skill is loaded.

## Content boundaries

Check that it follows the Nvnest product boundaries:

Nvnest is an auditable AI document workspace for bookkeepers and accounting firms.

It sits before the ledger. It produces reviewed, cited documents and exports for the accounting system; it does not post into one.

Nvnest does not:

- Create journal entries
- Pay bills
- Move client money
- File tax returns
- Replace accounting software

It also does not replace professional judgment, finalize data without human review, or act as an invoicing app or a chatbot.

Document support:

- Nvnest accepts PDF, PNG, JPG, DOCX and XLSX business documents.
- Maximum file size: 25 MB.
- Maximum document length: 50 pages.
- Invoices are the first fully modelled document type.
- Receipts, bank statements, bills of lading, packing lists, contracts, tax forms, and other business documents are also recognised.
- The pipeline is document-generic, not limited to a fixed set of document types.

Do not invent:

- Integrations
- Accuracy claims
- Time-saving claims
- Unsupported features
- Security certifications or compliance approvals

All confirmed capabilities are recorded in `.opencode/skills/nvnest-blog-writer/references/product-facts.md`. Do not claim any pricing, free trial, page allowance, seat count or workspace limit until it is confirmed and recorded there.

If a claim is not confirmed, mark it as `[CONFIRM BEFORE PUBLISHING]`, never state it as fact, and list it in the response to the user.

## Blog work

For any Nvnest blog content — writing, editing or rewriting — load the `nvnest-blog-writer` skill first and follow its structure, publishing format and link rules.

- Posts live at `site/content/post/<slug>/index.md`.
- Preserve existing `aliases:` when rewriting; they are 301 redirects recorded in `site/static/_redirects`.
- FAQ sections must use `## Frequently Asked Questions` with `### Question?` headings so FAQPage JSON-LD is emitted.
- The single CTA is `[See how Nvnest works →](https://nvnest.com/)`; do not add a trial CTA without an explicit, confirmed decision.

## Verification

After changing content, run `npm run build:hugo` and check the result before calling the work done.
