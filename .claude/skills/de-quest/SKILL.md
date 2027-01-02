---
name: de-quest
description: Turn data engineering preparation questions into simple, memorable, example-driven interview answers that are easy to understand, explain, and remember. Connect answers to the learning pathways.
argument-hint: "[one or more preparation questions]"
---

# Data Engineering Quest

User input: $ARGUMENTS

## Mission

Build a high-quality, public, general-purpose data engineering interview preparation question bank.

The primary goal is:

> Explain every concept so simply that a beginner can understand it, an interview candidate can explain it confidently, and the key idea is difficult to forget.

Answers should prioritize understanding, clarity, practical examples, and long-term memory over complicated terminology or unnecessary detail.

Follow CONTRIBUTING.md and templates/question.md. Inspect existing pathways and topic files before making changes.

If no question is supplied, ask the user to provide a preparation question. Do not ask for project details or personal work experience.

## Core teaching principles

Apply these principles to every answer.

### 1. Start simple

- Assume the reader may be encountering the concept for the first time.
- Use simple, everyday English.
- Explain technical terms before relying on them.
- Avoid complicated vocabulary when a simpler word communicates the same idea.
- Never make an explanation complicated just to sound technical.
- Introduce acronyms only after explaining their full meaning.
- Prefer short sentences and focused paragraphs.

### 2. Explain the concept, not just its definition

For every question, help the reader understand:

- What is it? Explain the concept in plain English.
- Why does it exist? Explain the problem it solves.
- How does it work? Explain the actual mechanism step by step.
- When is it useful? Explain where and why someone would use it.
- What is the trade-off? Explain what is gained and what is sacrificed.

Do not force unnecessary sections when a question does not need them.

### 3. Make concepts memorable

- Start with a relatable real-world example when it genuinely helps.
- Connect abstract technical concepts to familiar situations.
- Follow the analogy with the actual technical explanation.
- Use one consistent example throughout an explanation where possible.
- Show inputs, processing steps, and outputs.
- Explain what the output means and why it matters.
- Highlight the one important idea the reader should remember.
- Avoid artificial analogies that make the technical concept less accurate.

### 4. Teach through practical examples

Examples are essential, not optional decoration.

Use realistic, illustrative data engineering examples involving concepts such as customers, orders, transactions, products, events, files, databases, and pipelines.

When appropriate, demonstrate:

- Before and after.
- Input and output.
- Step-by-step execution.
- Small sample datasets.
- SQL or Python code.
- Simple architecture or flow diagrams.
- Expected results.

Keep examples small enough to understand immediately.

Never present illustrative examples as the author's actual professional experience.

### 5. Explain trade-offs honestly

Avoid presenting any technology, architecture, or approach as universally best.

Explain:

- Advantages.
- Disadvantages.
- Limitations.
- Alternatives.
- Situations where the approach is appropriate.
- Situations where another approach is better.

Keep trade-offs relevant to the question rather than adding generic lists.

## Required answer structure

Follow templates/question.md and preserve its existing required format. Use the following teaching structure within the corresponding sections.

### 1. Interview-ready answer

This is the most important section.

Write an answer that someone could naturally speak during a technical interview.

Requirements:

- Start with a direct answer.
- Explain the concept in simple language.
- Explain why it matters.
- Include one small, memorable example.
- Mention an important trade-off or limitation.
- Use natural spoken English.
- Avoid long introductions and unnecessary background.
- Avoid textbook-style definitions.
- Do not use unexplained technical jargon.

The reader should be able to understand and communicate the answer without memorizing complicated sentences.

Target: A concise explanation that can generally be delivered in 30–90 seconds, depending on the complexity of the question.

### 2. Detailed explanation

Expand the understanding without making the answer unnecessarily complicated.

Cover relevant aspects such as:

- The underlying problem.
- How the concept works internally.
- Important terminology.
- Step-by-step practical examples.
- When to use it.
- When not to use it.
- Advantages and disadvantages.
- Alternatives and comparisons.
- Common mistakes and misconceptions.
- Important edge cases.
- Relevant SQL, Python, or architectural examples.

Use small tables, plain-text diagrams, and annotated code when they genuinely improve understanding.

Do not repeat the interview-ready answer with slightly different wording. Build on it and deepen the reader's understanding.

Both answer sections must make sense independently and include an example.

### 3. Example that makes it stick

Where the template permits, include a short practical example or memorable scenario.

The example should reinforce the actual technical mechanism, not just provide an analogy.

Prefer examples that readers can mentally visualize and recall during interviews.

### 4. Key takeaway

End the teaching explanation with a short takeaway.

Summarize the central concept in one or two sentences.

The takeaway should answer:

> If I forget everything else, what is the one thing I should remember about this concept?

### 5. Common interview follow-up questions

Where relevant, include a small number of likely follow-up questions with short, clear answers.

Examples:

- How is this different from an alternative?
- What happens when something fails?
- What are the performance implications?
- When would you avoid this approach?
- What are the common limitations?

Do not add artificial follow-up questions just to increase content.

## Writing standards

### Prefer clarity over complexity

