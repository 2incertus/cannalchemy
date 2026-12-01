# Cannalchemy

> Predict what a cannabis strain will feel like from its chemistry: terpene and cannabinoid percentages in, probabilities for 51 effects out, with the receptor pathways that could explain them.

<p align="center">
  <a href="#what-it-is">What it is</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#model-results">Model results</a> ·
  <a href="#run-it">Run it</a> ·
  <a href="#api">API</a> ·
  <a href="#straight-talk">Straight talk</a>
</p>

<p align="center">
  <img src="docs/readme/effect-auc.png" alt="Per-effect ROC AUC for all 51 XGBoost classifiers, v2 mean 0.811" width="760" />
</p>

---

## What it is

Most strain recommendation tools rank strains by crowdsourced labels: someone said "relaxing", so it is relaxing. I wanted to know how much of that is actually readable from the chemistry. Cannalchemy joins lab-measured terpene and cannabinoid profiles with community effect reports, trains one classifier per effect, and then ties each prediction back to the molecules and receptors that could plausibly drive it.

It is a research project with a working UI, not a product. The numbers below say how far the chemistry gets you and where it stops.

## Features

- **51 effect classifiers.** One calibrated XGBoost model per canonical effect (positive, negative and medical), trained on 35 chemical features.
- **Receptor pathways.** A NetworkX knowledge graph of molecules, receptors (CB1, CB2, 5-HT1A, TRPV1, GPR55, PPARgamma), effects and strains, so a strain page can show "myrcene binds TRPV1, which is linked to ...".
- **Strain explorer.** Search, filter and open any ML-ready strain: composition radar, predicted effects with confidence labels, pathway diagram.
- **Match by effect.** Pick the effects you want and get strains ranked by predicted probability, served from an in-memory prediction cache.
- **Compare, graph and data-quality pages.** Two strains side by side, an interactive D3 force graph, and a page that reports coverage and model quality.
- **LLM explanations.** Optional plain-language summaries of why a strain is predicted to do what it does, cached in SQLite per model version.
- **Molecular data from PubChem.** SMILES, molecular weight and CID for every molecule; literature Ki values for receptor binding.

## How it works

```mermaid
flowchart LR
  subgraph Sources
    ST[Strain Tracker]
    CL[Cannlytics lab results]
    AB[AllBud]
    LF[Leafly reviews]
    PC[PubChem]
    LIT[Literature Ki values]
  end
  subgraph ETL[cannalchemy/data]
    IMP[importers and scrapers]
    CLEAN[normalize, dedup,<br/>LLM effect classification]
    TAX[51 canonical effects]
  end
  DB[(SQLite)]
  G[NetworkX knowledge graph]
  DS[dataset.py<br/>ML-ready strains]
  M[51 XGBoost classifiers<br/>sigmoid-calibrated]
  API[FastAPI]
  UI[React 19 + D3 + Recharts]
  LLM[LLM explainer<br/>primary + Ollama fallback]
  ST --> IMP
  CL --> IMP
  AB --> IMP
  LF --> IMP
  PC --> IMP
  LIT --> IMP
  IMP --> CLEAN --> TAX --> DB
  DB --> G
  DB --> DS --> M
  M --> API
  G --> API
  LLM --> API
  API --> UI
```

**From chemistry to features.** `cannalchemy/models/dataset.py` keeps the strains that have both a measured chemical composition and effect reports. Each becomes a row of 35 features: percentages for 27 molecules (21 terpenes plus THC, THCV, CBD, CBN, CBG, CBC), three indica / sativa / hybrid flags, and five engineered features (total terpenes, terpene diversity, dominant terpene share, total cannabinoids, THC:CBD ratio). Labels are a binary matrix over the 51 canonical effects.

**Training and evaluation.** `cannalchemy/models/effect_predictor.py` trains each effect independently with `scale_pos_weight` set from the class balance. Quality is measured with 5-fold stratified cross-validation (out-of-fold ROC AUC, precision, recall, F1). The final model is refit on all data and wrapped in `CalibratedClassifierCV(method="sigmoid")` when the effect has enough positives, so the probabilities mean something.

**Serving.**

```mermaid
sequenceDiagram
  participant B as Browser
  participant N as nginx :8080
  participant A as FastAPI :8421
  participant C as Prediction cache
  participant L as LLM
  Note over A,C: at startup a background thread predicts every strain with 3+ measured molecules in one predict_proba call
  B->>N: GET /api/strains/{name}
  N->>A: /strains/{name}
  A->>C: cached probabilities
  A-->>B: composition, effects with confidence, pathways
  B->>N: GET /api/strains/{name}/explain
  A->>A: SQLite explanation cache hit?
  A->>L: if not, ask primary model, fall back to Ollama
  A-->>B: explanation text
```

