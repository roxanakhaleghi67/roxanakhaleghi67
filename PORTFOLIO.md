# Research Portfolio — Roxana Khaleghi

Industrial Engineering · Machine Learning · Optimization

This page gives the research framing and the honest state of each project. Statements of method
and results come from the repository code and its documentation; where work is unfinished it is
labelled **in progress** and no result is claimed.

## Research direction

I work where **optimization, machine learning and applied modelling** meet. My doctoral direction
is **safe reinforcement learning with exact and differentiable optimization in the loop**, for
**digital twins** of urban mobility and fleet allocation / rebalancing. See [RESEARCH.md](RESEARCH.md).

## Background

- **MSc, Industrial Engineering – Project Management** — Iran University of Science and Technology (IUST), 2021–2023, GPA 17.69/20.
  Thesis: *Providing a model for the development of data-science-based algorithms in predicting the cost of construction projects.* A deep neural network with GAN-based data augmentation; test R² improved from 0.76 to 0.98. Supervisor: Dr. Siamak Nouri.
- **BSc, Industrial Engineering – Planning and Systems Analysis** — Mazandaran Institute of Technology, 2008–2013, GPA 15.13/20.

## Projects

### Deep learning under data scarcity — MSc thesis (DNN + GAN)
*Providing a model for the development of data-science-based algorithms in predicting the cost of construction projects.*
- **Problem:** early-stage cost estimation is error-prone, and historical data are scarce.
- **Method:** a deep neural network trained on real data only (baseline), then retrained on real + GAN-augmented data (372 real records + 30,000 synthetic), evaluated with R², MAE, RMSE and MAPE.
- **Result:** test R² improved from **0.76** (real only) to **0.98** (with augmentation). These are the thesis numbers.
- **State:** method and results are from the completed thesis; the code is being cleaned for public release (**in progress**, pending upload).
- **Direction it points to:** under data scarcity a model must know what it does not know — the uncertainty problem in digital twins.

### Forex model-voting research — [repository](https://github.com/roxanakhaleghi67/Deep-Learning-Based-Forex-Trading-Bot-with-Model-Voting-Strategy)
- **Method:** CNN-BiGRU with multi-head attention, XGBoost feature selection, majority-vote signal over several models, and a reproducible backtest with a win-rate and equity report.
- **State:** research prototype. Backtest metrics are reported for the sample data in the repository and are not a claim of profitability. This is the strongest deep-learning artefact in the portfolio.
- **Stack:** TensorFlow · scikit-learn · Optuna.

### Project Performance Dashboard — [repository](https://github.com/roxanakhaleghi67/project-and-task-management-dashboard) · [live demo](https://project-and-task-management-dashboard-jct9zt8dap57lnhkq3f52v.streamlit.app/)
- **What:** earned-value management over CSV/Excel data — PV/EV/AC, CPI, SPI, SV, CV, EAC, ETC, VAC, cumulative S-curve, and Excel/PDF export.
- **Engineering:** the pure calculation logic is split from the UI (`evm.py` vs `PM3.py`) and covered by a pytest suite that runs in CI; a live Streamlit Community Cloud demo is published.
- **Stack:** Streamlit · pandas · Plotly · reportlab.

### AI Assistant API — [repository](https://github.com/roxanakhaleghi67/My-AI)
- **What:** a FastAPI chat service with per-session conversation memory, an LLM behind LangChain, and SQLite conversation logging; `/health` answers without a key.
- **State:** working service with tests for the `/chat` route and the database layer.
- **Stack:** FastAPI · LangChain · SQLAlchemy.

### Applied ML demos — each a small, tested package with CI
- [Skin-Disease-Detection](https://github.com/roxanakhaleghi67/Skin-Disease-Detection) — medical image classification (CNN).
- [emotion_voice_app-](https://github.com/roxanakhaleghi67/emotion_voice_app-) — speech-emotion recognition from short clips.
- [speech_text_app](https://github.com/roxanakhaleghi67/speech_text_app) — speech-to-text with Whisper.
- [language_assistant_app](https://github.com/roxanakhaleghi67/language_assistant_app) — grammar correction with T5.
- [ai_content_creator](https://github.com/roxanakhaleghi67/ai_content_creator) — text generation with transformers.
- [Job-Matching-via-Personality](https://github.com/roxanakhaleghi67/Job-Matching-via-Personality) — rule-based job matching from MBTI.
- [Smart-Daily-Planner](https://github.com/roxanakhaleghi67/Smart-Daily-Planner) — emotion-based daily planning.

### Safe RL for fleet rebalancing — planned project (**in progress**)
A constrained-MDP agent with an optimization layer in the loop for shared-mobility fleet allocation
and rebalancing. Scaffold and research questions are drafted; **no results are reported yet**. See
[RESEARCH.md](RESEARCH.md).

## Engineering practice

Reproducible (`requirements.txt` pinned, `.env.example`, no secrets committed) · tested (pytest
suites that run without a GPU or a paid API) · automated (GitHub Actions: ruff lint, compile, tests
on every repository) · documented (setup, usage, sample data and limitations in every README).

## Contact

- Email: roxana.khaleghi@uok.ac.ir
- ORCID: *(pending)*
- GitHub: <https://github.com/roxanakhaleghi67>
