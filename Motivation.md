# Motivation

Large language models can make process-mining systems more accessible by allowing users to ask questions in natural language. However, this is only useful in practice if the answers remain grounded in the actual process data.

In object-centric process mining, answers often refer to precise graph properties: activity frequencies, object-type-specific degrees, directly-follows edges, waiting times, reachability relations, or multi-object interactions. If an LLM gives a plausible but numerically wrong answer, the result may still look convincing to a user, but it is not reliable enough for serious process analysis.

For this reason, the benchmark is designed around mathematical graph structures rather than around arbitrary free-form analyst questions. The central idea is:

```text
OCEL / OC-DFG structure
→ mathematical benchmark template
→ log-specific instantiation
→ deterministic reference value
→ later comparison with an LLM or agent answer