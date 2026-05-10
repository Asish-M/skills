# Evaluation

You can't improve what you don't measure. Build a small golden set early — even 10 examples beats vibes-based tuning.

## Golden-set workflow with DeepEval

```python
# pip install deepeval
from deepeval.metrics import (
    FaithfulnessMetric,
    ContextualRelevancyMetric,
    AnswerRelevancyMetric,
)
from deepeval.test_case import LLMTestCase
from deepeval import evaluate

# 1. Hand-curate a golden set: query, expected answer, expected source docs.
golden = [
    {"q": "What was Q3 2024 revenue?", "a": "$10M", "sources": ["report.pdf:p3"]},
    # ... 9 more, covering easy / medium / hard / out-of-scope
]

# 2. Run your pipeline against each query.
test_cases = []
for item in golden:
    retrieved = retriever.invoke(item["q"])
    answer = chain.invoke(item["q"])
    test_cases.append(LLMTestCase(
        input=item["q"],
        actual_output=answer,
        retrieval_context=[d.page_content for d in retrieved],
        expected_output=item["a"],
    ))

# 3. Score on three orthogonal dimensions.
evaluate(test_cases, [
    ContextualRelevancyMetric(),  # is retrieval surfacing the right chunks?
    FaithfulnessMetric(),         # is the answer grounded in those chunks?
    AnswerRelevancyMetric(),      # does the answer address the question?
])
```

## Reading the scores

- Low **ContextualRelevancy** → retrieval problem (chunk size, embedding choice, query rewriting, missing reranker).
- High retrieval, low **Faithfulness** → generation problem (hallucinating despite good context — tighten the prompt, lower temperature).
- High Faithfulness, low **AnswerRelevancy** → grounded but not answering the question (improve the prompt, or the corpus doesn't contain the answer).

(Other frameworks worth knowing: RAGAs, TruLens, GroUSE — same shape, different metric definitions.)
