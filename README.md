# Campus room assistant

A reply can be valid JSON and still give the wrong booking advice. I compared three GPT-4o-mini prompts against the same 12 development messages, then froze the few-shot prompt before testing it on eight unseen messages.

| Prompt | Valid structure | Passed checks and review |
| --- | --- | --- |
| Baseline | 12/12 | 6/12 |
| Detailed | 12/12 | 7/12 |
| Few-shot | 12/12 | 10/12 |

The selected prompt passed **7 of 8** unseen cases. These scores describe a small test set.

![Comparison by test case](output-25.png)

## Try the checks

Run `python checks.py` with Python 3.11 or later, or open [the notebook](prompt_lab.ipynb) in Jupyter. Both contain offline excerpts from the original experiment, including the room policy, prompt variants and validation checks. They make no API calls. The screenshots show results from the original evaluation.

![Few-shot results](output-28.png)

## When to ask a follow-up

![An incomplete seminar room request and the clarification](output-39.png)
