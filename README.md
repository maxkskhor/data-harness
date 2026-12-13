<p align="center">
<img src="docs/assets/data-harness-full.png" alt="data-harness" width="460">
</p>

<p align="center">
Ask questions about tables in Python.
</p>

<p align="center">
<a href="https://pypi.org/project/data-harness/"><img src="https://img.shields.io/pypi/v/data-harness.svg" alt="PyPI"></a>
<a href="https://pypi.org/project/data-harness/"><img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10+"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
<a href="https://maxkskhor.github.io/data-harness/"><img src="https://img.shields.io/badge/docs-mkdocs-blue.svg" alt="Docs"></a>
</p>

---

Suppose you have 100,000 bike trips and want to know how long the longest ride took.
The model sees the column names, a few sample rows and a variable called `trips`.
It can run `trips["minutes"].max()` against the full table. Only the result of
that calculation needs to come back.

Ask which station that ride started from and the agent can use `trips` again.
The [session cache](data_harness/data/cache.py) keeps the table available by
name across turns. The [formatter](data_harness/data/format.py) decides which
values fit in a message and which need a name of their own.

[Try the demo](https://data-harness-ui.vercel.app) · [Read the docs](https://maxkskhor.github.io/data-harness/) · [Compare evaluation runs](evals/results/SUMMARY.md)

## Install

```bash
pip install data-harness          # core
pip install "data-harness[all]"   # + openai, charts, duckdb, sqlalchemy, notebook, eval
```

Pick individual extras as needed: `[openai]`, `[viz]`, `[duckdb]`, `[sql]`, `[notebook]`, `[eval]`. Requires Python 3.10+.

---

## Quickstart

Ask a question about a DataFrame in one line. `ask()` resolves a provider from your environment, loads the data into the session cache, runs the agent, and returns a `RunResult`:

```python
import pandas as pd
from data_harness import ask

df = pd.read_csv("sales.csv")
result = ask(df, "What was total revenue, and which month was highest?")

print(result.text)      # the written answer
print(result.value)     # the structured result the model computed via answer()
result.charts           # any charts it rendered (notebook-friendly)
```

To use [OpenRouter](https://openrouter.ai), set `OPENROUTER_API_KEY` and pass a `provider/model` ID.

```python
ask(df, "plot revenue by month", model="deepseek/deepseek-v4-flash")
ask(df, "summarise the data",   model="google/gemini-2.5-flash-lite")
ask(df, "which region grew fastest?", model="qwen/qwen3.5-flash-02-23")
```

Without OpenRouter, `ask()` falls back to `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` / `DEEPSEEK_API_KEY`. In a notebook, the returned `RunResult` renders prose, the value, and charts inline (there's also a `%%ask` magic via `%load_ext data_harness.app.notebook`).

---

## Command line & demo

The `dh` command also accepts CSV on standard input.

```bash
dh "What was total revenue?" sales.csv
dh "Join these and find the top region" orders.csv customers.csv
cat sales.csv | dh "median order amount" --json
```

A Streamlit demo app (`pip install "data-harness[demo]"`):

```bash
uv run streamlit run examples/streamlit_app.py
```

<p align="center">
<img src="docs/assets/streamlit-demo.png" alt="data-harness Streamlit demo" width="700">
</p>

## Multi-turn chat

```python
from data_harness import Chat

chat = Chat(df)
chat.ask("What was total revenue?")
chat.ask("Which month was highest?")   # remembers context (shared cache + history)
```

---

## Charts & SQL

The interpreter saves open matplotlib figures to disk. The message history records their paths.

```python
result = ask(df, "Plot revenue by region as a bar chart.")
result.charts[0]        # a ChartArtifact; renders inline in Jupyter
```

With DuckDB installed, `ask` exposes a `sql_query` tool over your DataFrames; point it at a real database with a SQLAlchemy URL:

```python
ask(df, "Use SQL to get total revenue per region.")          # DuckDB, in-process

from data_harness import Agent
agent = Agent.from_dataframe(df).enable_sql(engine_url="postgresql://...")
agent.run("Top 5 customers by spend last quarter?")
```

---

## Production controls

```python
from data_harness import Agent, ExecutionCache

agent = Agent.from_dataframe(df).enable_cache(ExecutionCache("cache.json"))  # 0-token replays
sandboxed = Agent.from_dataframe(df, execution="subprocess")                 # isolated process
gated = Agent.from_dataframe(df, on_code=lambda code: (print(code), True)[1]) # approve code
preview = Agent.from_dataframe(df, code_only=True)                            # dry-run, never executes
```

- **Replay.** A cache hit reruns saved code on the current data without calling the model. Check that the code still makes sense if the data changes but the schema stays the same.
- **Subprocess execution.** The interpreter runs in a separate process with time limits. See [isolation limits](#sandbox-disclaimer) before using it.
- **Review.** Use `on_code` to inspect or block a code block. The callback above prints and approves every block. Use `code_only=True` to inspect generated code without running it.

## Evaluation

A model can give a plausible answer from the first few rows. The large-data
suite includes questions where that shortcut gives the wrong answer. The
grader checks the returned value against the expected result.

```python
from data_harness.eval import evaluate_matrix, fetch_openrouter_prices, hard_suite

models = ["deepseek/deepseek-v4-flash", "qwen/qwen3.5-flash-02-23",
          "openai/gpt-5-nano", "google/gemini-2.5-flash-lite"]
report = evaluate_matrix(hard_suite(), models)
print(report.to_markdown(fetch_openrouter_prices(models)))  # accuracy / turns / tokens / cost
```

Use `EvalCase` for a single question or `ConversationCase` to grade several
turns in one session. The latter tests whether the agent can reuse earlier
work. Graders can compare numbers, strings and DataFrames or check that the
agent produced a chart.

The [results](evals/results/SUMMARY.md) report accuracy, turns, tokens and cost
by model and suite. Compare models within the same run. The
[evaluation guide](https://maxkskhor.github.io/data-harness/guide/evaluation/)
explains how to run the suites.

## Lower-level `Agent` and `Harness`

`ask`/`Chat` are conveniences over `Agent`, itself a thin layer over `Harness`. Drop down for full control:

```python
from data_harness import Agent

agent = Agent(system="You are a data analyst.", model="claude-sonnet-4-6")
print(agent.run("Compute the mean of [1, 2, 3, 4, 5]."))
```

| Component | Role |
|---|---|
| `Harness` | Runs the agent loop, dispatches tools and records the session |
| `SessionCache` | Handle-based store; keeps large objects out of message history |
| `ProviderAdapter` | Translates provider SDK responses into harness types |
| `python_interpreter` | The model's only execution surface |
| `ConnectorRegistry` | Hides connector tools until the model loads them |
| `Subagent` | Isolated worker with explicit state transfer |

For streaming, loading connectors on demand and passing data to subagents, see [`examples/advanced_wiring.py`](examples/advanced_wiring.py) and the [docs](https://maxkskhor.github.io/data-harness/).

---

## Examples & tests

```bash
uv run python examples/live_demo.py          # ask()/charts/SQL on a cheap model
uv run python examples/eval_demo.py --suite hard   # multi-model eval leaderboard (cost)
uv run python examples/cache_benchmark.py    # replay-cache benchmark (no API key)
uv run python -m pytest tests/ -m "not live"       # offline test suite
```

[`examples/demo.ipynb`](examples/demo.ipynb) is an executed end-to-end notebook.

---

## Sandbox disclaimer

The in-process interpreter uses AST checks and restricted globals to reduce accidental misuse. The subprocess option adds a process boundary and resource limits. Neither mode is hardened for untrusted input.

---

## Links

- **Docs:** <https://maxkskhor.github.io/data-harness/>
- **Live demo:** [data-harness-ui.vercel.app](https://data-harness-ui.vercel.app) ([source](https://github.com/maxkskhor/data-harness-ui))
- **Changelog:** [CHANGELOG.md](CHANGELOG.md)
- **Design series:** [three-part write-up](https://maxkskhor.substack.com/p/designing-a-react-harness-for-data)
- **License:** [MIT](LICENSE)
