# Analysis and Detection of Synthetic and Manipulated Evidence in Food Refund Claims

**Course:** Modern Communication Systems (25EC2205E)
**Faculty:** Prof. Ashwini Kumar Varma
**Student:** Mohammed Saif,deepak,karthik,jashwanth(4,56,59,46)
**Institution:** [KL university]

## Overview

Semester project investigating GenAI-fabricated food-refund evidence on delivery
platforms. Proposes a Tiered Multimodal Evidence Verification Engine (TMEVE)
fusing behavioral metadata analysis with deep visual forensics (ResNet18 + frozen CLIP).

## Repository Structure

- `docs/` — Literature Review 1, Viva Prep Guide, figures
- `literature/` — Verified references and downloaded open-access papers
- `data/` — Benchmark dataset (Weeks 2-4)
- `src/` — Implementation code (Weeks 4-7)
- `notebooks/` — Exploratory analysis

## Week 1 Status

- [x] Threat landscape scoped under MCS 25EC2205E
- [x] Literature review completed with verified citations
- [x] Tiered system architecture specified
- [x] Runtime decision flowchart designed
- [x] Reference papers downloaded and catalogued

## Week 2 Plan

- [ ] Assemble benchmark dataset: authentic vs. diffusion-edited food images
- [ ] Generate synthetic claim metadata (timestamps, GPS, claim frequency)
- [ ] Test JPEG compression degradation on ResNet18 vs CLIP detection accuracy
- [ ] Implement Phase 1 baseline: Logistic Regression + Isolation Forest

## References

See `literature/references.bib` for the full verified bibliography.
