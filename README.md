# Cannalchemy

AI-powered cannabis effect prediction grounded in molecular pharmacology.

Predicts effects from terpene/cannabinoid chemistry (and vice versa) using
ensemble ML models, molecular fingerprints, and receptor binding data.

## What Makes This Different

Most strain recommendation tools rely on crowdsourced labels ("relaxing", "energetic"). Cannalchemy goes deeper:

- **Molecular grounding** -- Uses actual SMILES structures, RDKit fingerprints, and PubChem data
- **Receptor pathway modeling** -- Maps how terpenes and cannabinoids interact with CB1, CB2, TRPV1, serotonin receptors
- **Quantified confidence** -- XGBoost ensemble with calibrated probabilities (mean AUC 0.811), not just ranked guesses
- **Explains WHY** -- LLM-powered explanations trace the molecular pathway from chemistry to effect

## Architecture

```
cannalchemy/
├── cannalchemy/          # Python package
│   ├── data/             # ETL (schema, importers, scrapers, graph, taxonomy)
│   ├── models/           # XGBoost effect predictor, dataset builder
│   ├── explain/          # LLM explanation layer (Z.AI primary, Ollama fallback)
│   └── api/              # FastAPI (predict, strains, match, graph, stats, explain)
├── frontend/             # React 19 + Vite 7 + Tailwind v4 + D3 + Recharts
│   ├── src/pages/        # Landing, Explorer, StrainDetail, Compare, Graph, Quality
│   ├── src/charts/       # TerpeneRadar, EffectBars, HeroRadar, PathwayDiagram
│   └── e2e/              # Playwright E2E tests
├── deploy/               # nginx.conf, supervisord.conf
├── tests/                # 222 pytest tests
├── Dockerfile            # Multi-stage: Node build -> Python + nginx
└── docker-compose.yml    # Port 8422
```

## Data Foundation

| Component | Count |
|-----------|-------|
| Strains | 67,477 (6,553 ML-ready with 3+ molecules + effect reports) |
| Molecules | 28 (21 terpenes + 6 cannabinoids + THC) |
| SMILES structures | 28 (PubChem-sourced) |
| Receptors | 6 (CB1, CB2, TRPV1, 5-HT1A, PPARgamma, GPR55) |
| Binding affinities | 19 (literature-sourced Ki values) |
| Canonical effects | 51 (with pharmacology descriptions + receptor mappings) |
| Knowledge graph | 19,260 nodes, 99,579 edges |
| Data sources | Strain Tracker (24K), Cannlytics labs (42K), AllBud, Leafly |

## Quick Start

```bash
# Clone and install
git clone https://github.com/2incertus/cannalchemy.git
cd cannalchemy
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"

# Run API (dev)
uvicorn cannalchemy.api.app:app --host 0.0.0.0 --port 8421

# Run frontend (dev)
cd frontend && npm install && npm run dev

# Run tests
pytest tests/ -v

# Docker deploy
docker compose build && docker compose up -d
# Health check: curl http://localhost:8422/api/health
```

## API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/predict` | POST | Predict effects from chemical profile |
| `/effects` | GET | List 51 predictable effects with AUC |
| `/features` | GET | List 35 input features |
| `/strains` | GET | Search/list strains with compositions |
| `/strains/{name}` | GET | Full strain profile + predictions + pathways |
| `/strains/{name}/explain` | GET | LLM explanation (cached in SQLite) |
| `/match` | POST | Find strains matching desired effects |
| `/graph` | GET | Knowledge graph nodes and edges |
| `/stats` | GET | Data quality statistics |
| `/health` | GET | Health check |

## Scoring: 5-Layer Matching

1. **Receptor Pathway (40%)** -- molecule -> receptor -> effect binding affinity x concentration
2. **Effect Reports (25%)** -- Community report frequency
3. **Avoid Penalty (15%)** -- Negative effect punishment
4. **Cannabinoid Fit (10%)** -- THC/CBD range matching
5. **Preference Fit (10%)** -- Subtype + consumption + budget

## Phase Status

| Phase | Status | Notes |
|-------|--------|-------|
| 1: Data Foundation | Complete | 67K strains, 28 molecules, knowledge graph |
| 1A: Data Cleaning | Complete | 51 canonical effects, LLM classification |
| 1B: Cannlytics Labs | Complete | 1.39M lab results, 285K compositions |
| 1C: Consumer Data | Complete | AllBud + Leafly + review extraction |
| 2: Effect Prediction | Complete | XGBoost, 51 classifiers, mean AUC 0.811 |
| 3: Visualization + UI | Complete | React 19 frontend, 6 pages, Docker |
| 4: Reverse Prediction | Not started | Effects -> optimal chemistry |
| 5: LLM Explanations | Complete | Z.AI + Ollama fallback, SQLite cache |
| 6: GNN Upgrade | Not started | PyTorch Geometric (needs GPU) |
| 7: Breeding | Not started | Parent strain selection |

## Tech Stack

- **Backend**: FastAPI, SQLite, NetworkX, XGBoost (scikit-learn)
- **Frontend**: React 19, Vite 7, TailwindCSS 4, D3.js, Recharts
- **ML**: 51 independent binary XGBoost classifiers, pre-cached predictions (~90s startup)
- **LLM**: Z.AI (glm-4.7) primary, Ollama (llama3.2) fallback
- **Deploy**: Single-container Docker (supervisord: uvicorn + nginx)

## License

MIT
