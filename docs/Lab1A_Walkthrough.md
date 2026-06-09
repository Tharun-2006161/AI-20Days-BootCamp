# Day 1 — Lab 1A: AI Playground

## Goal

Compare four AI tools:
- ChatGPT
- Claude
- Gemini
- Perplexity

across three different tasks:

1. Summarization
2. Coding
3. Reasoning

---

## Task 1: Summarization

Prompt:

"Summarise the given article in 5 bullet points. Each bullet should contain at most 15 words."

Evaluate:
- Faithfulness
- Structure
- Brevity

---

## Task 2: Coding

Prompt:

"Write a Python function score_resume_against_jd(resume_text: str, jd_text: str) -> dict"

Requirements:
- Standard library only
- Return:
  - score
  - reasoning
  - missing_skills

Evaluate:
- Correctness
- Readability
- Constraint adherence

---

## Task 3: Reasoning

Prompt:

Three students leave the hostel at different times. Determine whether the third student reaches class on time.

Expected Answer:
- Student 1 leaves at 7:00 AM
- Student 2 leaves at 7:30 AM
- Student 3 leaves at 7:45 AM
- Walk time = 25 minutes
- Arrival = 8:10 AM
- Class starts = 8:30 AM

Result:
Student arrives 20 minutes early.

---

## Final Verdict

| Tool | Task 1 | Task 2 | Task 3 |
|--------|--------|--------|--------|
| ChatGPT | 4 | 4 | 4 |
| Claude | 5 | 4 | 5 |
| Gemini | 4 | 3 | 3 |
| Perplexity | 4 | 3 | 2 |

### Conclusions

- ChatGPT is the best all-rounder.
- Claude excels at writing and reasoning.
- Perplexity is best for verification and citations.