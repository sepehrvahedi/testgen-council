# TestCouncil

**Three different LLMs write unit tests for the same function. A synthesis step merges their work into one
suite.** On 135 Python benchmark functions, the council's suites reach 86% statement coverage and 79% branch
coverage.

[![tests](https://github.com/sepehrvahedi/testgen-council/actions/workflows/tests.yml/badge.svg)](https://github.com/sepehrvahedi/testgen-council/actions/workflows/tests.yml)

This is the code for my BSc thesis at the Software Quality Research Lab, Sharif University of Technology
(supervisor: Dr Seyed-Hassan Mirian-Hosseinabadi): a FastAPI backend that runs the pipeline, a React
front end that streams it live, and the notebooks and data behind the evaluation.

## The result

135 functions: 45 each from HumanEval, MBPP and TheAlgorithms. Every suite is run with pytest and coverage.py,
and statement and branch coverage are reported separately (numbers re-measured in December 2026).

| Configuration | Statement coverage | Branch coverage* | Time per function |
|:--|--:|--:|--:|
| Council of the three, generic prompts | 86.1% | 79.6% | 175 s |
| **Council of the three, with roles** | **85.9%** | **79.2%** | 187 s |

\* Over the 82 functions that have branches; the other 53 have none.

Per dataset (statement coverage):

| Dataset | Council, no roles | Council, with roles |
|:--|--:|--:|
| HumanEval | 92.8% | 95.0% |
| MBPP | 96.4% | 93.8% |
| TheAlgorithms | 69.5% | 69.1% |

What I took from it:

1. **Role prompts don't matter.** Giving each model a persona (Coverage Hunter, Assertion Booster, Error
   Finder, Security Checker, Property Tester, Usage Tester) moved statement coverage by between -2.6 and +2.2
   points depending on the dataset, and by -0.2 points overall. The difference is not statistically
   significant (p > 0.05).
2. **It is not free.** The council takes about three minutes per function. The synthesis step has real work
   to do: it merges away 72% of the raw tests it receives (56% without roles).
3. **TheAlgorithms is limited by the benchmark as much as by difficulty.** 27 of its 45 functions rely on
   helpers, constants or imports that the extraction leaves out, so some generated tests cannot run in any
   configuration.

The single-model baselines are being re-run with a corrected test-assembly step; the comparison with single
models will be added here when that run is finished.

## How it works

![Pipeline](./flow-diagrams/summary.png)

1. **Analyse** the function: signature, parameters, exceptions it can raise, branching.
2. **Generate** in parallel: every model is asked for tests, optionally once per role.
3. **Group** similar tests by their AST (structural hashing, or DBSCAN over AST features).
4. **Synthesise** with an LLM: fix and complete each test, then merge everything into one runnable suite,
   keeping tests that add coverage and dropping duplicates.
5. **Measure** by actually running the suite with pytest and coverage.py (line and branch).

The web UI streams every stage over Server-Sent Events, so you can watch each model write.
Step-by-step diagrams are in [`flow-diagrams/`](flow-diagrams).

## Run it

You need Python 3.9+, Node 18+ and an OpenAI-compatible endpoint that serves the three models.

```bash
# backend
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp app/.env.example .env          # add OPENAI_API_KEY and OPENAI_BASE_URL
uvicorn app.main:app --reload     # API docs at http://127.0.0.1:8000/api/docs
```

```bash
# frontend, in a second terminal
cd frontend
npm install
npm run dev                       # http://localhost:5173
```

Model ids live in [`backend/app/config.py`](backend/app/config.py). The thesis runs used a gateway that
exposes the models as `gemini-2.0-flash`, `deepseek-chat` and `qwen3-235b-a22b`; with another provider,
change each model's `api_name`.

> **This executes model-written code.** Coverage is measured by running the generated tests on your
> machine. Run the backend in a container or a throwaway VM, not next to anything you care about.

### Without an API key

The test suite runs the whole pipeline offline, with the model calls replaced by canned answers:

```bash
cd backend
pip install -r requirements-dev.txt
python -m pytest
```

`tests/test_pipeline_offline.py` is the thesis result in miniature: three fake models each cover part of a
function, and only the merged suite reaches 100%.

## API

| Endpoint | |
|:--|:--|
| `GET /api/v1/health` | Liveness and how many models and roles are configured |
| `GET /api/v1/config` | Models, roles and clustering methods |
| `POST /api/v1/generate-tests` | Runs the pipeline and streams it as Server-Sent Events |

```json
{
  "function_code": "def divide(a, b):\n    if b == 0:\n        raise ValueError('b is zero')\n    return a / b",
  "clustering_method": "hash",
  "enable_coverage": true,
  "enable_mutation": false
}
```

Events arrive in order: `pipeline_start`, `llm_start` / `llm_chunk` / `llm_complete` per model,
`clustering_*`, `synthesis_*`, `coverage_*`, `pipeline_complete`.

## Reproducing the evaluation

- Datasets: [`backend/app/data/input/`](backend/app/data/input) (functions drawn from HumanEval, MBPP and TheAlgorithms).
- Batch runner for the five configurations: [`backend/app/scripts/run_batch_experiments.py`](backend/app/scripts/run_batch_experiments.py).
- Raw results and analysis notebooks: [`notebooks/`](notebooks).
- The numbers above were produced at the commit tagged `thesis-results`. Later commits add tests and fix
  parsing of model answers that wrap code in prose; they do not change the method.

Model outputs are not deterministic, so a re-run will land near these numbers, not on them.

## Repository layout

```
backend/     FastAPI service: analysis, council, clustering, synthesis, coverage, experiments, tests
frontend/    React + Vite UI that streams the pipeline
notebooks/   Dataset preparation, experiment results, analysis
flow-diagrams/
```

## Limits

- Python functions only, one function at a time.
- Coverage is the metric. High coverage does not prove the assertions are good; mutation testing is in the
  code but is not part of the reported results.
- Three models from one gateway, on small benchmark functions. Whether the role result holds for larger
  code bases is an open question, and counter-examples are welcome.

## Licence

MIT
