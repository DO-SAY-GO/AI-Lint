# AI Lint — Index

This is the doctrine layer for this repository.

For `.flx` work, start with the [Freelang language pack](FREELANG.md):
24 principles, 24 rejects, a focused checklist and grounding in current
Freelang/BrowserBox code and recent changes. JavaScript keeps its existing
language doctrine. Mixed-language changes consult each relevant pack.

## Quick start for agents

1. Read `PHILOSOPHY.md` — the governing principles
2. Read `doctrine/architecture.md` — complexity management (preview)
3. Read the relevant language doctrine: [JavaScript](doctrine/languages/javascript.md) or [Freelang](doctrine/languages/freelang.md)
4. Read `rejects/architecture.md` — architectural anti-patterns (preview)
5. Read the corresponding rejects: [JavaScript](rejects/languages/javascript.md) or [Freelang](rejects/languages/freelang.md)
6. Follow the override protocol if you need to break a rule
7. For Freelang, apply [its checklist](checklists/freelang.md) and consult
   [the source/evidence map](grounding/freelang.md) for the affected boundary

---

## File map

```
.ai-lint/
├── PHILOSOPHY.md          # Core doctrine (read first)
├── CHECKLIST.md           # Quick pre-code scan
├── INDEX.md               # This file
├── FREELANG.md            # Freelang pack scope, mental model and integration
├── checklists/
│   └── freelang.md        # Focused .flx review checklist
├── grounding/
│   └── freelang.md        # Source contracts, witnesses and recent changes
│
├── doctrine/
│   ├── architecture.md    # Complexity management (6 of 10 - preview)
│   ├── languages/
│   │   ├── javascript.md  # JS doctrine (7 of 20 - sample)
│   │   └── freelang.md    # Freelang doctrine (24 principles)
│   └── security.md        # Security doctrine (full)
│
├── rejects/
│   ├── architecture.md    # Architectural anti-patterns (6 of 10 - preview)
│   ├── languages/
│   │   ├── javascript.md  # JS rejects (6 of 19 - sample)
│   │   └── freelang.md    # Freelang rejects (24 patterns)
│   └── security.md        # Security rejects (full)
│
├── overrides/
│   └── OVERRIDE-PROTOCOL.md
│
└── wiring/
    ├── AGENTS.md          # For Cursor
    ├── CLAUDE.md          # For Claude
    ├── COPILOT.md         # For GitHub Copilot
    └── AI_INSTRUCTIONS.md # Generic
```

---

## Authority order

When rules conflict, apply this precedence:

User instructions and this repository's `AGENTS.md` remain authoritative.
The order below applies within the relevant doctrine's scope. For Freelang,
use [the pack's scope and semantic boundaries](FREELANG.md) when translating
general architecture examples into actual language constructs.

1. **Rejects** (strongest)
2. **Architecture doctrine** (complexity, state management)
3. **Framework doctrine** (not in free edition)
4. **Language doctrine**
5. **Core philosophy**
6. **Generic best practices** (weakest)

---

## Want full coverage?

This free edition includes JavaScript and architecture previews.

Full packs (self-contained ZIPs including full Architecture 15+11, Debugging 8+12, Refactoring 10, Cross-Cutting 6, and Security exhibits):
- **App Pack** ($49 Personal / $299 Company): JavaScript (20+19), Node.js (20+18), Python (20+18), Java (20+20), Django (doctrine + 10 rejects + exhibits), Spring (doctrine + 10 rejects + exhibits)
- **Systems Pack** ($49 Personal / $299 Company): Go (20+20), Rust (27+21), C (20+18), C++ (20+18), Assembly (20+15)
- **Bundle** ($79 Personal / $499 Company): App Pack + Systems Pack in one self-contained ZIP

→ [ai-lint.dosaygo.com](https://ai-lint.dosaygo.com/?src=github-readme) ([Company Bundle $499](https://ai-lint.dosaygo.com/buy/bundle?license=company&src=github-readme) · [Personal Bundle $79](https://ai-lint.dosaygo.com/buy/bundle?src=github-readme))
