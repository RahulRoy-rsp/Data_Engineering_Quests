---
name: de-quest
description: Turn data engineering preparation questions into approachable, example-rich interview Q&A and link them into the learning pathways.
argument-hint: "[one or more preparation questions]"
---

# Data Engineering Quest

User input: $ARGUMENTS

Help grow this public, general-purpose data engineering question bank. Follow `CONTRIBUTING.md` and `templates/question.md`; inspect the current pathways and existing topic files before changing them. If no question is supplied, ask for a question—not project details.

## Workflow

1. Identify each distinct question and learning objective. Treat questions as preparation, not evidence that the author used a technology or feature. Never ask for or publish project-level details. Do not invent experience, chronology, or outcomes.
2. Search `topics/` for each concept, synonyms, and likely technology names. Read plausible matches. Improve an existing canonical answer instead of duplicating it; retain existing filenames and links. Separate genuinely different learning objectives and cross-link when useful.
3. Write for someone encountering the topic for the first time. Explain the problem and why it matters, and define essential prerequisite terms in everyday language before using them. For example, explain terms such as row, schema, API, source, target, partition, retry, or grain when they are relevant. Avoid unexplained acronyms. Keep the **Interview-ready answer** concise enough to say aloud, but complete enough to explain the idea, why it matters, a relatable example, and an important trade-off. Make the **Detailed explanation** substantially richer. Explain how the idea works, when to choose it, alternatives, practical trade-offs, and common misunderstandings. Walk through a concrete example with clear inputs, intermediate steps, and results; explain what the result means. Use small tables, plain-text diagrams, or annotated code where helpful. An everyday analogy can introduce an idea, but distinguish it from the actual technical mechanism. Both answer levels must stand alone and include an example. Reuse a scenario when it helps readers connect the two versions, but don't simply repeat the summary. Match the depth to the question without unnecessary filler or a fixed word count.
4. Add a **Further reading** section with at least one directly relevant, public, reliable source when a suitable link can be verified. Prefer official product/language documentation and reputable educational material. Check that each source supports the relevant claim; do not invent URLs, claim an unchecked link was verified, or link a generic page just to fill a quota. Mention in your final summary if suitable sources could not be verified.
5. Update the relevant stage of `pathways/data-engineering.md` with relative links and retain planned topics. Do not imply an entire stage is complete because one question was added. The author-curated pathway may link to the same answers only in an order explicitly supplied by the owner; never invent a chronological journey. A link to the owner's separate private repository may be added only if the owner supplies the URL, and must clearly say that access is restricted. Do not request private project details.
6. Check every requested question is covered, both answer sections have useful examples and trade-offs, links resolve, and the writing is readable. Summarize what was added or improved and report any source-verification limits. Do not silently overwrite unrelated work.


## Working method

Work through questions sequentially in the current session. Do not launch parallel agents or workflows. For a large batch, divide the work into manageable topic groups, but process and verify each group one at a time.
Preserve existing canonical files, update shared pathway links as needed, and check coverage, accuracy, examples, and links before reporting completion.

## Privacy and accuracy

Do not write secrets, customer data, internal identifiers, confidential details, or claims about the author's work into the repository. Examples are illustrative, not descriptions of real projects. Distinguish general principles from service-specific behavior and verify version-sensitive claims against authoritative sources. Never infer dates, technologies, responsibilities, or project history from a question.
