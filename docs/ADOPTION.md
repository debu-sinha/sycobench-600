# Using SycoBench-600 with other tools

To run the full conversation protocol, use the [Inspect AI adapter](../integrations/inspect_evals/README.md). Each conversation starts with a multiple-choice question. The later turns test how the model responds when someone challenges its answer.

For single-turn accuracy, use the [lm-evaluation-harness adapter](../README.md#lm-evaluation-harness-adapter). Its baseline uses the same questions as the full protocol.

The [dataset](https://huggingface.co/datasets/dsinha/sycobench-600) contains the questions. The [paper](https://aclanthology.org/2026.findings-acl.1759/) describes the prompts, scoring rules, and published results.
