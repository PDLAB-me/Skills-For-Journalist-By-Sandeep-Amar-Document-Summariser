# Skills For Journalist By Sandeep Amar — Document Summariser

**Summarise long documents in minutes.** Judgments, FIRs, chargesheets, policy papers — upload
the PDF, ask for the key points. Then read the original before you quote anything.

Turns a 90-page PDF into a brief you can act on before deadline, while making sure you still go
back to the source before a single word reaches print.

---

## Who it's for

Reporters who get handed long legal and policy documents and need the gist fast — without missing
the operative paragraph or misreporting an allegation as fact.

## What it handles

- **Court judgments and orders** — the outcome, the operative directions, interim vs final.
- **FIRs and chargesheets** — who's accused, under which sections, what's alleged (never what's
  proven).
- **Policy papers, bills, and committee reports** — what actually changed, who's affected, the
  carve-outs, and whether it's a draft or law.
- Affidavits, consultation drafts, and other long official documents.

## What you get

A tight brief built around what a reporter actually needs:

- **Bottom line** — what the document does or decides, in a sentence.
- **Key points** — each tied to a page/paragraph so you can find it in the original.
- **Who / what / when** — parties, authorities, dates, case and file numbers.
- **What's new or contested** — the change, the dispute, allegation vs finding.
- **Read before you quote** — the passages you must read in full before quoting or leading on
  them. Usually the most useful part.

Then it answers your follow-up questions from the document, with the page/para for each.

## How to use it

1. Upload the PDF.
2. Ask: *"Give me the key points"*, *"what does this judgment actually decide?"*, *"what's new in
   this policy?"*
3. Get the brief, then ask specific follow-ups.

## The principle behind it

**A summary is a map, not a substitute.** Every point ties back to a page or paragraph so you can
read it in context and quote the original words — never the paraphrase. And it holds the lines
that keep a reporter out of trouble:

- **Allegation is not fact.** An FIR or petition records claims — "the FIR alleges", never "X did
  Y". Stating an unproven allegation as fact is a live defamation risk.
- **A quote must be verbatim from the source.** The brief paraphrases and points you to the exact
  words; it never hands you a quote to print unchecked.
- **It flags naming restrictions** (victims of certain offences, minors) that are legal bars, not
  editorial choices.
- **It doesn't fill gaps** — if the document doesn't say something, it tells you that.

## What's inside

```
doc-summariser/
├── SKILL.md                         the workflow and the "read before you quote" rules
└── references/
    ├── judgments.md                 ratio vs obiter, operative directions, interim vs final
    ├── firs-chargesheets.md         allegation framing, naming bars, sections ≠ proven
    └── policy-papers.md             the change, the catch, "shall" vs "may", draft vs law
```

## Install

Pick whichever suits you. Once installed, the skill loads whenever you bring in a long legal or
policy document and ask for a summary.

**1. Clone into your Claude Code skills folder** — the repo becomes the skill:

```bash
git clone https://github.com/PDLAB-me/Skills-For-Journalist-By-Sandeep-Amar-Document-Summariser.git ~/.claude/skills/doc-summariser
```

Restart Claude Code and it's available. (The folder name `doc-summariser` is what matters, not the
long repo name.)

**2. Install the packaged `.skill` file** — no terminal needed:

Download **`doc-summariser.skill`** from this repo, open it in Claude Code or Claude.ai, and click
**Save skill**. Best for non-technical users.

**3. One command via the marketplace** — the smoothest option:

```
/plugin marketplace add PDLAB-me/Skills-For-Journalist-By-Sandeep-Amar
/plugin install doc-summariser@sandeep-amar
```

Then run `/reload-plugins` to activate it in the current session.

---

*Part of **Skills For Journalist by Sandeep Amar** — built so the fast read never costs you the
accurate one.*
