# How AI can help search for antibiotic candidates

**Research entry 13 · Illustrative computational exercise on synthetic data**

## Source

Stokes et al. (2020). A deep learning approach to antibiotic discovery. *Cell*. https://doi.org/10.1016/j.cell.2020.01.021

## Research motivation

Antibiotic discovery is not simply a question of searching a larger list of molecules. A useful candidate must have biological activity, and investigating unfamiliar chemical space can be expensive. Machine learning provides a way to prioritize questions for experiments.

## Methods and evidence

The researchers used a predictive model to rank molecules for antibacterial activity and followed promising predictions with experimental evaluation. The study linked computational prioritization with biological testing rather than treating software scores as the final outcome.

## Finding

The work identified candidates including halicin and illustrated the potential of combining data-driven screening with experimental confirmation. Its significance lies in the connection between prediction and testing, not in an assumption that an algorithm can replace the entire drug development process.

## Critical appraisal

Predictive performance depends on training data and the chemical space represented. Laboratory activity does not establish human safety or efficacy. Results require independent assessment, and resistance or toxicity must not be inferred from a ranking score alone.

## Computational or methodological companion

Illustrate precision-at-k with invented anonymous candidate scores and labels; no compounds, structures or biological screening protocol.

**Evidence classification:** Fictional teaching data — not original paper measurements.

![Generated analysis chart](chart.png)

### Reproduce the companion

From this folder, run:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python analysis.py
```

Files: `data.json` (inputs and provenance), `analysis.py` (runnable demonstration), `analysis.ipynb` (editable notebook), `results.csv` and `chart.png` (generated outputs). The Python script was executed; the notebook is supplied as equivalent source. This is not a full paper reproduction. No experimental results, model improvements, clinical predictions or patient-level findings are claimed.

## Next research question

I see this as a good example of the scientific loop: computational models suggest where to look, experiments provide evidence, and the evidence can improve the next model. The goal is not to replace biologists but to help them use limited experimental resources thoughtfully.

## Publication links

Add the URL of your matching Medium article after publication. Keep this as a paper-review and educational-analysis entry rather than presenting it as original scientific research.