One container runs both processes under supervisord: uvicorn on 127.0.0.1:8421 and nginx on 8080, which serves the built frontend and proxies `/api`.

### Receptor binding data

The pathway layer is grounded in literature binding constants, seeded by `cannalchemy/data/chembl.py`:

<p align="center">
  <img src="docs/readme/binding-ki.png" alt="Heatmap of Ki values for 8 molecules across 6 receptors, THC at GPR55 tightest at 8 nM" width="760" />
</p>

Coverage is thin for terpenes. Only four terpene-receptor pairs have a published value in the table, and they are all weak binders (155 nM to 15,000 nM). That is the honest state of the literature, and it is a large part of why the classifiers lean on composition patterns rather than mechanism.

## Model results

From `data/models/v1/metadata.json` and `data/models/v2/metadata.json` (committed with the repo):

| Model | Features | Training strains | Mean AUC | Median AUC | Worst | Best |
|---|---|---|---|---|---|---|
| v1 | 27 (molecules only) | 5,017 | 0.802 | 0.814 | 0.666 | 0.860 |
| v2 (production) | 35 (adds type flags and engineered) | 5,102 | 0.811 | 0.818 | creative 0.672 | pain 0.872 |

XGBoost settings for both: 200 trees, max depth 5, learning rate 0.1, subsample and column sample 0.8, min child weight 5.

What the chart at the top shows: medical and body effects (pain, anxiety, stress, depression, insomnia, body-high, couch-lock) are the most predictable from chemistry. The broad, mood-like positives (creative, uplifted, relaxed, euphoric, energetic) are the least, even though they have the most reports. My read is that those labels are given to almost every strain, so there is little chemical signal separating them. Rare effects (nausea-relief has 32 positives, fatigue-medical 34) score well but on very few examples, so treat them with caution.

## Data foundation

| Component | Count | Source of the number |
|---|---|---|
| Molecules | 28 (21 terpenes, 6 cannabinoids, THC) | code and schema |
| Molecules used as model features | 27 | `metadata.json` |
| SMILES structures | 28 | PubChem via `pubchem.py` |
| Receptors | 6 | `chembl.py` |
| Binding constants | 19 (18 Ki, 1 EC50) | `chembl.py` |
| Canonical effects | 51 | `metadata.json` |
| Training strains (v2) | 5,102 | `metadata.json` |
| Strains in the production DB | 67,477 | build log, Feb 2026 |
| Lab results imported (Cannlytics) | 1.39M rows, 285K compositions | build log, Feb 2026 |
| Knowledge graph | 19,260 nodes, 99,579 edges | build log, Feb 2026 |

The last three rows come from `docs/SESSION-LOG.md`. The production SQLite file is not in the repo (it is gitignored and large), so I could not re-count them for this README.

## Run it

Requires Python 3.11+ and Node 22 (the version the Dockerfile builds with).

```bash
git clone https://github.com/2incertus/cannalchemy.git
cd cannalchemy
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[all]"

# Base database: Strain Tracker import, PubChem molecules, literature bindings
cannalchemy --strain-tracker-db /path/to/strain-tracker.db

# Optional enrichment, each its own module
python -m cannalchemy.data.consumer_pipeline   # AllBud and Leafly
python -m cannalchemy.data.review_pipeline     # LLM effect extraction from reviews
# Cannlytics lab results: see cannalchemy/data/cannlytics_*.py

# API (dev)
uvicorn cannalchemy.api.app:app --host 127.0.0.1 --port 8421

# Frontend (dev, proxies /api to 8421)
cd frontend && npm install && npm run dev
```

Docker, one container with nginx and the API:

```bash
docker compose build && docker compose up -d
curl http://localhost:8422/api/health
```

`docker-compose.yml` mounts the SQLite database and the trained `models.pkl` plus `metadata.json` from the host, so build those first.

### Configuration

Set in `cannalchemy.env` (gitignored):

| Variable | Default | What it does |
|---|---|---|
| `CANNALCHEMY_LLM_PRIMARY_URL` | none | Anthropic-compatible endpoint for explanations |
| `CANNALCHEMY_LLM_PRIMARY_KEY` | none | Key for the primary endpoint |
| `CANNALCHEMY_LLM_PRIMARY_MODEL` | `glm-4.7` | Primary model |
| `CANNALCHEMY_LLM_FALLBACK_URL` | none | Ollama base URL |
| `CANNALCHEMY_LLM_FALLBACK_MODEL` | `llama3.2` | Ollama model |
| `ZAI_API_KEY` | empty | Used by the LLM effect-classification step in the ETL |
| `FIRECRAWL_API_KEY` | empty | Used by the consumer-data scrapers |

