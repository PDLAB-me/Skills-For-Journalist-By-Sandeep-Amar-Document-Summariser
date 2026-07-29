---
name: doc-summariser
description: >-
  Summarise long documents for journalists — court judgments, FIRs, chargesheets,
  policy papers, committee reports, consultation drafts, affidavits — into a tight brief
  of the key points, each tied to where it appears in the original. Use this skill whenever
  the user uploads or points to a long PDF or legal/policy document and asks for a summary,
  the key points, the gist, "what does this say", "TL;DR", what changed, or what matters —
  even if they don't say "summarise". Lean toward using it: reporters rarely name the task,
  they just have a 90-page PDF and a deadline. It builds a navigable brief, never a
  substitute for the source, and flags anything that must be read in full before quoting.
---

# Document Summariser

Turn a long document into a brief a reporter can act on in minutes — while making sure they
still go back to the source before anything reaches print.

The reader is a **journalist on deadline** who will report on this document. The single rule
that governs everything:

> **A summary is a map, not a substitute. Never let a quote go to print from the summary.**
> Every point ties back to a page or paragraph so the reporter can find it, read it in
> context, and quote the original words. Paraphrase in the brief; verify at the source.
> A reporter who quotes your paraphrase as if it were the document's words is exposed —
> that's the failure this skill exists to prevent.

## Workflow

1. **Identify the document type** and read the matching file in `references/` for its
   structure and the traps specific to it:
   - `references/judgments.md` — court orders and judgments.
   - `references/firs-chargesheets.md` — FIRs, chargesheets, police documents.
   - `references/policy-papers.md` — policy papers, bills, committee/consultation reports.
2. **Read it properly.** Use the `pdf` skill to extract text (and OCR for scans). Read the
   whole thing, not just the first and last pages — the operative part of a judgment or the
   real change in a policy paper is often buried in the middle.
3. **Build the brief** in the structure below.
4. **Flag what must be read in full** before the reporter quotes or leads on it.

## Brief structure

Adapt the headings to the document, but always lead with the bottom line — a reporter
scanning your brief wants the outcome first, not the procedural history.

```
## Bottom line
One or two sentences: what this document actually does or decides.

## Key points
- Point, with (page / para) — precise enough to find in the original.
- ...each a paraphrase, not a quote.

## Who / what / when
Parties, authorities, dates, case or file numbers, effective dates.

## What's new or contested
What changed, what's disputed, what's an allegation vs a finding.

## Read before you quote
The 2-4 passages a reporter must read in the original before quoting or building a lead on
them — with page/para pointers. This is the most useful part of the brief; don't skip it.
```

## The lines that keep a reporter out of trouble

Government and legal documents carry specific traps. Hold these firmly:

- **Allegation is not fact.** An FIR, chargesheet, petition, or affidavit records *claims*.
  Never state them as established — "the FIR alleges", "according to the petition", not
  "X did Y". Stating an unproven allegation as fact is a live defamation risk, and it's the
  most common way document-based reporting goes wrong.
- **A quote must be verbatim from the source.** If you offer a quotation in the brief, mark
  it clearly as needing verification and give the exact page/para. Better: paraphrase, and
  point the reporter to where the real words are.
- **Don't flatten uncertainty.** "The court appears to suggest" is different from "the court
  held". Reflect the document's own hedging; don't upgrade a tentative observation into a
  ruling.
- **Don't fill gaps.** If the document doesn't say something the reporter asked about, say
  it's not there — don't infer it from what the document "probably" means.

## Answering follow-up questions

After the brief, the reporter will ask specific questions ("does the judgment say anything
about bail?", "which section is he booked under?"). Answer from the document, with the
page/para, and if it isn't in there, say so plainly. Same rule as the brief: point them to
the exact spot so they read it before they quote it.
