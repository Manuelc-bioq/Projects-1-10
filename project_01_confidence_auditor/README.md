# Project 01 — The Confidence Auditor

> *How reliable are AlphaFold's predictions, and what does low confidence actually mean biologically?*

First project of a self-directed series in computational protein design, developed alongside my Biochemistry degree.

> **Transparency note:** Code developed with AI assistance (Claude). Debugging, interpretation, and biological analysis are my own.

---

## What I did

Downloaded AlphaFold predictions for 10 proteins of varying size, fold type, and disorder, then extracted per-residue pLDDT scores using BioPython. Visualised the results as per-residue profiles and tier distribution bar charts (matplotlib).

**Proteins:** Ubiquitin · Hemoglobin β · Tau · p53 · BRCA1 · DNMT3A · Neurofibromin · Bcl-2-like 11 · Adiponectin · SARS-CoV-2 Spike

---

## Key findings

**1. Protein architecture predicts pLDDT heterogeneity more than size alone.**
Multi-domain proteins show high pLDDT within structured domains and sharp drops at linkers and termini — regions under no evolutionary pressure to maintain a specific conformation.

**2. Low pLDDT is not AlphaFold failing. It is AlphaFold being honest.**
Tau scores below 50 pLDDT across almost its entire sequence. This is correct — Tau is an intrinsically disordered protein (IDP). Its disorder enables it to interact with multiple partners and adopt different conformations on demand. A rigid structure would eliminate its function.

**3. High pLDDT reflects converging favourable factors.**
Hemoglobin β scores near-perfect confidence due to its deep MSA (found across all vertebrates), compact globular fold, and strong evolutionary conservation. When these align, AlphaFold's predictions are highly reliable.

---

## Tools

`Python` · `BioPython` · `NumPy` · `Matplotlib` · [AlphaFold DB](https://alphafold.ebi.ac.uk/)

---

## Files

```
confidence_auditor.py   — main script
plots/                  — pLDDT tier chart + per-residue profiles
```

---

*Part of a 10-project series in computational protein design — [see full repository](../../README.md)*
