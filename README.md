# 🔥 Limiar — Dashboard Workspace

**Science. Technology. Safety.**  
*Know where fire stops.*

[![NASA Space Apps Challenge 2026](https://shields.io)](https://limiar.framer.website)
[![Challenge](https://shields.io)](https://limiar.framer.website)
[![Landing Page](https://shields.io)](https://limiar.framer.website)

**Limiar** (*“threshold”* in Portuguese) is an evidence-first combustion research workspace built for the **NASA Space Apps Challenge 2026 ("Flame in Freefall")** [https://limiar.framer.website](https://limiar.framer.website). It turns NASA's **Physical Sciences Informatics (PSI)** records into a transparent decision tool for fire-safety engineers, researchers, professors, and students—answering *"what has NASA actually measured about a flame like this one, and where does the evidence end?"* [https://limiar.framer.website](https://limiar.framer.website)

* 🌐 **Landing Page:** [limiar.framer.website](https://limiar.framer.website)
* 📂 **Project Demonstration & Docs:** [Google Drive Folder](https://drive.google.com/drive/u/0/folders/1mZ9eMMJBYVEuMascbl0v12-RyWxneTcl)

---

## 🚀 The Problem & Mission

Public microgravity combustion datasets in NASA's PSI repository are hard to discover, compare, and interpret. Meanwhile, future lunar habitats are expected to operate around **30%+ O₂ at ≤10.2 psi**, where materials ignite and spread more easily—yet **PSI currently holds zero partial-gravity combustion data** [https://limiar.framer.website](https://limiar.framer.website).

Limiar makes experimental boundaries, model extrapolations, and missing evidence explicit:
* **Strict Provenance:** Every number carries a provenance label (`verified`, `estimated from figure`, `unreviewed`) and traces back to **16 primary papers and reports** [https://limiar.framer.website](https://limiar.framer.website).
* **Honest Boundaries:** Partial-gravity estimates for the Moon and Mars are explicitly flagged as extrapolations.
* **Adaptive Depth:** A **Neutral / Student / Professor / Engineer** switch adjusts explanation depth without altering underlying data.
* **Grounded Assistant:** The AI assistant explains structured outputs only and never fabricates numerical data.

---

## 🛠️ Workspace Architecture

The dashboard consists of **8 core analytical tabs**, a **Node Workspace**, and a **Source-Grounded Assistant** [https://limiar.framer.website](https://limiar.framer.website):

### 01 · Experiment Planner
Configure **fuel, oxygen, pressure, and gravity** (or load presets: *Challenge lunar habitat bound*, *Early Artemis lunar habitat*, *ISS cabin*, *Spacesuit*, *SoFIE-GEL case*) to generate five cited outputs (exportable as JSON):
1. **Prior Art:** Closest measured sources ranked by axis matches, complete with *"Why this rank"* breakdowns.
2. **Gaps:** Identifies exact parameter combinations where no single source—or PSI as a whole—has coverage.
3. **Next Experiment:** Rule-based experimental design specifying variables to hold/vary, target platform (e.g., parabolic flight), and expected uncertainty.
4. **Prediction:** Exploratory model outputs (such as `MARGIN-Spread` log-odds) paired with out-of-domain checks and nearest real test cases.
5. **Brief:** A verifiable written summary composed strictly from the four structured outputs above (with a deterministic no-AI template option).

### 02 · Investigations
Ranks **23 NASA PSI combustion investigations** (including *ACME CFI-G, BASS, BASS-II, SAFFIRE-I/II/III, FLEX, FLEX-2, SAME, SAME-R, SLICE, SPICE*, and more) using an adjustable, seven-feature weighted score. Filter by habitat environment (*spacecraft, space station, Moon base, pressurized rover*) and safety pillar (*prevention, detection, suppression, complementary*), inspect row-level ranking breakdowns, and export as CSV.

### 03 · Compare
Inspect **2 to 4 investigations side by side** with experimental differences highlighted rather than averaged away (*"Same question, different tests."*).

### 04 · Coverage and Gaps
Visualizes measured sources as bounding boxes on an **Oxygen × Pressure** map against your target experiment cross. Highlights verified gaps—such as the absence of partial-gravity PSI data (ahead of *LUCI* and *FM2*) and the lack of *FLEX* tests at ≥30% O₂ and ≤10.2 psi—with one-click conversion from any gap into a proposed experiment [https://limiar.framer.website](https://limiar.framer.website).

### 05 · Evidence
Interactive analysis of **39 oxygen-extinction points** for 4 cm PMMA spheres at 1 atm in microgravity on the ISS (*SoFIE-GEL*, T'ien et al. 2025: 5 verified from Table 2, 34 extracted from Figure 8). Includes regime classification (*quenching, in-between, stagnation blow-off, total blow-off*), an in-browser quadratic trend fit in $\log_{10}(\text{flow})$ with a 90% prediction band, validity warnings, and CSV export.

### 06 – 08 · Estimator, Models & Sources
* **Models & Estimator:** Two exploratory models accompanied by model cards, held-out validation results, and domain validity checks.
* **Sources:** Full bibliography and traceability across all 16 source papers and NASA PSI datasets.

### Node Workspace & Assistant
* **Node Workspace:** Visual node-based canvas for connecting experiments, datasets, and custom analysis flows [https://limiar.framer.website](https://limiar.framer.website).
* **Assistant:** Conversational guide constrained strictly to explaining computed workspace outputs [https://limiar.framer.website](https://limiar.framer.website).

---

## 💻 Local Development

```bash
# Clone the dashboard repository
git clone https://github.com
cd limiar-dashboard

# Install dependencies
npm install

# Run the local development server
npm run dev
```

*(Deployed via Vercel and linked from [limiar.framer.website](https://limiar.framer.website)).*

---

## 👥 Team & Alignment

* **Elias Aguiar de Moraes** — Dashboard development, AI model training, project planning & structure [https://limiar.framer.website](https://limiar.framer.website).
* **Iker Torres Serpa** — Research, initial sample collection, project planning & structure [https://limiar.framer.website](https://limiar.framer.website).
* **Maria Eduarda Machado Mendes** — Framer website design, data extraction, project planning & structure [https://limiar.framer.website](https://limiar.framer.website).

**UN SDG Alignment:** SDG 9 (*Industry, Innovation and Infrastructure*), SDG 3 (*Good Health and Well-being* — crew safety context without clinical claims), and SDG 17 (*Partnerships for the Goals*) [https://limiar.framer.website](https://limiar.framer.website).
