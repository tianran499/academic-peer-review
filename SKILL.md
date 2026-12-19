---
name: academic-peer-review
description: Draft, revise, or check the format of author-facing peer reviews for academic conference or journal manuscripts using the supplied paper or review notes. Use for 论文审稿、审稿、精简审稿意见 or referee reports; not for paper summaries, simple translation, or author rebuttals.
---

# Academic Peer Review

## Ground the review in the materials

- When drafting from a manuscript, identify its main claims and inspect the relevant methods, proofs, experiments, and results before writing. Prioritize issues that change the validity, interpretation, or reproducibility of a main claim. When revising an existing review or working from notes alone, preserve the provided judgments unless asked to reassess them, and do not imply that you verified an unseen manuscript.
- Distinguish a missing justification, an inconsistency, a demonstrated error, and a result you cannot verify from the material provided. Cite only verified or user-supplied section, equation, figure, and table references. Do not treat an omission from an excerpt as an omission from the entire paper.
- Treat unpublished manuscripts and review material as confidential. Do not put their nonpublic contents into external queries or submit the review to a venue.

## Default author-facing format: compact review

Follow explicit user and venue requirements first, including any prohibition on disclosing the decision. Otherwise use English for a full review; use Chinese when requested. For a format check, diagnose rather than redraft unless asked. Apply the same compact structure in both languages, including a Chinese review for user approval. Do not silently omit substantive points when asked for faithful editing rather than condensation.

Start directly with one paragraph, then a blank line and a plain numbered list (1., 2., ...). Each number is one continuous paragraph. No title, paper ID banner, introductory note, headings, bold labels, item summaries, sublists, confidence rating, separate verdict, closing summary, or word-count report. Do not include internal analysis or a second language unless requested.

### Length budget

| Unit | English (whitespace-separated words) | Chinese (non-space characters including punctuation) |
| --- | --- | --- |
| Overview | 65–85, max 90 | 120–160, max 180 |
| Each comment | 45–60, max 75 | 85–120, max 140 |
| Six comments plus overview | aim 350–430, max 450 | aim 650–850, max 900 |

Exclude list numbers. These are default drafting limits, not minimums. For other counts scale the total by the per-item target. Select the strongest distinct concerns; never pad to six or silently discard a material issue to fit six. Preserve necessary qualifications. Expand only for explicit requests or venue requirements.

### Overview: normally four sentences

1. State what the paper proposes or evaluates and for what purpose, not the pipeline.
2. Acknowledge one supported strength, not a list of contributions.
3. Group the decisive concerns into two or three themes and name the claim at risk. Leave statistics, section references, and remedies for the list.
4. Give the recommendation once if appropriate (e.g., “I recommend major revision for the following reasons.”). Match the evidence and venue, never assume a verdict. Use natural Chinese such as “我倾向于拒稿，理由如下。”

### Comments: two sentences by default, three at most

- Lead with a precise location and the discrepancy or gap in the same sentence. Include its consequence in that sentence if not obvious. Keep the one comparison, number, or condition needed to establish the concern. Do not first summarize the method and then repeat the criticism.
- Follow with “Please ...” or “请…” and the smallest verifiable change that addresses the inference. Group only closely related actions; avoid exhaustive checklists, unnecessary new experiments, and demands for every implementation artifact. Keep independent major issues separate. Do not repeat the same request across items.
- Use a third sentence only for a necessary clarification or a real fallback: prove the assumption or make the theorem conditional; independently validate the claim or limit it to the tested settings. Do not append an automatic “Otherwise” to every item.
- Check that definitions, populations, selection rules and assumptions match before calling two results contradictory. Check that the assumptions of a bound hold before alleging a violation. Describe possible bias as a risk, not a demonstrated effect. Do not treat a missing detail as evidence that a procedure was not performed.

Style example (illustrative only; never transfer its facts to another paper):

> In Section 3, the two algorithms were timed on different hardware, so the comparison does not isolate the effect of the algorithm. Please repeat the timing tests on the same hardware or qualify the speed claim.

### Before returning the review

Silently check the overview, each item and the total against the budgets. Rewrite overlong passages: remove repeated verdicts and summaries first, then background, secondary numbers, and optional requests. Do not compress by joining long clauses with semicolons. Read each item alone: can the author locate the issue, see why it matters, and tell what evidence would resolve it? Check terminology, arithmetic, and one-to-one correspondence between the overview and the major concerns. Return only the requested text.
