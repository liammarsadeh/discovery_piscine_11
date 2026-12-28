# SKILLS.md — Communications

## Persona Combination

The HR example keeps the information in predictable fields, while the journalist example makes the invitation more natural and concrete. The rigid candidate-summary labels conflict with a job advertisement's need for an engaging opening and closing. The combined example preserves the fields while making the language more direct, but the labels still need adapting to job postings.

In the combined example, the HR field structure takes priority over the journalist's free-form style.

*These observations refer to the illustrative examples in README.md; independent browser trials are still required.*

## Instruction Hierarchy

The revised prompt gives factual accuracy and the five-line structure explicit priority over expressive wording. This makes the trade-off predictable when an engaging sentence would otherwise cause the posting to exceed its limit.

Structure and factual accuracy should take priority because an attractive posting is not useful if it misstates the role or omits essential requirements.

## First Posting

I chose the earlier journalist system prompt and headline example because they demonstrate direct, concrete writing without hype.

The generated posting emphasizes ownership and responsibility while keeping the required HR structure and job details. It reflects the intended voice, although I did not run a separate description-only comparison to isolate the effect of the style reference.

## Publish It

**Language reflection:** I was surprised that the Arabic versions retained the same field order, required and optional skills, and direct invitation to apply across all three roles. However, some English terms remained untranslated and several phrases sounded literal, showing that the structure held more reliably than the naturalness and completeness of the localization.

**3 tips for consistent content across different inputs:**
1. Specify a fixed output order and clear priority rules so the model knows what must remain unchanged when style and structure compete.
2. Give a concrete voice reference and require the model to ground its wording in each brief; never let the example introduce unrelated facts.
3. Define how to handle missing details, optional skills and translation, then compare the actual outputs against the source briefs instead of trusting the format alone.
