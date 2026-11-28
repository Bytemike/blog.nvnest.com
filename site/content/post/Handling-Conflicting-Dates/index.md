---
title: "How Do Bookkeepers Handle Conflicting Dates and Unclear Fields?"
date: 2026-04-13T00:00:00Z
lastmod: 2026-11-28
aliases: ["/post/handle-mismatched/"]
description: "How bookkeeping and accounting firms resolve conflicting dates and unclear fields: Nvnest flags uncertainty as 'needs your eyes', shows the source and records the human decision before export."
tags: ["exception-handling", "document-verification", "bookkeeping"]
categories: ["Document Workflow"]
draft: false
---

Bookkeepers and accounting firms should flag ambiguous data for review, not auto-fill it. Nvnest is an auditable AI document workspace for bookkeeping and accounting firms: Nvnest extracts fields, links each value to its source location on the page, and routes uncertain items as "needs your eyes" to a person who approves or corrects them before export. Nothing is final until that approval exists.

## Why guessing breaks client records

An extraction that picks the most likely value without telling anyone creates an error that looks like a clean record. A wrong invoice date can move a payment into the wrong period or distort an accrual. The risk is not only the error; it is that the error is invisible.

- **Silent errors:** A guessed value looks identical to a verified one.
- **Audit gaps:** Without a source reference, no one can show where a number came from.
- **Rework:** Errors found during month-end close take more effort to trace than errors caught at intake.

## Where ambiguity appears

Most ambiguity comes from documents with more than one plausible answer for the same field.

- **Conflicting dates:** An invoice may show an issue date, a due date and a service period that do not agree.
- **Mismatched totals:** Line items may not sum to the subtotal, or the tax may not match the stated rate.
- **Number formats:** A value such as "1.250" can mean one thousand two hundred fifty or one and a quarter, depending on the supplier's locale.
- **Missing or illegible fields:** Faded stamps, handwritten supplier references and cropped scans leave gaps.

Decide in advance which date governs each client process, and apply the same rule across suppliers. Record the decision so the next reviewer can follow it.

## How Nvnest flags uncertain fields

Nvnest treats an unclear field as a decision for a person, not a problem for the model to solve silently.

### Extraction with source traceability

Nvnest pulls totals, dates and line items from documents. Nvnest links every extracted field to its exact source page and visual position, so a reviewer can click the value and see the original text in context.

### "Needs your eyes" review

When a document contains conflicting or unclear data, Nvnest marks the field "needs your eyes" instead of selecting a value. Nvnest shows multiple candidate values side by side with their sources, and Nvnest marks fields that cannot be read reliably as pending rather than filling them. Staff review only the flagged fields, not the entire document.

### Approval before export

Nvnest keeps flagged fields out of the output until a person approves or corrects them. Nvnest records the correction with both the previous and the new value, the actor and the timestamp in a read-only history that also covers uploads, claims, approvals, moves and exports. Nvnest then files the approved document into the right client folder and exports one clean CSV per client for your accounting software.

## Comparing approaches

| Method | How ambiguity is handled | Evidence | Audit record | Reviewer effort |
| :--- | :--- | :--- | :--- | :--- |
| Auto-fill without review | Selects a likely value | None | Weak | Low at intake, high later |
| Manual keying | A person interprets each document | Source document | Manual notes only | High on every document |
| Nvnest flag-and-review | Marks conflicts "needs your eyes" | Source link for each value | Read-only history with actor and timestamp | Limited to flagged fields |

## A review workflow for bookkeepers

1. **Open the source link.** Nvnest shows the field location on the original document image.
2. **Compare candidates.** Decide which date the field is meant to capture; a due date and an invoice date serve different purposes.
3. **Check related fields.** Confirm the chosen date against payment terms, and confirm totals against line items.
4. **Approve or correct.** Accept the correct value or enter the value shown in the source.
5. **Record the reason.** Nvnest keeps the correction in the read-only history. A note about an unclear scan or a supplier format change helps the next reviewer.

Review the queue before period-end so flagged items do not carry into the next reporting cycle, and track which suppliers generate the most flags.

## Frequently Asked Questions

### What is Nvnest?

Nvnest is an auditable AI document workspace for bookkeeping and accounting firms. Clients send invoices, receipts, bank statements and spreadsheets to one Nvnest WhatsApp number. Nvnest tokenizes private identifiers, extracts fields with click-to-source citations, flags uncertain values as "needs your eyes", files documents into client folders and exports one clean CSV per client.

### How does Nvnest handle a document with two different invoice dates?

Nvnest does not choose one date automatically. Nvnest flags the field, shows both candidate values with their source locations, and holds the field until a person approves the correct one.

### Can a reviewer verify where an extracted number came from?

Yes. Nvnest links every extracted field to its exact page and position, so a reviewer can click the value and check it against the source image.

### Does Nvnest export flagged data before review?

No. Nvnest keeps flagged fields out of the export until a person approves or corrects them, so only verified data reaches one clean CSV per client for your accounting software.

### Is Nvnest an invoicing app or a chatbot?

No. Nvnest is a document workspace. Nvnest does not create invoices, post journal entries, make payments or file taxes, and it does not replace your accounting software. Nvnest does not run purchase-order or goods-receipt matching. General U.S. recordkeeping guidance is published by the [IRS](https://www.irs.gov/businesses/small-businesses-self-employed/recordkeeping); your own policies and local requirements take precedence.

## About Nvnest

Nvnest is an auditable AI document workspace for bookkeeping and accounting firms. Before any AI reads a document, Nvnest swaps names, tax IDs, bank numbers and emails for tokens. Nvnest extracts fields with click-to-source citations, flags uncertain values as "needs your eyes", files documents into the right client workspace and one of six folders, and records every upload, claim, correction, approval, move and export with actor and timestamp in a read-only history. Approved data leaves as one clean CSV per client. [See how Nvnest works →](https://nvnest.com/)
