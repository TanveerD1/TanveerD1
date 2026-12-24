# Tanveer

**Data Scientist · Applied ML Engineer · Quantitative Psychology (`B.A. SFU`, `B.Sc. USIU-Africa`)**

I build probabilistic machine learning, causal inference, and NLP pipelines that solve high-stakes human and operational problems—bridging Bayesian uncertainty quantification, behavioral theory, and decision-ready applications.

Open to **Data Science, Applied ML, and Research Data Scientist** roles across humanitarian, climate, health, and impact-focused organizations.

[Portfolio Hub](https://tanveerd1.github.io/) · [Climate-Behavioral Flagship](https://github.com/TanveerD1/climate-behavioral-response-pipeline) · [BehaviorOS Engine](https://github.com/TanveerD1/behavior-os-engine) · [GitHub](https://github.com/TanveerD1)

---

## Flagship Spotlight — [`climate-behavioral-response-pipeline`](https://github.com/TanveerD1/climate-behavioral-response-pipeline)

An end-to-end, offline-ready humanitarian intelligence system for the **Horn of Africa drought & heatwave crisis (Kenya, Somalia, Ethiopia)** linking geospatial mental-health triage, Bayesian time-series forecasting, psycholinguistic framing diagnostics, and risk-averse causal targeting—executing in **`8.58s`** on CPU with an interactive 4-tab Streamlit command dashboard.

- **Bayesian State-Space & Stochastic Volatility:** Carter–Kohn FFBS (`S=500`) + Ornstein–Uhlenbeck particle filter (`Nₚ=400`) and Hamilton–Kim Markov regime switching achieving **`93.8%`** empirical coverage on 90% HDIs and **`+40.0%`** CRPS skill over persistence.
- **Probabilistic EPPM Framing NLP:** Extended Parallel Process Model diagnostics with 200-draw Beta–Binomial / Dirichlet epistemic uncertainty, **`16.7%`** human-in-the-loop (HITL) routing, EWMA drift tracking, and **`+0.81`** mean efficacy lift via automated rewrites.
- **Causal Uplift & "Do No Harm" Optimization:** 5-fold cross-fitted LightGBM X-Learner with Empirical Bayes partial pooling (`ICC = 0.21`) and `CVaR₉₀` risk-averse targeting (**`+31.2%`** expected adoptions per `$100k` — `2,005` vs. `1,528` deterministic — shielding **`2,503`** high-distress households from backfire).

![Bayesian State-Space Forecast & Stochastic Volatility Preview](https://raw.githubusercontent.com/TanveerD1/climate-behavioral-response-pipeline/main/assets/bayesian_state_space_forecast.png)

[Explore Repository](https://github.com/TanveerD1/climate-behavioral-response-pipeline) · [Narrative Mastery Notebook](https://github.com/TanveerD1/climate-behavioral-response-pipeline/blob/main/notebooks/end_to_end_narrative.ipynb) · [Methodology & Math](https://github.com/TanveerD1/climate-behavioral-response-pipeline/blob/main/docs/methodology.md)

---

## Selected Repositories

| Project | Focus & Methods | Stack |
| --- | --- | --- |
| [**behavior-os-engine**](https://github.com/TanveerD1/behavior-os-engine) | Multi-tenant behavioral intelligence API & console unifying survey auditing, 2PL IRT, NLP themes, survival analysis, uplift ROI, and PDF memos. | `FastAPI`, `SQLAlchemy`, `Streamlit`, `Docker` |
| [**causal-uplift-hte-lab**](https://github.com/TanveerD1/causal-uplift-hte-lab) | Cross-fitted S-, T-, and X-Learner benchmarks for CATE estimation, Qini curves, AUUC, PEHE, and net policy ROI. | `Python`, `LightGBM`, `SciPy` |
| [**bayesian-behavioral-changepoint-detector**](https://github.com/TanveerD1/bayesian-behavioral-changepoint-detector) | Student-*t* Bayesian Online Changepoint Detection (BOCPD) + 4-state Gaussian HMM for early-warning regime shifts. | `Python`, `NumPy`, `SciPy` |
| [**hierarchical-bayesian-impact-model**](https://github.com/TanveerD1/hierarchical-bayesian-impact-model) | Multi-level partial pooling & Empirical Bayes modeling vs. naive OLS for sparse multi-site public-health and policy evaluations. | `Python`, `Statsmodels`, `SciPy` |
| [**bayesian-ab-testing-decision-engine**](https://github.com/TanveerD1/bayesian-ab-testing-decision-engine) | Conjugate Beta–Binomial & Gamma–Poisson experimentation with ROPE equivalence and expected-loss sequential stopping. | `Python`, `SciPy`, `Plotly` |
| [**irt-adaptive-testing-engine**](https://github.com/TanveerD1/irt-adaptive-testing-engine) | 2PL Item Response Theory (MML-EM) and Computerized Adaptive Testing (CAT) cutting assessment length by 57% at `SE(θ) < 0.30`. | `Python`, `NumPy`, `SciPy` |
| [**llm-qualitative-survey-quantifier**](https://github.com/TanveerD1/llm-qualitative-survey-quantifier) | Automated verbatim barrier quantification (TF-IDF + KL-NMF), Cohen's κ validation, and regression-ready exports. | `Python`, `scikit-learn` |
| [**psychometric-survey-sanitizer**](https://github.com/TanveerD1/psychometric-survey-sanitizer) | Automated response-quality auditing, Cronbach's α reliability checks, and Exploratory Factor Analysis for M&E and research teams. | `Python`, `pandas`, `SciPy` |
| [**mobile-money-behavioral-credit-scoring**](https://github.com/TanveerD1/mobile-money-behavioral-credit-scoring) | Calibrated LightGBM PD scorecard (`0–1000`), SHAP adverse-action reason codes, and urban/rural fairness audits. | `Python`, `LightGBM`, `SHAP` |
| [**saas-behavioral-churn-uplift**](https://github.com/TanveerD1/saas-behavioral-churn-uplift) | Kaplan–Meier survival modeling, XGBoost + SHAP churn drivers, and Two-Model Uplift retention targeting. | `Python`, `XGBoost`, `Lifelines` |
| [**behavioral-micro-saas-suite**](https://github.com/TanveerD1/behavioral-micro-saas-suite) | Three self-serve Streamlit analytics apps (*SurveyClean AI*, *ChurnLens*, *StratagemLab*) with PDF reporting and licensing. | `Streamlit`, `Plotly`, `FPDF2` |

---

## Core Technical Stack

- **Probabilistic & Causal ML:** Bayesian Structural Time Series (Kalman/FFBS), Stochastic Volatility, PyMC, EconML, Uplift Modeling (X-Learner), Empirical Bayes, CVaR Optimization
- **NLP & Deep Learning:** PyTorch, HuggingFace Transformers, Zero-Shot & Psycholinguistic Classification, Epistemic Uncertainty Calibration
- **Geospatial, Data & Apps:** Python, GeoPandas, SciPy, LightGBM, SQL, Streamlit, Plotly, Jupyter
