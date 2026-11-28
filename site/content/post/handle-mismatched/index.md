---
title: "How to Handle Conflicting Invoice, Purchase Order, and Shipment Details"
date: 2026-10-12T00:00:00Z
description: "When client documents disagree, bookkeepers need source-linked evidence and human approval — not silent auto-matching. How Nvnest flags conflicting fields and keeps a read-only audit trail."
tags: ["Accounts Payable", "Document Verification", "Bookkeeping", "Exception Handling"]
categories: ["Document Workflow"]
draft: false
---

> A discrepancy occurs when an invoice, a purchase order and a shipment record disagree on price, quantity or item details. The first job is not to auto-match them in an ERP. It is to see exactly which field conflicts on which source page, then record who decided how to resolve it.

For bookkeeping and accounting firms, mismatched client paperwork is normal. A supplier re-sends an invoice with a corrected total, a shipment record shows a partial delivery, or two dates on the same page point to different periods. Guessing which value is right creates a clean-looking record that is wrong. A review-first workflow keeps the evidence attached to every decision.

## Common conflict types

- **Price variance:** The unit price on the invoice differs from the purchase order, sometimes because of a currency conversion or an unverified increase.
- **Quantity discrepancy:** The shipment record counts fewer or more units than the invoice bills — partial shipments, over-shipping or receiving errors.
- **Item or specification mismatch:** A different SKU or an ambiguous description makes identical items look different to a matching rule.
- **Ancillary charges:** Freight, handling or insurance appear on the invoice but not on the order.

## A review-first resolution workflow

1. **Bring the documents together.** Client files arrive in one place — for Nvnest, one WhatsApp number per firm — and each file goes into the right client workspace.
2. **Tokenize before AI reads.** Names, tax IDs, bank numbers and emails are swapped for codes before any model sees the documents.
3. **Extract with citations.** Invoice numbers, dates, quantities and totals are pulled from each page, each linked to its exact position.
4. **Flag the conflict.** When a field has two plausible values, show both candidates side by side with their source locations instead of choosing one silently.
5. **Get a human decision.** The reviewer approves or corrects the value. Corrections keep both the previous and new value in a read-only history with actor and timestamp.
6. **File and export.** Approved documents go into the right client folder and data exports as one clean CSV per client. Reconciliation against POs and receipts happens in your existing systems.

## What Nvnest does and does not do

[Nvnest](https://nvnest.com) is an auditable AI document workspace for bookkeeping and accounting firms. It handles document intake, tokenization, extraction with click-to-source citations, human review, filing into client workspaces and CSV export. It does **not** run three-way matching inside an ERP, does not replace your ledger, and does not create journal entries, make payments or file taxes. Its job is to make sure the data your team reconciles is verified and traceable before it leaves the workspace.

## Frequently Asked Questions

### What is Nvnest?

Nvnest is an auditable AI document workspace for bookkeeping and accounting firms. Clients send documents to one WhatsApp number; Nvnest tokenizes private identifiers, extracts fields with click-to-source citations, routes anything uncertain to a person, files documents into client workspaces and exports one CSV per client.

### What is the difference between 2-way and 3-way matching?

2-way matching compares a purchase order with an invoice. 3-way matching adds the goods receipt or shipment record so payment is only made for items actually delivered. Nvnest does not perform either match; it verifies the document fields your team then reconciles.

### Does Nvnest auto-match purchase orders and goods receipts?

No. It flags conflicting fields on the documents themselves and requires human approval. Anything below a confidence threshold arrives marked "needs your eyes".

### How are conflicting dates handled?

Both candidate values are shown with their source locations. Nothing is exported until a person approves the correct value, and the decision is recorded with actor and timestamp.

### Is there an audit record of the correction?

Yes. Uploads, claims, corrections, approvals, moves and exports are recorded in a read-only history. Corrections preserve the previous and new value.

## About Nvnest

Nvnest is an auditable AI document workspace for bookkeeping and accounting firms. Clients send invoices, receipts, bank statements and spreadsheets to one Nvnest WhatsApp number — no app or portal for them to learn. Nvnest files each document in the right client workspace, swaps names, tax IDs, bank numbers and emails for tokens before any AI reads it, and extracts fields with click-to-source citations. Low-confidence values are flagged "needs your eyes" — nothing is final until a person approves it. Every upload, correction, approval, move and export is recorded in a read-only history with actor and timestamp. Approved documents are filed into client folders and exported as one clean CSV per client for your accounting software. Nvnest sits between your documents and your ledger: it does not create journal entries, make payments or file taxes. [See how Nvnest works →](https://nvnest.com/)
