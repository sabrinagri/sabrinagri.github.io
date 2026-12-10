---
title: "Towards an accurate description of water confined in porous materials"
collection: research
image: /images/water.png
order: 1
references:
  - "[Achieving Accurate Prediction of Water Adsorption in Mildly Hydrophobic MOFs](https://doi.org/10.26434/chemrxiv.15011663/v1), ChemRxiv (2026)."
  - "[FLAMES - A flexible and extensible code for Monte Carlo simulations of nanoporous materials](https://chemrxiv.org/doi/abs/10.26434/chemrxiv.15004623/v2), ChemRxiv (2026)."
---

The intrinsically complex nature of confined water in microporous materials is mainly not well described by classical force fields and standard Monte Carlo approaches. To address these challenges, machine learning interatomic potentials (MLIPs) are an alternative to reach first-principles accuracy. Furthermore, standard grand canonical Monte Carlo approaches usually result in slow convergence and poor sampling. Transition matrix Monte Carlo (TMMC) can overcome these limitations. The combination of MLIPs and TMMC enabled decoding the complete adsorption mechanism of water, from the seeding point to pore filling and saturation. As important as developing accurate MLIPs, their deployment in Monte Carlo schemes for obtaining adsorption properties is crucial, which can be achieved in the Python-based code FLAMES.
