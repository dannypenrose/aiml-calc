# aiml-calc

AIMA algorithms in pure Python, each with a step-by-step trace, a Streamlit UI (`src/aiml_calc/ui.py`,
`app.py`) and an MCP server (`src/aiml_calc/server.py`). Live at aiml.dannypenrose.com. `README.md` documents
inputs, conventions and testing.

## Rules

- **No numerical libraries in the algorithms** (no NumPy, SciPy, scikit-learn): the code reads like the textbook
  pseudocode. Runtime dependency is `mcp` only; UI libraries stay in the `ui` extra.
- **Every convention is a named parameter and stated in the trace** (goal test, tie-break, child order; README
  "Conventions"). Never change a default silently: it changes answers people check against.
- **Every result is checked a second way** where one exists; a new algorithm gets a property test against an
  independent method and a reference case from the textbook.
- **Each view has its three explanation panels, a walkthrough and generated code** (`src/aiml_calc/codegen/`);
  `tests/test_ui.py` and `tests/test_codegen.py` enforce it, and walkthrough numbers must match the library.
- **Keep `AIML_CALC_PUBLIC=1` on the public site** (`streamlit_app.py`, `deploy/forge/aiml-calc.service`): it
  turns off running visitors' code.
- **Deploying is the user's**: `deploy/forge-setup.sh` (plan) / `--apply` / `--update`; never run the last two.

## Commands

```bash
.venv/bin/pytest                 # all tests; install with .venv/bin/pip install -e ".[dev]"
.venv/bin/aiml-calc-ui           # local UI on :8501 (production listens on 127.0.0.1:3090)
```
