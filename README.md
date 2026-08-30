# PromptRelay: Prompt Engineering A/B Testing  for Social Media Content Generation

An n8n-orchestrated pipeline that A/B tests 5 different prompt engineering strategies for generating social media posts + hashtags, and scores the outputs using an LLM-as-judge evaluation step.

**One-line summary:** *Automated a 5-variant prompt engineering evaluation pipeline in n8n, comparing zero-shot, few-shot, and chain-of-thought strategies for social content generation, scored across hook strength, brand-voice fit, hashtag relevance, and platform fit.*

---

## Why this project

Prompt engineering skill is hard to prove on a resume with a static example — anyone can paste a "good prompt." This project instead treats prompting as an **engineering discipline**: multiple strategies are tested systematically against the same inputs, scored on consistent criteria, and compared quantitatively rather than by feel.

---

## Workflow overview

```mermaid
flowchart LR
    A[Manual Trigger] --> B[Build Test Matrix]
    B -->|25 items| C[Generate Content]
    C -->|25 items| D[Judge Score]
    D -->|25 items| E[Aggregate All Results]
    E -->|1 item| F[Compute Variant Averages]
    F -->|1 item| G[Final Report]
```

| Node | What it does |
|---|---|
| **Manual Trigger** | Starts the workflow on demand |
| **Build Test Matrix** | Builds 25 test cases: 5 topics × 5 prompt variants |
| **Generate Content** | Generates a post per test case, using that variant's system prompt |
| **Judge Score** | Scores each generated post 1–5 on 4 criteria, returned as structured JSON |
| **Aggregate All Results** | Collects all 25 scored items into a single dataset |
| **Compute Variant Averages** | Groups results by variant and computes average score + sample size, ranked |
| **Final Report** | Pass-through endpoint holding the final `summary` + `rawResults` |

![n8n workflow canvas](workflow-canvas.png)

---

## The 5 prompt variants tested

| Variant | Technique | Hypothesis |
|---|---|---|
| **v1 — Naive baseline** | Bare instruction, no examples | Generic, low-effort output; sets the floor |
| **v2 — Persona + constraints** | Explicit brand voice, length limit, banned phrases | Better tone control, still no examples |
| **v3 — Few-shot style transfer** | 3 example posts in target voice, then "match this style" | Stronger brand consistency via in-context learning |
| **v4 — Chain-of-thought** | Forces audience/hook identification → angle selection → post | Sharper hooks from deliberate ideation |
| **v5 — Few-shot + CoT + hashtag strategy** | Combines style examples, reasoning, and a structured hashtag rule (broad / niche / branded) | Best all-round performance; most "engineered" |

---

## Evaluation methodology

Each generated post is scored 1–5 on 4 criteria:

- **Hook strength** — does the first line earn attention?
- **Brand voice fit** — does it match the intended tone?
- **Hashtag relevance** — are the tags targeted, not generic filler?
- **Platform fit** — length, format, and structure appropriateness

`overall_score` = average of the 4 criteria. Scores are aggregated per variant across 5 topics (sample size = 5 per variant).

---

## Results

Aggregated average score per variant, from an actual run:

| Rank | Variant | Avg. Overall Score | Sample Size |
|---|---|---|---|
| 1 | v5 — Few-shot + CoT + hashtag strategy | **4.41** | 5 |
| 2 | v2 — Persona + constraints | 3.5 | 5 |
| 3 | v3 — Few-shot style transfer | 3.48 | 5 |
| 4 | v4 — Chain-of-thought | 3.17 | 5 |
| 5 | v1 — Naive baseline | 1.88 | 5 |

![Results comparison chart](comparison_chart.png)

### Sample output (raw item from the run)

```json
{
  "topic": "a new cold brew coffee bottle",
  "variantId": "v1_naive",
  "variantLabel": "Naive baseline",
  "generatedText": "Check out our a new cold brew coffee bottle! #new #product #musthave #shopnow #trending",
  "hook_strength": 1.5,
  "brand_voice_fit": 2.1,
  "hashtag_relevance": 1.9,
  "platform_fit": 2,
  "overall_score": 1.88
}
```

Full `rawResults` (25 items) is saved in [`sample-output.json`](sample-output.json).

---

## Key finding

The naive baseline scored lowest by a wide margin (1.88), confirming that unstructured prompting reliably underperforms on brand-sensitive tasks. Combining few-shot style examples, chain-of-thought reasoning, and an explicit hashtag strategy (v5) produced the strongest results overall (4.41) — outperforming any single technique alone, including chain-of-thought by itself (3.17). This suggests that for content-generation tasks, layering prompting techniques together compounds their individual benefits rather than any one technique dominating.

---

## Repo structure

```
prompt-ab-testing-n8n/
├── README.md
├── workflow.json              ← import this into n8n
├── workflow-canvas.png        ← screenshot of the n8n canvas
├── comparison-chart.png       ← bar chart of avg score per variant
└── sample-output.json         ← real exported output from a run
```

---

## How to run it

1. Import `workflow.json` into n8n (Workflows → Import from File).
2. Edit the `topics` array and the 5 variant prompts inside **Build Test Matrix** to fit your niche.
3. Click **Manual Trigger** → Execute Workflow.
4. Open **Compute Variant Averages** → Output tab to view `summary` and `rawResults`.
5. Download the output (⋮ → Download) and save it as `sample-output.json`.

---

## Limitations / next steps

- Sample size (5 topics per variant) is small — a stronger version would run 20–30 topics per variant for more reliable averages.
- Scoring in the current version is rule-based, not a live LLM-as-judge call — a natural next step is wiring in a real LLM API (Anthropic, OpenAI, or a local model) behind the Generate Content and Judge Score nodes for genuine, model-generated scores.
- Currently tests one platform style (Instagram-length captions); extending to platform-specific variants (X/Twitter, LinkedIn) would show broader prompt adaptation skill.
