# aiml-calc: Product Overview

aiml-calc implements the classic AI and machine-learning algorithms from scratch in pure Python and shows its working. Every result comes with a step-by-step trace, a second method or independent check where one exists, and the conventions the algorithm used. It follows *Artificial Intelligence: A Modern Approach* (AIMA) and serves three audiences at once: people learning the algorithms in a browser, Python users calling them as a library, and AI assistants calling them as MCP tools so they compute exact answers instead of estimating.

## What It Does

Textbook algorithms are easy to state and easy to get subtly wrong by hand: when to goal-test, how to break ties, whether graph search re-adds frontier states. aiml-calc gives the exact answer for a given problem, explains how that specific answer was reached with the actual numbers, and makes every hidden convention a named, stated parameter. It also generates a standalone Python program for each problem, so the method can be read, run and changed without the library.

## How It Works

1. An algorithm module (for example `search.py` or `probability.py`) runs the algorithm with its conventions as explicit parameters and returns the result, a step-by-step trace and a `markdown` field with the full worked trace.
2. Where an independent method exists, the result is checked against it: CNF against the truth table, resolution against model checking, backward chaining against forward chaining, Bayes-net enumeration against the full joint distribution, alpha-beta against plain minimax, regression by two closed forms.
3. The same functions are exposed three ways: the Streamlit web UI (`ui.py`, `app.py`), the MCP server (`server.py`) and the Python package.
4. In the UI, each view adds explanation panels (`beginner.py`, `explain.py`, `usecases.py`), a walkthrough of this answer (`walkthrough.py`), charts (`viz.py`) and generated code (`codegen/`).

## Core Features

### Algorithms

| Area | Algorithms |
|---|---|
| Search (AIMA ch. 3) | Breadth-first, depth-first, uniform-cost, greedy best-first, A\*, depth-limited, iterative deepening, IDA\*; graph and tree search; heuristic admissibility, consistency and dominance checks |
| Propositional logic (ch. 7) | Truth tables and model counting, CNF conversion, entailment by model checking, resolution refutation, forward and backward chaining |
| Satisfiability (ch. 7) | DPLL, WalkSAT |
| First-order logic (ch. 9) | Unification with occur check, forward chaining, backward chaining with standardising apart |
| Constraint satisfaction (ch. 6) | Backtracking with MRV, degree and least-constraining-value heuristics; forward checking; MAC; AC-3 |
| Game search (ch. 5) | Minimax, alpha-beta pruning, expectiminimax |
| Probability (ch. 13 to 14, 20) | Bayes' rule, inference from a full joint distribution, Bayesian networks by enumeration, naive Bayes |
| Machine learning (ch. 18) | k-means, k-nearest neighbour, least-squares regression, gradient descent, logistic regression, perceptron learning, feed-forward networks with back-propagation, CNN layer sizes |

### Web UI

27 views grouped by area, each with its own address, a search box, built-in examples and a tooltip on every field. Every view has three explanation panels (*New to this? Start here*, *How it works*, *When and where to use this*), a numbered walkthrough of how this answer was reached, and a code panel with a generated standalone program that can be read, edited, run locally (20-second limit) or downloaded.

### MCP server

The `aiml-calc` command is a stdio MCP server exposing all 33 algorithms as tools. Every tool result starts with **Answer:** and ends with the conventions used.

## Technical Architecture

| Layer | Technology |
|---|---|
| Algorithms | Pure Python 3.10+, no numerical libraries (no NumPy, SciPy or scikit-learn) |
| MCP server | `mcp` (the only runtime dependency) |
| Web UI | Streamlit, Altair, pandas, streamlit-ace (the `ui` extra) |
| Tests | pytest (the `dev` extra) |
| Packaging | hatchling; scripts `aiml-calc` and `aiml-calc-ui` |

### Modules (`src/aiml_calc/`)

| Module | Role |
|---|---|
| `search.py`, `logic.py`, `sat.py`, `fol.py`, `csp.py`, `games.py`, `probability.py`, `ml.py` | The algorithms, each returning a result, a trace and markdown |
| `common.py` | Shared helpers |
| `server.py` | The MCP server and tool definitions |
| `ui.py`, `app.py` | The Streamlit UI and its views |
| `beginner.py`, `explain.py`, `usecases.py` | The three explanation panels |
| `walkthrough.py` | The plain-language walkthrough of a specific answer |
| `viz.py` | Charts |
| `codegen/` | Generated standalone programs for each view |

### MCP tools

| Area | Tools |
|---|---|
| Search | `search_trace`, `heuristic_check` |
| Propositional logic | `truth_table`, `cnf_convert`, `entailment_check`, `resolution_proof`, `forward_chaining`, `backward_chaining` |
| Satisfiability | `dpll_trace`, `walksat_run`, `walksat_step` |
| First-order logic | `fol_unify`, `fol_forward_chaining`, `fol_backward_chaining` |
| Constraint satisfaction | `csp_backtracking`, `csp_ac3` |
| Game search | `game_minimax`, `game_alphabeta` |
| Probability | `bayes_rule`, `joint_distribution_query`, `bayes_net_query`, `naive_bayes_classify`, `hypothesis_check` |
| Machine learning | `kmeans_step`, `knn_classify`, `linear_regression_fit`, `gradient_descent_steps`, `logistic_regression_calc`, `neuron_output`, `weight_update`, `mlp_forward_backprop`, `fc_layer_weights`, `cnn_layer_size` |

### Deployment

The public site runs on a self-hosted Ubuntu server: Streamlit on `127.0.0.1:3090` under a hardened systemd unit, Nginx in front and a Cloudflare Tunnel to the internet, installed and updated by `deploy/forge-setup.sh` (plan by default, `--apply` to install, `--update` to pull and restart). The repo also runs on Streamlit Community Cloud from `streamlit_app.py`. Public deployments set `AIML_CALC_PUBLIC=1`, which turns off running visitors' code.

## What Makes This Complex

- **Conventions change answers.** Goal-test timing, tie-breaks and child order are named parameters, stated in every trace, and their defaults never change silently, because people check answers against them.
- **Every result is checked a second way**, so each algorithm carries an independent implementation or property test as well as a textbook reference case.
- **Four outputs must agree.** The library result, the walkthrough's numbers, the explanation panels' worked examples and the generated code all describe the same computation; `tests/test_ui.py`, `tests/test_codegen.py` and `tests/test_walkthrough.py` enforce it.
- **No numerical libraries**, so everything from Gaussian elimination to back-propagation is written out to read like the textbook pseudocode.

## Current Limitations

- Exact inference uses enumeration, so large Bayesian networks are slow by design: the point is the trace, not speed.
- Running edited code is only available locally; public deployments turn it off.
- Local MCP servers work in the Claude desktop app and Claude Code, not in Claude in the browser.
