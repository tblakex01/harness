# Skill Testing and Iteration Guide

Use this guide to verify generated skills and refine them over time. It expands on Phase 6 in `SKILL.md`.

---

## Table of Contents

1. Test framework overview
2. Writing test prompts
3. With-skill vs baseline execution
4. Assertion-based scoring
5. Specialist evaluators
6. Iteration loop
7. Trigger verification
8. Workspace layout

---

## 1. Test framework overview

Combine qualitative and quantitative evaluation.

| Evaluation type | Method | Best for |
|---|---|---|
| Qualitative | Human review of the output | Style, design, creative quality |
| Quantitative | Assertion-based scoring | File generation, extraction, transformation, code generation |

The core loop is:

`write -> execute -> evaluate -> improve -> retest`

---

## 2. Writing test prompts

Test prompts should sound like real user requests, not synthetic placeholders.

Weak:

```text
Process this PDF
Extract the data
Create a chart
```

Better:

```text
In Downloads, open 'Q4_revenue_final_v2.xlsx', add a profit-margin column from
revenue and cost, then sort descending by profit margin.
```

```text
Extract the table from page 3 of this PDF into CSV. The header spans two rows:
the first row is category labels and the second row contains the real field
names.
```

### Coverage guidance

Start with 2-3 prompts per skill:
- one core use case,
- one edge case,
- optionally one compound task.

Vary tone and explicitness:
- formal vs casual,
- explicit vs implied file type,
- simple vs multi-step,
- include occasional typos or shorthand.

---

## 3. With-skill vs baseline execution

For each test prompt, compare two executions:

**With-skill**
- same prompt,
- target skill available,
- outputs written to `_workspace/iteration-N/eval-name/with_skill/outputs/`

**Baseline**
- same prompt,
- no skill,
- outputs written to `_workspace/iteration-N/eval-name/without_skill/outputs/`

### Baseline choice

| Situation | Baseline |
|---|---|
| New skill | Same prompt without the skill |
| Improved skill | Snapshot of the previous version |

### Timing capture

When an agent finishes, capture:

```json
{
  "total_tokens": 84852,
  "duration_ms": 23332,
  "total_duration_seconds": 23.3
}
```

Store this immediately. It may not be available later.

---

## 4. Assertion-based scoring

### 4-1. Good assertions

Assertions should:
- be objectively pass/fail,
- clearly describe what they check,
- test the skill’s actual value.

Bad assertions:
- "output exists"
- "the result is good"

### 4-2. Automate where possible

If an assertion can be checked with code, do that instead of manual review. It is faster, repeatable, and easier to compare across iterations.

### 4-3. Remove non-discriminating assertions

If both with-skill and baseline pass an assertion 100% of the time, it is not measuring the skill’s differentiated value. Replace it with something harder or more specific.

### 4-4. Scoring schema

```json
{
  "expectations": [
    {
      "text": "profit_margin_pct column exists",
      "passed": true,
      "evidence": "Verified column E in output workbook"
    },
    {
      "text": "rows are sorted descending by profit margin",
      "passed": false,
      "evidence": "Original row order was preserved"
    }
  ],
  "summary": {
    "passed": 1,
    "failed": 1,
    "total": 2,
    "pass_rate": 0.5
  }
}
```

---

## 5. Specialist evaluators

Dedicated evaluation roles improve signal.

### 5-1. Grader

Responsibilities:
- decide pass/fail per assertion,
- provide evidence,
- extract verifiable claims from the output,
- critique the evaluation design itself when assertions are too weak or ambiguous.

### 5-2. Comparator

Blindly compare output A vs output B without knowing which used the skill.

Best when:
- you want to validate whether the new version is actually better,
- objective assertions are not enough.

Evaluate:
- content quality,
- structure and usability,
- overall preference.

### 5-3. Analyzer

Analyze benchmark patterns such as:
- non-discriminating assertions,
- high-variance test cases,
- quality vs time/token tradeoffs.

---

## 6. Iteration loop

### 6-1. Collect feedback

Show the result to the user and gather feedback. Empty feedback counts as "no obvious issues."

### 6-2. Improvement rules

1. Generalize the feedback. Do not patch only the exact test case.
2. Remove instructions that create busywork without value.
3. Capture the why behind the feedback and encode it.
4. Bundle repeated helper logic into `scripts/`.

### 6-3. Iteration procedure

```text
1. Edit the skill
2. Rerun every test case in iteration-N+1/
3. Compare against the previous iteration
4. Collect feedback
5. Repeat until quality stabilizes
```

### 6-4. Draft then review

Do not expect the first rewrite to be final. Draft, reread with fresh eyes, then tighten it.

Stop when:
- the user is satisfied,
- feedback is empty,
- or further edits no longer produce meaningful improvement.

---

## 7. Trigger verification

### 7-1. Build eval queries

Create 20 trigger queries:
- 10 **should-trigger**
- 10 **should-not-trigger**

**Quality bar**
- real-user phrasing,
- concrete detail,
- variation in tone and length,
- emphasis on boundary cases instead of obvious cases.

**Should-trigger cases**
- different phrasings of the same intent,
- implicit references where the skill should still win,
- less common but valid use cases,
- competitive cases where this skill should beat neighboring skills.

**Should-not-trigger cases**
- focus on near misses,
- do not waste time on obviously irrelevant prompts,
- use ambiguous or overlapping contexts where boundary conditions matter.

### 7-2. Check collisions with existing skills

1. Gather the descriptions of existing skills.
2. Test whether your should-trigger prompts accidentally route elsewhere.
3. If they do, sharpen the new description’s boundary conditions.

### 7-3. Optional automated optimization

When trigger accuracy needs further tuning:
1. Split the 20 queries into Train (60%) and Test (40%).
2. Measure current trigger accuracy.
3. Generate improved descriptions from failures.
4. Select using the **test** set, not the train set.
5. Cap the loop at five rounds.

This is expensive. Use it late in the process.

---

## 8. Workspace layout

```text
{skill-name}-workspace/
├── iteration-1/
│   ├── eval-descriptive-name-1/
│   │   ├── eval_metadata.json
│   │   ├── with_skill/
│   │   │   ├── outputs/
│   │   │   ├── timing.json
│   │   │   └── grading.json
│   │   └── without_skill/
│   │       ├── outputs/
│   │       ├── timing.json
│   │       └── grading.json
│   └── benchmark.json
├── iteration-2/
└── evals/
    └── evals.json
```

Rules:
- use descriptive eval directory names, not bare numbers,
- preserve every iteration,
- never delete `_workspace/` artifacts that may be useful for audit.
