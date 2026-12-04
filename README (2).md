# 🤖 Autonomous AI Decision Simulator

A Python OOP decision-support simulator that evaluates competing actions under uncertainty using multi-criteria scoring, hard constraints, Monte Carlo simulation, sensitivity analysis, and explainable reports.

## ✨ Features
- Scenario and action modeling with Python dataclasses
- Weighted multi-criteria decision analysis (MCDA)
- Hard-constraint validation and feasibility checks
- Monte Carlo simulation for uncertain outcomes
- Win-frequency summaries across simulated runs
- Criterion-weight sensitivity analysis
- Explainable recommendations and JSON export
- Visual analytics with Pandas and Matplotlib

## 🏗️ Architecture
```text
DecisionScenario
      |
      v
ScenarioValidator ---- ConstraintEngine
      |
      v
DecisionScorer (MCDA)
      |
      +----> Ranking & Feasibility
      |
      v
MonteCarloSimulator <---- OutcomeSampler
      |
      v
Sensitivity Analysis
      |
      v
DecisionExplainer
      |
      v
DecisionPackageExporter
```

## 📁 Repository structure
```text
autonomous-ai-decision-simulator/
├── autonomous_ai_decision_simulator.ipynb
├── README.md
└── requirements.txt
```

## 🛠️ Tech stack
- Python 3.10+
- Object-Oriented Programming
- Jupyter Notebook
- Pandas
- Matplotlib

## ⚙️ Installation
```bash
git clone https://github.com/<your-username>/autonomous-ai-decision-simulator.git
cd autonomous-ai-decision-simulator

python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook
```
Open `autonomous_ai_decision_simulator.ipynb` and run cells from top to bottom.

## 🧩 Core components
| Component | Responsibility |
|---|---|
| `DecisionScenario` | Stores scenario context, criteria, actions, constraints, uncertainty |
| `ScenarioValidator` | Validates scenario structure and weights |
| `ConstraintEngine` | Checks hard action constraints |
| `DecisionScorer` | Calculates normalized weighted scores |
| `OutcomeSampler` | Samples uncertain action attributes |
| `MonteCarloSimulator` | Repeats scenario ranking under uncertainty |
| `DecisionExplainer` | Produces transparent recommendation rationale |
| `DecisionPackageExporter` | Exports analysis to JSON |

## 📊 Example scenario
The notebook compares four delivery-recovery strategies across service quality, delivery speed, cost, and operational risk. It ranks feasible alternatives, simulates uncertain outcomes, explores criterion-weight sensitivity, and generates an explainable report.

## 📈 Methods
- **MCDA:** normalizes criterion values across alternatives and applies configurable weights.
- **Constraints:** excludes alternatives that violate numeric limits.
- **Monte Carlo:** samples uncertain values and repeats the ranking process.
- **Sensitivity analysis:** explores how changing a criterion weight affects the leading action.

## ⚠️ Limitations & responsible use
This is an educational synthetic decision-support prototype. It does not connect to live systems or execute actions. Example data, weights, and distributions are illustrative. Monte Carlo results depend on assumptions and are not calibrated probabilities of real-world success. Recommendations in consequential settings require domain validation and human approval.

## 🔮 Future enhancements
- Real-world data connectors and scenario versioning
- Correlated uncertainty and calibrated distributions
- Pareto-front and robust optimization
- LLM-generated evidence-grounded scenario summaries
- Human approval workflows and audit trails
- Streamlit dashboard and API service
- Bias, fairness, and safety evaluation

## 📄 License
Add a LICENSE file before distributing this repository. MIT is a common permissive option.
