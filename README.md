# Clinical Trial Attrition & Endpoint Analyzer (ClinicalTrials.gov)

A quantitative clinical operations pipeline in Python that queries real-world interventional study records from the **ClinicalTrials.gov REST API (v2)** to model phase-specific trial attrition and classify root causes of early study termination.

## Objectives
- Retrieve structured protocol, enrollment, phase, and status metadata across completed, terminated, withdrawn, and suspended interventional oncology trials.
- Quantify completion versus early attrition rates across **Phase 1 through Phase 4** clinical development stages.
- Apply rule-based NLP classification to unstructured `whyStopped` registry disclosures to isolate primary operational and scientific failure modes.

## Methodology
1. **Registry Ingestion (`requests`, `pandas`):** Programmatically queried the ClinicalTrials.gov v2 Studies endpoint with pagination handling, filtering for interventional study designs.
2. **Phase Attrition Modeling (`numpy`, `pandas`):** Standardized clinical phase groupings (`PHASE1`–`PHASE4`) and computed normalized phase-level completion vs. attrition proportions.
3. **Failure Mode Taxonomy:** Classified unstructured termination narratives into five operational categories:
   - Low Patient Accrual / Enrollment
   - Safety / Dose-Limiting Toxicity
   - Lack of Efficacy / Futility
   - Funding / Sponsor / Supply Shift
   - Other / Unspecified
4. **Interactive Visualization (`plotly`):** Exported standalone interactive stacked phase-outcome charts and horizontal termination-driver rankings for web embedding.

## Repository Structure
- `clinical_trial_attrition.ipynb` — End-to-end Jupyter Notebook covering API extraction, data cleaning, failure taxonomy classification, and visualization.
- `trial_phase_attrition.html` — Interactive stacked bar chart comparing completion vs. early attrition percentages across Phases 1–4.
- `trial_failure_drivers.html` — Interactive ranking of primary operational and clinical reasons for early trial termination.

## How to Run
```bash
pip install requests pandas numpy plotly
jupyter notebook clinical_trial_attrition.ipynb
