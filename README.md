# Claude Architect – Professional — quizmill practice pack

**Unofficial** practice question bank for the **Claude Certified Architect –
Professional (CCAR-P)** exam — the top tier of Anthropic's 2026 certification
program. Not affiliated with or endorsed by Anthropic.

This is a learning pack for [quizmill](https://github.com/quizmill/quizmill).
The pack is pure JSON; the engine turns it into an installable, offline-first
practice app.

## What's in it

- **187 original questions** — 151 single-answer and 36 "select TWO" items,
  written against the objectives in Anthropic's public exam guide
  ([v1.0, July 2026](https://everpath-course-content.s3-accelerate.amazonaws.com/instructor%2F6nizmqk8tpzpfjvt6qmmav7rh%2Fpublic%2F1783542810%2FClaude+Certified+Architect+%E2%80%93+Professional+Exam+Guide.pdf))
  and Anthropic's public docs. Every question has a rationale that says
  why the answer is right and why each distractor is wrong; the second
  hundred also carry a one-line verdict on each option.
- **Blueprint weighting** — the manifest carries the domain weights of the
  [guide in effect from 7 December 2026](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf)
  (v1.1), so the engine's readiness estimate is weighted the way the
  current exam is, and the bank's domain split is within a point of those
  weights. See [What changed on 7 December 2026](#what-changed-on-7-december-2026).
- **24 concept cards** — one per objective cluster, shown after a wrong
  answer. Every bank question links to one.
- **One practice paper** — Matthew Purcell's CCAR-P practice set,
  second edition: all 63 questions (30 single-answer, 13 "choose two" and
  20 matching), in his order, with his answer keys and rationales
  (CC BY-NC 4.0, see below). It follows the earlier guide (v1.0), whose
  exam had 63 items.

| Domain | Weight | Questions |
|---|---|---|
| Solution Design and Architecture | 18% | 34 |
| Claude Models, Prompting, and Context Engineering | 13% | 26 |
| Integration | 21% | 38 |
| Evaluation, Testing, and Optimization | 17% | 33 |
| Governance, Safety, and Risk Management | 16% | 28 |
| Stakeholder Communication and Lifecycle Management | 7% | 14 |
| Developer Productivity and Operational Enablement | 8% | 14 |

The real exam has 70 items (60 scored, 10 unscored and not identified),
120 minutes, and a scaled pass mark of 720 on a 100–1,000 scale; the
manifest's `exam` block records this so the app can show an estimate (raw
accuracy, not the scaled score).

## What changed on 7 December 2026

Anthropic's exam guide v1.1 applies to every sitting from 7 December 2026.
Against v1.0 it keeps the seven domains and moves their weights:

| Domain | v1.0 | v1.1 |
|---|---|---|
| Solution Design and Architecture | 17% | 18% |
| Claude Models, Prompting, and Context Engineering | 13% | 13% |
| Integration | 19% | 21% |
| Evaluation, Testing, and Optimization | 16% | 17% |
| Governance, Safety, and Risk Management | 14% | 16% |
| Stakeholder Communication and Lifecycle Management | 14% | 7% |
| Developer Productivity and Operational Enablement | 7% | 8% |

The exam goes from 63 items to 70, of which 60 are scored; the time limit
and the pass mark are unchanged. The guide now lists 39 skills, each
written as a judgement on a scenario, and describes the items as
scenario-based multiple choice.

What this pack did about it:

- The manifest carries the v1.1 weights, domain names and item count.
- Stakeholder Communication and Lifecycle Management is now three skills
  (unsupportable commitments in requirements and SLAs, architecture
  decision records, operational handoff completeness) at half its former
  weight. The bank keeps the 14 questions closest to those skills and
  retires 13 that tested material the guide no longer lists, such as
  naming a lifecycle phase. The model-deprecation question moved to
  Evaluation, Testing, and Optimization, where v1.1 puts model version
  migration; it keeps its id so practice history stays attached.
- Still to write: questions on the skills v1.1 names for the first time
  (deployment surface and agent runtime selection, production reliability
  controls, LLM-as-judge design and bias, prompt injection surface and
  controls, risk ranking, packaging Claude Code workflows as plugins).
  [docs/coverage.md](docs/coverage.md#exam-guide-v11-2026-12-07) lists
  them by domain.

## Run it

```
npx quizmill run quizmill/pack-claude-cert-pro
```

or from a clone of the engine:

```
git clone https://github.com/quizmill/quizmill
cd quizmill && npm install
npm run pack:use /path/to/pack-claude-cert-pro
npm run dev
```

## Checking the bank

Two checks, run from the pack root:

```
npx quizmill validate .          # schema + cross-reference checks (engine)
python3 scripts/check-bank.py    # curation checks (this repo)
```

The curation script guards against the things a test-wise candidate
exploits rather than knowledge: the correct option being the longest
(or the shortest),
one letter dominating, absolute wording only in distractors, and
explanations that do not discuss the distractors. It also checks the
domain split against the manifest weights (within three points). It checks the original bank
only, and fails if an original stem tracks the Purcell paper.

## Sources & attribution

The 187 bank questions are original; see [NOTICE.md](NOTICE.md) and
[docs/provenance.md](docs/provenance.md).

The paper **"CCAR-P practice exam"** (`purcell-ccar-p`, 63
questions) is Matthew Purcell's practice set, second edition, licensed
**CC BY-NC 4.0** and **excluded from the MIT licence**. Credit, licence and
the list of changes are in [NOTICE.md](NOTICE.md#matthew-purcell--ccar-p-practice-question-set-second-edition-paper-purcell-ccar-p).
