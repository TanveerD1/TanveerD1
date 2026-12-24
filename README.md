# Tanveer

Data Scientist and Applied ML Engineer with a B.A. in Psychology (SFU) and finishing a B.Sc. in Data Science (USIU-Africa).

I build probabilistic machine learning, causal inference, and NLP pipelines for operational and human-centered problems, combining Bayesian uncertainty quantification, behavioral theory, and decision-ready apps.

Open to Data Science, Applied ML, and Research Data Scientist roles at humanitarian, climate, health, and impact-focused organizations.

[Portfolio Hub](https://tanveerd1.github.io/) · [Climate-Behavioral Flagship](https://github.com/TanveerD1/climate-behavioral-response-pipeline) · [BehaviorOS Engine](https://github.com/TanveerD1/behavior-os-engine) · [GitHub](https://github.com/TanveerD1)

## Flagship project: [`climate-behavioral-response-pipeline`](https://github.com/TanveerD1/climate-behavioral-response-pipeline)

An offline-ready humanitarian decision system for the Horn of Africa drought and heatwave crisis (Kenya, Somalia, Ethiopia). It links geospatial mental-health triage, Bayesian time-series forecasting, psycholinguistic framing diagnostics, and risk-averse causal targeting, running in `8.58s` on CPU with a 4-tab Streamlit dashboard.

- Bayesian state-space and stochastic volatility: Carter-Kohn FFBS (`S=500`), an Ornstein-Uhlenbeck particle filter (`Nₚ=400`), and Hamilton-Kim Markov regime switching reach `93.8%` empirical coverage on 90% HDIs and `+40.0%` CRPS skill over persistence.
- Probabilistic EPPM framing NLP: Extended Parallel Process Model diagnostics with 200-draw Beta-Binomial and Dirichlet epistemic uncertainty route `16.7%` of alerts for human review, track EWMA drift, and raise mean efficacy by `+0.81` after automated rewrites.
- Causal uplift and Do No Harm optimization: a 5-fold cross-fitted LightGBM X-Learner with Empirical Bayes partial pooling (`ICC = 0.21`) and `CVaR₉₀` targeting yields `+31.2%` expected adoptions per `$100k` (`2,005` vs. `1,528` deterministic) while shielding `2,503` high-distress households from backfire.

![Bayesian State-Space Forecast and Stochastic Volatility Preview](https://raw.githubusercontent.com/TanveerD1/climate-behavioral-response-pipeline/main/assets/bayesian_state_space_forecast.png)

[Explore Repository](https://github.com/TanveerD1/climate-behavioral-response-pipeline) · [Narrative Mastery Notebook](https://github.com/TanveerD1/climate-behavioral-response-pipeline/blob/main/notebooks/end_to_end_narrative.ipynb) · [Methodology and Math](https://github.com/TanveerD1/climate-behavioral-response-pipeline/blob/main/docs/methodology.md)

## Selected repositories

| Project | Focus and methods | Stack |
| --- | --- | --- |
| [**behavior-os-engine**](https://github.com/TanveerD1/behavior-os-engine) | Multi-tenant behavioral intelligence API and console covering survey auditing, 2PL IRT, NLP themes, survival analysis, uplift ROI, and PDF memos. | `FastAPI`, `SQLAlchemy`, `Streamlit`, `Docker` |
| [**causal-uplift-hte-lab**](https://github.com/TanveerD1/causal-uplift-hte-lab) | Cross-fitted S-, T-, and X-Learner benchmarks for CATE estimation, Qini curves, AUUC, PEHE, and net policy ROI. | `Python`, `LightGBM`, `SciPy` |
| [**bayesian-behavioral-changepoint-detector**](https://github.com/TanveerD1/bayesian-behavioral-changepoint-detector) | Student-*t* Bayesian Online Changepoint Detection (BOCPD) and a 4-state Gaussian HMM for early-warning regime shifts. | `Python`, `NumPy`, `SciPy` |
| [**hierarchical-bayesian-impact-model**](https://github.com/TanveerD1/hierarchical-bayesian-impact-model) | Multi-level partial pooling and Empirical Bayes modeling vs. naive OLS for sparse multi-site public-health and policy evaluations. | `Python`, `Statsmodels`, `SciPy` |
| [**bayesian-ab-testing-decision-engine**](https://github.com/TanveerD1/bayesian-ab-testing-decision-engine) | Conjugate Beta-Binomial and Gamma-Poisson experimentation with ROPE equivalence and expected-loss sequential stopping. | `Python`, `SciPy`, `Plotly` |
| [**irt-adaptive-testing-engine**](https://github.com/TanveerD1/irt-adaptive-testing-engine) | 2PL Item Response Theory (MML-EM) and Computerized Adaptive Testing (CAT), cutting assessment length by 57% at `SE(θ) < 0.30`. | `Python`, `NumPy`, `SciPy` |
| [**llm-qualitative-survey-quantifier**](https://github.com/TanveerD1/llm-qualitative-survey-quantifier) | Automated verbatim barrier quantification (TF-IDF + KL-NMF), Cohen's κ validation, and regression-ready exports. | `Python`, `scikit-learn` |
| [**psychometric-survey-sanitizer**](https://github.com/TanveerD1/psychometric-survey-sanitizer) | Automated response-quality auditing, Cronbach's α reliability checks, and Exploratory Factor Analysis for M&E and research teams. | `Python`, `pandas`, `SciPy` |
| [**mobile-money-behavioral-credit-scoring**](https://github.com/TanveerD1/mobile-money-behavioral-credit-scoring) | Calibrated LightGBM PD scorecard (`0-1000`), SHAP adverse-action reason codes, and urban/rural fairness audits. | `Python`, `LightGBM`, `SHAP` |
| [**saas-behavioral-churn-uplift**](https://github.com/TanveerD1/saas-behavioral-churn-uplift) | Kaplan-Meier survival modeling, XGBoost + SHAP churn drivers, and Two-Model Uplift retention targeting. | `Python`, `XGBoost`, `Lifelines` |
| [**behavioral-micro-saas-suite**](https://github.com/TanveerD1/behavioral-micro-saas-suite) | Three self-serve Streamlit analytics apps (*SurveyClean AI*, *ChurnLens*, *StratagemLab*) with PDF reporting and licensing. | `Streamlit`, `Plotly`, `FPDF2` |

## Core technical stack

- Probabilistic and causal ML: Bayesian structural time series (Kalman/FFBS), stochastic volatility, PyMC, EconML, uplift modeling (X-Learner), Empirical Bayes, CVaR optimization
- NLP and deep learning: PyTorch, HuggingFace Transformers, zero-shot and psycholinguistic classification, epistemic uncertainty calibration
- Geospatial, data, and apps: Python, GeoPandas, SciPy, LightGBM, SQL, Streamlit, Plotly, Jupyter
