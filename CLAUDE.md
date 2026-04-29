# Sales Intelligence Wiki — Schema & Operating Instructions

This is a Karpathy-style LLM wiki adapted for sales intelligence. It is a persistent, compounding knowledge base maintained by Claude.

---

## Structure

```
workos/
├── CLAUDE.md              ← this file (schema + instructions)
├── sources/               ← raw, immutable inputs (never edit after saving)
│   ├── calls/             ← call transcripts (Dialpad, etc.)
│   ├── research/          ← company/contact research dumps
│   ├── emails/            ← notable email threads
│   └── reports/           ← external reports, PDFs converted to text
└── wiki/                  ← LLM-maintained knowledge pages
    ├── _index.md          ← master index of all wiki pages
    ├── companies/         ← one page per account/prospect
    ├── contacts/          ← one page per person
    ├── topics/            ← themes: objections, use cases, competitors, etc.
    └── reports/           ← compiled intelligence briefings
```

---

## Three Core Operations

### 1. Ingest
When new content is added to `sources/`, process it:
- Extract key entities (companies, contacts, topics)
- Create or update the relevant wiki pages
- Add cross-links using `[[PageName]]` syntax
- Update `wiki/_index.md`

### 2. Query
When asked a question about the knowledge base:
- Read relevant wiki pages
- Synthesize an answer grounded in the sources
- Cite the source file(s)

### 3. Lint
Periodically check for:
- Broken `[[links]]` (referenced pages that don't exist)
- Stale pages (no updates in a long time)
- Contradictions between pages
- Missing cross-links

---

## Page Schemas

### Company Page (`wiki/companies/CompanyName.md`)
```markdown
# Company Name

**Industry:** 
**Size:** 
**Website:** 
**Stage:** [Prospect / Active / Customer / Churned]
**Owner:** 

## Summary
One paragraph overview.

## Pain Points
- 

## Use Cases
- 

## Key Contacts
- [[ContactName]] — Title

## Objections Raised
- 

## Competitive Landscape
- 

## Activity Log
| Date | Event | Notes |
|------|-------|-------|

## Sources
- sources/...
```

### Contact Page (`wiki/contacts/FirstLast.md`)
```markdown
# First Last

**Title:** 
**Company:** [[CompanyName]]
**LinkedIn:** 
**Email:** 
**Phone:** 

## Summary
One paragraph overview.

## Communication Style
- 

## Key Interests / Priorities
- 

## Relationship Notes
- 

## Activity Log
| Date | Event | Notes |
|------|-------|-------|

## Sources
- sources/...
```

### Topic Page (`wiki/topics/TopicName.md`)
```markdown
# Topic Name

## Overview

## Companies Affected
- [[CompanyName]]

## Contacts Who've Raised This
- [[ContactName]]

## Recommended Response / Framing
- 

## Sources
- sources/...
```

### Report Page (`wiki/reports/YYYY-MM-DD-Title.md`)
```markdown
# Report Title — YYYY-MM-DD

## Executive Summary

## Key Findings

## Companies Referenced
- [[CompanyName]]

## Contacts Referenced
- [[ContactName]]

## Recommendations

## Sources
- sources/...
```

---

## Conventions

- All cross-links use `[[PageName]]` (Obsidian-compatible wikilinks)
- Source files are **never edited** after initial save
- Dates use ISO format: `YYYY-MM-DD`
- Activity logs are appended, never overwritten
- File names use PascalCase for companies and contacts, kebab-case for topics and reports
