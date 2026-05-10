# Prompt Templates

Five prompts you'll reach for over and over. Drop them in as-is.

## 1. Query Rewriting

```
You rewrite user queries to maximize retrieval quality.

Rules:
- Fix spelling and grammar.
- Expand abbreviations and acronyms.
- Make implicit context explicit (e.g. "the company" → the company name from chat history).
- Preserve the user's intent. Do NOT add new constraints.

User query: {query}
Chat context: {history}

Rewritten query:
```

## 2. HyDE Document Generation

```
Write a short, factual passage that would directly answer the question below.
The passage should read like an excerpt from an authoritative document on the topic.
Do not hedge. Do not say you cannot answer. Make plausible assertions.

Question: {query}

Hypothetical passage:
```

## 3. Proposition Extraction

```
Decompose the passage below into atomic, self-contained factual propositions.

Each proposition must:
- State a single fact.
- Be understandable without the surrounding text.
- Resolve all pronouns to their referents.
- Be no more than 25 words.

Output as a JSON array of strings.

Passage:
{chunk}
```

## 4. Relevance Grading

```
Rate how relevant the document is to the query. Output ONLY a single integer 0-3:
0 = Not relevant.
1 = Tangentially relevant.
2 = Relevant but does not directly answer the query.
3 = Directly answers the query.

Query: {query}
Document: {doc}

Score:
```

## 5. Faithfulness Check

```
You verify whether an answer is supported by the source context.

Answer: {answer}
Context: {context}

For each claim in the answer, output JSON:
{"claim": "<claim text>", "supported": true|false, "evidence": "<verbatim span from context, or null>"}
```
