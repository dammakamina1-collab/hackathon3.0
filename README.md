# EcoMind AI

EcoMind helps public employees in Tunisia choose an AI model for a specific job. Describe the task, set how good and how fast the answer needs to be, and compare the estimated electricity use, carbon emissions and water use of the models that qualify.

Built for **MindShift 3.0 at GDSC ENET’Com**, EcoMind is a local prototype with a French-language interface. You can get a recommendation without uploading an administrative document or connecting to a paid AI service.

**Choose a starting point**

- **See what the project does:** follow the [municipal demo](#try-the-municipal-spending-example) and [read its result](#what-happened-in-the-recorded-demo).
- **Understand the evidence:** explore the [decision rules](#how-ecomind-chooses), [dataset and experiments](#dataset-and-experiments) and [annual calculation](#how-the-annual-estimate-works).
- **Run or extend the project:** start with [local setup](#run-locally), then use the [API guide](#try-the-api-directly) and [troubleshooting table](#troubleshooting).

## Try the municipal spending example

Imagine you work at a town hall. You have a spreadsheet of department spending and want help spotting unusual changes. Before sharing any figures, you can use EcoMind to decide which model to try.

1. Open the app and select **Excel** as the file type.
2. Describe the job. Try *« Analyse les dépenses par service dans mon tableau et indique les écarts importants. »*
3. Select **Recommander une IA**. Read the suggested model, the recommended answer length and the prompt you can use for the analysis.
4. Open the impact comparison to see how the choice adds up over a year. In **Réglages avancés**, you can change the workload, speed requirements and environmental priorities.

The recommendation is the starting point. A public agency can follow the same steps for a PDF report summary, and a ministry can use them to choose a model for drafting a letter. [Demo walkthrough](docs/DEMO_SCRIPT.md)

![EcoMind’s recorded municipal recommendation showing o3, its benchmark score and its response speed](reports/browser/desktop-results.png)

## What happened in the recorded demo?

For the **18 November 2026** snapshot, the municipal scenario required a benchmark quality score of at least **50/100**, a first response within **10 seconds**, and a generation speed of at least **25 tokens per second**. A token is a small piece of text.

Four options met the requirements among 55 observations. With equal weight on the three environmental measures, EcoMind recommended **o3**. Its recorded benchmark score was **56.88/100**, with **6 seconds** to first output and **113 tokens per second**.

The simulator compared o3 with **Claude 4.5 Sonnet**, the quality reference for this scenario. Both had the same 1,000-token output budget. The assumed volume was 50 employees making 10 requests per working day for 220 days, or **110,000 requests per year**.

| Measure | Estimated annual reduction | Reduction relative to the reference |
| --- | ---: | ---: |
| Electricity | 300.30 kWh | 43.48% |
| Carbon emissions | 74.47 kg CO₂e | 35.94% |
| Water | 1,842.62 L | 50.55% |

These are projections for the stated workload. A municipal pilot would need to measure actual consumption and have staff check whether the answers identify the right spending discrepancies. [Recorded API inputs and results](reports/audit_scenarios.json) · [Proposed pilot](docs/ROADMAP.md)

## How EcoMind chooses

1. **Identify the job.** The task description and file type guide the default requirements and suggested answer length.
2. **Filter the candidates.** EcoMind checks benchmark quality, time to first output and generation speed. If no model meets the requirements, the app reports that outcome.
3. **Compare the trade-offs.** Among the eligible options, EcoMind keeps those for which improving one criterion would mean giving up something on another. It uses the employee’s environmental priorities to choose among them.
4. **Explain the choice.** The result shows the recommended variant and its supporting figures. The annual comparison keeps the task, date, workload and answer length consistent.

### Follow one request through the engine

**From words to a task.** The file type narrows the list of possible tasks. EcoMind compares the employee’s wording with short task descriptions using TF-IDF and cosine similarity. In plain language, distinctive words count more than common ones, and the closest description supplies the task. If no words provide a useful match, the app uses the file type’s default task and identifies that fallback in its response. Phrases such as *« concis »* or *« détaillé »* can change the suggested answer length.

**From a task to a shortlist.** EcoMind selects the most recent comparable snapshot for the requested answer length. It looks at published benchmark scores relevant to the task, rescales them within that group and averages the available scores for each sufficiently covered variant. A score of 56.88/100 describes relative benchmark performance in that group. Actual accuracy on a municipal spreadsheet requires a separate evaluation. Candidates must also meet the speed limits and have complete impact estimates. [Decision methodology](docs/METHODOLOGY.md)

**From a shortlist to a choice.** The results compare three ways to choose from the same eligible group.

| Strategy | Question it answers |
| --- | --- |
| Quality reference | Which eligible model scores highest on the task’s benchmarks? This is the reference for the default savings comparison. |
| Weighted choice | Which model scores best under the selected weights for quality, speed and sustainability? |
| Environmental choice | Which eligible models offer a trade-off across electricity, carbon and water? Remove a model if another is at least as good on all three and better on one. Rank the remaining options using the environmental priorities. |

The remaining environmental options are called the **Pareto frontier**. For example, two eligible models can both stay on the list if one uses less electricity while the other uses less water. The user’s priorities then matter. [Frontier implementation](backend/recommendation/pareto.py)

## Dataset and experiments

One observation describes a named model variant on a particular date at a particular answer length. The official CSV covers **59,926 rows, 82 model names, 8 providers and 402 dates**, from 10 September 2025 through 18 November 2026. Its field called `Query Length` counts **generated output tokens**. The supported budgets are 300, 1,000, 1,500 and 2,000 tokens. The 2,000-token records end on 7 July 2026, so changing the budget can also change the comparison date.

**What cleaning preserves.** The pipeline keeps all 59,926 rows and reduces 109 columns to 33 covering identity, quality, speed and footprint. Model variants can share an API identifier, so the variant name is retained. There are 501 conflicting date–variant–budget keys involving 1,020 rows. The cleaned data preserves them for inspection, while the recommendation engine excludes unresolved ambiguities from the affected comparison. Five rows lack complete environmental targets and are excluded from training and evaluation. [Data quality report](reports/data_quality_report.json) · [Column selection](reports/feature_selection.csv)

**What the experiment predicts.** The ML Lab estimates electricity in watt-hours (Wh), carbon emissions in grams of CO₂ equivalent (gCO₂e) and water in millilitres (mL) per request. Its inputs are the variant, provider, size category, hardware, host, context window and output budget. Keeping environmental totals and their derivatives out of the inputs prevents a predictor from learning the answer from a restatement of the target.

**How the test works.** The team trained on the earliest 281 dates, chose model settings using the next 60, and tested the frozen models on the final 61. The table shows mean normalized absolute error on those final dates. It averages the size of the prediction errors after scaling each measure by its training mean. **Smaller is better.**

| Method | What it does | Test error |
| --- | --- | ---: |
| Training mean | Uses the same historical average for each request | 0.77822 |
| Ridge regression | Fits a linear relationship while limiting extreme coefficients | 0.26625 |
| Random forest | Averages predictions from many decision trees | 0.15741 |
| Extra Trees | Averages trees built with more randomized splits | 0.15512 |
| Histogram gradient boosting | Builds trees in sequence to correct earlier errors | 0.15403 |
| Last known observation | Reuses the latest training estimate for the matching variant, budget, host and hardware | **0.01291** |

Gradient boosting was the best trained method on validation. Reusing the latest known value did better on the test dates because estimates often repeated. This finding explains a design choice: the recommender uses comparable official observations, while the ML Lab shows predictions separately. Performance on a previously unseen model remains an open question. [Full comparison](reports/model_comparison.csv) · [Training settings](reports/training_metadata.json)

## How the annual estimate works

The simulator scales each per-request estimate to the same workload. For electricity, the municipal example works out as follows.

| Step | Calculation |
| --- | --- |
| Annual volume | 50 employees × 10 requests per day × 220 working days = **110,000 requests** |
| Recommended model | About 3.5492 Wh per request × 110,000 ÷ 1,000 ≈ **390.41 kWh** |
| Quality reference | About 6.2792 Wh per request × 110,000 ÷ 1,000 ≈ **690.71 kWh** |
| Estimated reduction | 690.71 − 390.41 ≈ **300.30 kWh**, or **43.48%** of the reference |

Carbon and water use the same arithmetic, converting grams to kilograms and millilitres to litres. A negative saving means the recommendation increases that measure. A zero reference leaves the percentage undefined. Doubling the request count doubles the projected annual quantities if per-request use stays constant. The source’s standard deviations describe variation in its modeled estimates. Field measurements would be needed to establish local consumption. [Calculator](backend/impact/calculator.py) · [Recorded values before rounding](reports/audit_scenarios.json)

## Explore the interface

| Page | What you can do there |
| --- | --- |
| Overview | See the catalogue’s coverage and enter a scenario. |
| Finder | Describe a task or adjust its quality, speed, output length and workload settings. |
| Results | Inspect the recommended model, supporting figures, alternatives and suggested prompt. |
| Impact simulator | Compare annual footprints for the same task and volume. |
| Data Lab | Inspect the cleaned observations, missing values, selected fields and charts. |
| ML Lab | Compare predictions with catalogue estimates and inspect errors on later dates. |
| EcoMind Academy | Find learning resources for the selected provider and task. Language and learning preferences affect the learning path after model selection. |
| Methodology | Look up definitions, comparison rules and study limitations. |

### How the pieces connect

```mermaid
flowchart LR
  CSV[Competition CSV] --> Clean[Cleaned observations]
  Clean --> Rank[Model recommendations]
  Rank --> Annual[Annual comparisons]
  Clean --> Train[Offline training]
  Train --> Lab[ML models and evaluation reports]
  Resources[Learning resource catalogue] --> Academy[Learning paths]
  Rank --> API[FastAPI]
  Annual --> API
  Lab --> API
  Academy --> API
  API --> UI[React interface]
```

Inspection, cleaning and model training run during preparation. When an employee requests a recommendation, the local API uses the prepared data and returns the choice to the interface. The employee can then copy the suggested prompt for use in the chosen model.

## Run locally

The project documents a Windows setup with **Python 3.10.11 (64-bit), Node.js 24.16.0 and npm 11.13.0**. Run the following PowerShell commands from the project root, alongside `requirements.txt`.

**Supply the competition dataset first.** Place the official CSV in the project root as `master_environmental_dataset.csv` or `master_environmental_dataset (1).csv`. If it lives elsewhere, set `$env:ECOMIND_RAW_DATASET` to its full path before running the data commands. The raw CSV and trained models are excluded from Git.

**Prepare the data, train the models and install the interface.**

```powershell
python -m venv .venv
$python = ".\.venv\Scripts\python.exe"
& $python -m pip install -r requirements.txt
& $python -m backend.data.inspect_dataset
& $python -m backend.data.clean_dataset
& $python -m backend.data.eda
& $python -m backend.ml.train
npm.cmd --prefix frontend ci
```

**Start the API in one terminal.**

```powershell
.\.venv\Scripts\python.exe -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
```

**Start the interface in a second terminal.**

```powershell
npm.cmd --prefix frontend run dev
```

Open the [local app](http://127.0.0.1:5173/) or explore the [interactive API documentation](http://127.0.0.1:8000/docs). On macOS or Linux, use `.venv/bin/python` and `npm` in place of the Windows executables.

### Try the API directly

With the API running, send a task description and its file type. The response includes the detected task, applied settings and recommendation.

```powershell
$body = @{
    prompt = "Résume le rapport en cinq points et indique les principales décisions."
    input_type = "pdf"
} | ConvertTo-Json

Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:8000/api/recommend-prompt" -ContentType "application/json; charset=utf-8" -Body $body
```

For the exact municipal example, call the structured scenario endpoint. This sets the organization and task explicitly and uses the documented defaults for the other fields.

```powershell
$scenario = @{ organization = "municipality"; input_type = "excel"; task = "data_analysis" } | ConvertTo-Json
$result = Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:8000/api/recommend" -ContentType "application/json" -Body $scenario
$result.status
$result.recommendation | Select-Object model, quality, latency, throughput, estimate_source
$result.annual.energy
```

**Reading the response.** `cohort` identifies the snapshot and how many candidates qualified. `tokens` is the output budget. `strategies` contains the choices under the different ranking rules, and `annual` contains reference totals, recommended totals and savings for each measure. A valid scenario can return `no_feasible_model` and a null recommendation. Use the cohort counts to find which requirement ruled out the candidates.

| Endpoint | Use |
| --- | --- |
| `GET /api/health` | Check whether required data, reports and model files are present. |
| `GET /api/tasks`, `GET /api/models` | Discover supported tasks, file types, models and output budgets. |
| `POST /api/recommend-prompt` | Send a description and file type. Read the inferred task in `interpretation`, settings in `request` and recommendation in `result`. |
| `POST /api/recommend`, `POST /api/compare-strategies` | Use explicit scenario settings and inspect the eligible candidates and strategy choices. |
| `POST /api/simulate-impact` | Compare footprints under a specified workload, optionally naming the reference and recommended models. |
| `POST /api/predict-impact` | Supply a catalogue model and supported token budget. Compare `predictions` with `dataset_estimate`. |
| `GET /api/dataset/summary`, `GET /api/ml/metrics` | Inspect dataset coverage and evaluation results. |
| `GET /api/learning/resources`, `POST /api/learning/recommend` | Browse the resource catalogue or request a learning path for a model and task. |

See the [request and response definitions](backend/app/schemas.py) for allowed values and field limits. With the server running, [Swagger UI](http://127.0.0.1:8000/docs) lists every route and lets you try it.

### Run the project checks

```powershell
.\.venv\Scripts\python.exe -m pytest -q
npm.cmd --prefix frontend run lint
npm.cmd --prefix frontend run typecheck
npm.cmd --prefix frontend run build
```

With both local servers running, use `.\.venv\Scripts\python.exe -m backend.app.audit` to exercise the HTTP scenarios and `npm.cmd --prefix frontend run test:browser` to run the browser checks. The browser check uses Microsoft Edge by default. See [.env.example](.env.example) for local configuration examples.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Preparation cannot find the CSV | Run from the project root and check the filename. For a CSV elsewhere, set `$env:ECOMIND_RAW_DATASET = "C:\path\to\your\dataset.csv"` in the same PowerShell session. |
| The interface opens but shows no data | Check the API on port 8000 and the Vite interface on port 5173. Vite forwards local `/api` requests to FastAPI. |
| Health returns `degraded`, or an endpoint returns HTTP 503 | Check the `missing` list from `/api/health`. Rerun cleaning for a missing cleaned CSV, analysis for missing dataset charts, or training for missing models and prediction reports. |
| An API request returns HTTP 422 | Read `detail`. Check that the task matches the file type and that the requested output budget is one of the four supported values. |
| No model qualifies | Review minimum quality, time to first output and generation speed. Change a threshold only if the employee can accept that trade-off. |
| A result differs from the demo | Compare task, snapshot, output budget, thresholds and priorities. Check annual volume when comparing projected totals. |

For a separate frontend host, configure `VITE_API_URL` before building and allow the frontend origin in `ECOMIND_CORS_ORIGINS`. The default development setup uses the local Vite proxy. [Configuration examples](.env.example) · [Vite configuration](frontend/vite.config.ts)

## What a pilot would establish

The project demonstrates reproducible decisions on the competition catalogue. Its evidence covers benchmark suitability, recorded speed and modeled environmental impact. Three questions remain for a public office considering a pilot.

1. **Does the answer help staff do the job?** Have employees score answers on consented, anonymized examples using criteria agreed in advance.
2. **How long does the whole job take?** Measure time to a usable answer on the intended infrastructure, including generation and review.
3. **How much does the office actually consume?** Compare local measurements with a model-selection policy chosen before the pilot. Account for workload changes when interpreting annual savings.

API prices, human task accuracy and measurements on Tunisian infrastructure are outside the reported evaluation. [Pilot roadmap](docs/ROADMAP.md)

## Explore the project

| Where to look | What you’ll find |
| --- | --- |
| [Recommendation engine](backend/recommendation/) | Quality and speed filters, output budgets and model selection |
| [Impact calculations](backend/impact/) | Per-request footprints and annual comparisons |
| [Data preparation](backend/data/) and [machine learning](backend/ml/) | Dataset inspection, cleaning, training and evaluation |
| [Frontend](frontend/) and [API](backend/app/) | React and TypeScript interface backed by FastAPI |
| [Final project report](reports/FINAL_PROJECT_REPORT.md) | Results and limitations for the hackathon jury |
| [Data sources](docs/EXTERNAL_DATA_SOURCES.md) | Provenance of the data used in the project |

## License

The project code is released under the [MIT License](LICENSE). The competition brief and official dataset are subject to the organizers’ distribution terms.