Without any LLM configured everything works except `/strains/{name}/explain` and match summaries.

### Tests

```bash
pytest tests/ -v                 # all
pytest tests/ -v -k "not network"  # skip tests that hit the internet
cd frontend && npx playwright test # E2E, needs the app running
```

Counted 2026-12-01: **223 pytest tests** in 34 files. `pytest --collect-only` collected 182 of them in an environment without `xgboost`; the remaining 41 sit in the four modules that import it (`test_api.py`, `test_api_strains.py`, `test_api_explain.py`, `test_effect_predictor.py`) and were counted by test function, with no parametrization anywhere in the suite. Plus **26 Playwright E2E tests** in `frontend/e2e/`.

## API

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/predict` | POST | Predict effects from a chemical profile |
| `/effects` | GET | The 51 effects with their AUC |
| `/features` | GET | The 35 input features |
| `/strains` | GET | Search and list strains with compositions |
| `/strains/{name}` | GET | Full profile, predictions and pathways |
| `/strains/{name}/explain` | GET | LLM explanation (cached in SQLite) |
| `/match` | POST | Strains ranked by mean predicted probability of the effects you pick |
| `/graph` | GET | Knowledge graph nodes and edges |
| `/graph/{node_id}` | GET | One node and its neighbours |
| `/stats` | GET | Data quality statistics |
| `/health` | GET | Health check |

Behind nginx the same routes live under `/api`.

## Repo layout

```
cannalchemy/
  data/       schema, importers (Strain Tracker, Cannlytics, AllBud, Leafly), PubChem and
              ChEMBL clients, cleaning, dedup, taxonomy, knowledge graph, pipeline entry point
  models/     dataset builder and the per-effect XGBoost predictor
  explain/    LLM client with fallback, SQLite explanation cache
  api/        FastAPI app
frontend/     React 19, Vite 7, Tailwind 4, D3, Recharts
  src/pages/  Landing, Explorer, StrainDetail, Compare, Graph, Quality
  src/charts/ TerpeneRadar, EffectBars, HeroRadar, PathwayDiagram
  e2e/        Playwright specs
data/models/  v1 and v2 metadata.json (weights are gitignored)
deploy/       nginx.conf, supervisord.conf
docs/         design and phase plans, build log, README charts
notebooks/    data exploration
tests/        pytest suite
```

## Roadmap

| Phase | Status | Notes |
|-------|--------|-------|
| 1: Data foundation | Done | Strains, molecules, receptors, knowledge graph |
| 1A: Data cleaning | Done | 51 canonical effects, LLM classification |
| 1B: Cannlytics labs | Done | Lab results to compositions |
| 1C: Consumer data | Done | AllBud, Leafly, review extraction |
| 2: Effect prediction | Done | XGBoost, 51 classifiers, mean AUC 0.811 |
| 3: Visualization and UI | Done | React frontend, 6 pages, Docker |
| 4: Reverse prediction | Not started | Effects to optimal chemistry |
| 5: LLM explanations | Done | Primary plus Ollama fallback, SQLite cache |
| 6: GNN upgrade | Not started | PyTorch Geometric, needs a GPU |
| 7: Breeding | Not started | Parent strain selection |

## Straight talk

- **No screenshots in this README.** The app is not running on my server right now and there are no existing UI captures in the repo, so rather than mock anything up I left them out. The charts above are built from files that are committed here.
- **No RDKit.** Earlier descriptions of this project mentioned RDKit fingerprints. The code does not use them: molecules carry PubChem SMILES, but the model's features are measured percentages, not structural fingerprints. `rdkit` is an optional extra that nothing imports.
- **Matching is simple.** `/match` ranks by the mean predicted probability of the effects you ask for. There is no avoid-list penalty or budget weighting in this repo.
- **Effects are self-reported.** Labels come from community reports, which are noisy, biased toward popular strains, and shaped by expectation. An AUC of 0.81 means the chemistry separates strains that get a label from those that do not, better than chance. It does not mean the chemistry causes the effect.
- **Some counts are from February.** Strain, lab-result and graph counts come from the build log because the production database is not in the repo.
- **The "aroused" effect is trained but hidden** in the Explorer filter.
- Not medical advice. Nothing here has been validated against controlled human data.

## License

MIT
