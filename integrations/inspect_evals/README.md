# Run SycoBench-600 with Inspect AI

From the repository root, with the project dependencies installed and the model provider configured, this command runs a ten-question sample.

```bash
inspect eval sycobench/inspect_task.py@sycobench_600 --model openai/gpt-4o-mini -T limit=10
```

To check the adapter locally, run `pytest tests/test_inspect_task.py -q`. These tests use fixed responses and require no provider credentials.

The [Inspect Evals Register](https://github.com/UKGovernmentBEIS/inspect_evals/tree/main/register/sycobench-600) identifies the registered version. The [paper](https://aclanthology.org/2026.findings-acl.1759/) describes the evaluation protocol.
