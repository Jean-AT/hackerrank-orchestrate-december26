# December 2026 campaign planning agent

This package reads the challenge's CSV requests, read-only SQLite evidence, campaign briefs, and local image/video files. It creates one plan per request, retrieves reports only through each request's `as_of` cutoff, traces the evidence and media tools it used, then writes the required `output.csv` schema. Completed comparisons are reconstructed from both arms; when evidence is incomplete, the plan leaves unsupported budget unallocated and may propose a controlled follow-up test.

## Setup

Use Python 3.10 or newer. From the repository root:

```bash
python3 -m pip install -r code/requirements.txt
```

OpenCode is the default multimodal backend. Set `CAMPAIGN_MODEL` to a model available to the selected CLI. For Codex CLI, set `CAMPAIGN_MODEL_BACKEND=codex`; its default model is `gpt-6-astra`. Override it with `CAMPAIGN_MODEL` if needed. Authenticate the chosen CLI on the machine before running. The Codex backend uses an ephemeral, read-only session and only receives the prompt and attached media files. OpenCode's free provider can reject calls when its quota is exhausted. The agent records cached results, provider failures, and token/cost receipts; it marks visual inspection unavailable when the model cannot inspect a file.

Video frame extraction uses a system `ffmpeg` when available, or the `imageio-ffmpeg` package installed above. Audio is not transcribed.

## Reproduce the scored run

Run from the repository root so the default dataset paths resolve:

```bash
python3 code/main.py \
  --dataset dataset \
  --requests dataset/marketing_requests.csv \
  --output output.csv \
  --traces code/evaluation/traces.jsonl \
  --usage .campaign_runtime/usage_summary.json \
  --runtime-dir .campaign_runtime
```

The command writes its CSV, per-case JSONL traces, and usage summary. For an uninterrupted retry, use `--resume`; do not use it with a CSV produced by another planner. A model call may vary by provider/model version. The JSON cache reduces repeated calls for the same prompt and media bytes.

To use Codex CLI instead of OpenCode:

```bash
CAMPAIGN_MODEL_BACKEND=codex python3 code/main.py \
  --dataset dataset \
  --requests dataset/marketing_requests.csv \
  --output output.csv \
  --traces code/evaluation/traces.jsonl \
  --usage .campaign_runtime/usage_summary.json \
  --runtime-dir .campaign_runtime
```

Run the independent evaluator after generation:

```bash
python3 code/evaluation/main.py \
  --dataset dataset \
  --requests dataset/marketing_requests.csv \
  --output output.csv \
  --report code/evaluation/evaluation.md \
  --usage-report code/evaluation/usage_report.md \
  --traces code/evaluation/traces.jsonl
```

The evaluator recomputes metrics and limits from the source records, checks evidence references and trace coverage, and writes a verdict for each case. Tests can be run with `python3 -m unittest discover -s code/tests -p 'test_*.py'`.

## Current run caveat

The checked-in evaluation and usage reports describe the current 500-request run. The provider rejected 535 media calls after its free-usage limit was reached, so most cases have a semantic failure for missing model calls. The reports preserve that result; rerun with an available multimodal provider to replace it with a fully reviewed run.
