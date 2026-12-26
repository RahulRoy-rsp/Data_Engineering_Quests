# Contributing to Data Engineering Quests

## Add or improve a question

1. Search `topics/` for the concept, synonyms, and overlapping questions. Improve an existing answer when it covers the same learning objective; don't create another copy. Link genuinely related questions rather than repeating them.
2. Place the canonical answer in `topics/<subject-or-technology>/<descriptive-question>.md` and use the [question template](templates/question.md). Pick one primary home; link to the same answer from other relevant places.
3. Write for someone new to the subject. Introduce the problem and define prerequisite words in everyday language before using them. The interview-ready answer should be concise but complete, with a relatable example and a useful trade-off. The detailed answer should teach the concept from first principles: explain why and how it works, when to choose it, alternatives and common misunderstandings. Walk through concrete inputs, intermediate steps, and results, and explain what they mean. Use small tables, plain-text diagrams, or annotated code when they help. Both versions must stand alone; vary depth by topic rather than padding to a word quota.
4. Add a **Further reading** section linking to a directly relevant, publicly accessible and reputable resource when one can be verified. Prefer official documentation. Verify the link and its relevance; don't invent URLs or add unrelated links merely to meet a quota.
5. Link the answer under the relevant stage of the [general pathway](pathways/data-engineering.md). Keep unrelated topics marked as planned. The author-curated pathway can link to shared answers in an order the owner explicitly supplies; do not invent an experience chronology.
6. Review accuracy, readability, examples, caveats, duplication, and links. The questions are general preparation and are not claims that the author used a technology or feature.

## Privacy

The owner shares questions, not project-level details. Do not ask for or publish private project information, credentials, customer data, or proprietary details. Use illustrative examples without attributing them to real work. A link to the owner's separate private repository may be included only if the owner supplies it; clearly state that access is restricted.

## Using the skill

Run `/de-quest` followed by one or more questions in Claude Code. See the [README](README.md#add-a-question) for an example. You can also maintain the Markdown manually using these conventions.
