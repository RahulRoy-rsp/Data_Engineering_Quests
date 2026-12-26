# Data Engineering Quests

A growing collection of approachable data engineering questions and answers for learning and interview preparation. Choose the route that suits you:

1. **[Author-curated pathway](pathways/career.md)** — a future collection of questions in an order chosen by the author. This pathway is not yet curated.
2. **[Data engineering pathway](pathways/data-engineering.md)** — a general curriculum from foundations to advanced topics, with the available answers linked by stage.

Both pathways can link to the same canonical answers under `topics/`, organized by subject, technology, or service. These questions are general preparation; they do **not** imply that the author used every concept or feature.

## How to use an answer

Each question offers two ways to learn:

- **Interview-ready answer:** a focused but complete explanation with a relatable example and an important trade-off.
- **Detailed explanation:** a friendlier, deeper walkthrough with a worked example, practical considerations, and further reading when available.

Read either version or both, depending on the depth you need. Examples are illustrative, not descriptions of a real project.

## Add a question

In Claude Code, open this repository and invoke the project skill with one or more questions:

```text
/de-quest What is the difference between partitioning and clustering in a data warehouse?
```

The skill searches for related answers, improves or creates a canonical Q&A, and updates the relevant learning pathway. You do not need to share project details. The author may provide a link to a separate private repository; if added, it will be labeled as restricted and may not be accessible to all readers.

The skill lives in `.claude/skills/de-quest/SKILL.md`. Use `/skills` to check that it is available; if a newly created skill does not appear, try `/reload-skills`. See the [contributing guidelines](CONTRIBUTING.md) for editorial conventions.