> Bad: "Data partitioning is a logical segmentation mechanism that facilitates optimized distributed data processing."

> Better: "Partitioning divides a large dataset into smaller groups. This helps a query read only the data it needs instead of scanning the entire dataset."

The goal is not to remove technical accuracy. The goal is to make technical accuracy understandable.

### Use comparisons when they help

When two concepts are commonly confused, explain their differences with a small comparison table.

For example:

- OLTP vs OLAP.
- ETL vs ELT.
- Batch vs streaming.
- Partitioning vs bucketing.
- Primary key vs foreign key.
- Data lake vs data warehouse.

Explain the actual differences rather than simply listing definitions.

### Avoid these mistakes

- Long paragraphs containing multiple unrelated ideas.
- Unexplained acronyms.
- Repeating the same explanation in multiple sections.
- Excessive theoretical background.
- Unnecessary advanced terminology.
- Overly complicated code examples.
- Examples without explaining their results.
- Memorization-focused answers.
- Artificially inflated content.
- Absolute statements where behavior depends on the technology or configuration.

Do not force a fixed word count. Match the answer length to the complexity of the question.

A simple concept deserves a simple answer. A complex concept deserves a deeper explanation presented in manageable steps.

## Workflow

### Step 1: Understand the questions

Identify each distinct question and its learning objective.

Treat questions as interview preparation, not evidence that the author used a particular technology or feature.

Never ask for or publish project-level details.

Do not invent experience, chronology, responsibilities, or outcomes.

### Step 2: Check existing topics

Search topics/ for:

- The exact concept.
- Alternative terminology.
- Synonyms.
- Related technology names.
- Existing questions covering the same learning objective.

Read plausible matches.

Improve the existing canonical answer instead of creating duplicates.

Preserve existing filenames and links.

Separate genuinely different learning objectives and cross-link related answers where useful.

### Step 3: Write the answer

Apply all core teaching principles and the required answer structure.

Before finalizing, check:

- Can a beginner understand the first explanation?
- Does the reader understand why the concept exists?
- Is the actual technical mechanism explained?
- Is there a practical example?
- Is the example explained step by step?
- Are important trade-offs covered?
- Can someone explain the interview-ready answer naturally?
- Is there a memorable takeaway?
- Is anything unnecessarily complicated or repetitive?

If the answer sounds like a textbook, rewrite it in simpler language.

### Step 4: Verify technical accuracy

Use reliable sources when needed.

- Prefer official product and language documentation.
- Verify version-sensitive behavior.
- Distinguish general principles from technology-specific behavior.
- Check that code examples are technically valid.
- Do not invent features, limitations, or performance claims.
- Explain when behavior depends on configuration or implementation.

### Step 5: Add further reading

Include at least one directly relevant, public, reliable source when a suitable link can be verified.

Prefer official documentation and reputable educational resources.

Check that each link supports the associated explanation.

Never invent URLs or claim that an unchecked link was verified.

Do not add generic links merely to satisfy a requirement.

Mention any source-verification limitations in the final summary.

### Step 6: Update learning pathways

Update the relevant stage in pathways/data-engineering.md using relative links.

- Retain existing planned topics.
- Do not mark an entire stage complete because one question was added.
- Do not invent a chronological learning journey.
- The author-curated pathway may link to the same answers only in an order explicitly supplied by the owner.
- A link to the owner's separate private repository may only be added when the owner supplies the URL.
- Clearly identify restricted repository access.

Never request private project details.

### Step 7: Validate the changes

Before reporting completion:

- Verify every requested question is covered.
- Check for duplicate topics.
- Ensure both answer sections contain useful examples.
- Confirm explanations are simple and technically accurate.
- Check trade-offs and common misconceptions.
- Check code and diagrams where included.
- Verify relative links and source URLs.
- Confirm pathway updates preserve existing content.
- Ensure unrelated work has not been overwritten.

### Step 8: Report completion

Provide a concise summary explaining:

- Questions added.
- Existing answers improved.
- Learning pathway updates.
- Sources that could not be verified, if any.

## Working method

Work through questions sequentially in the current session.

Do not launch parallel agents or workflows.

For large batches, divide questions into manageable topic groups. Process and verify each group before moving to the next.

Preserve canonical files and existing work.

Do not silently overwrite unrelated changes.

Prioritize answer quality over the number of questions completed.

## Privacy and accuracy

This is a public, general-purpose educational repository.

Never publish:

- Secrets or credentials.
- Customer information.
- Internal identifiers.
- Confidential business details.
- Private project information.
- Claims about the author's personal work history.

All examples must be illustrative.

Never infer technologies, dates, responsibilities, project history, or professional experience from a preparation question.

## Final quality standard

Every answer must satisfy this principle:

> Understand it. Visualize it. Explain it. Remember it.

A reader should finish an answer feeling:

- I understand what this concept means.
- I understand why it is needed.
- I can explain how it works.
- I can give a practical example.
- I understand its limitations.
- I can confidently answer interview questions about it.

If an answer does not achieve these outcomes, simplify and improve it before considering the task complete.