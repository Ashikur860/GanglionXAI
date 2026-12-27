# GanglionXAI

**Leakage-Aware Ganglion Cyst Detection from Ultrasound with Sonographic-Feature Fusion and Explanation-Consistency Auditing on a Synthetic Phantom Benchmark** — Accepted, ICTRI 2026.

**Authors:** Mahtab Hasan, Shahriar Nazim Tousif, Md. Ashikur Rahaman — Department of CSE, Daffodil International University, Dhaka, Bangladesh.

## About
No public labelled ganglion cyst ultrasound dataset exists, so this work builds a clearly labelled **synthetic phantom benchmark** from literature-reported sonographic signs (anechoic/hypoechoic, multiloculated, septa, posterior enhancement): 2,400 images / 800 simulated cases, case-disjoint splitting with verified zero overlap, five ML baselines on 40 handcrafted sonographic features, three deep classifiers, a U-Net segmenter, validation-weighted fusion, and Grad-CAM / Integrated Gradients audited against ground-truth masks.

## Results (synthetic only)
- Fusion accuracy **93.9%**, ROC-AUC 0.983 on the synthetic test set
- U-Net segmentation Dice **95.1%**
- Explanation audit: only 18.0% (Grad-CAM) / 26.3% (Integrated Gradients) of saliency falls inside the lesion mask

## Limitations — decisive
This is a **synthetic phantom benchmark, not a clinical study**: simplified physics, no Doppler/motion/scanner artefacts, balanced prevalence, simulated mimics. Numbers show pipeline feasibility against simulator assumptions, never hospital performance. Next step is ethics-approved real ultrasound collection with expert masks and external-site validation.

## Contents
- `GanglionCyst_ICTRI2026_Ashikur_Rahaman.ipynb` — full executed notebook
- `paper/main.tex`, `paper/ref.bib` — paper source (figures/PDF not included in this repo)

## Run
Open the notebook in Google Colab or Jupyter and run top to bottom; phantom generation is included.
