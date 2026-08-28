---
title: "PyPhysAnnot: A Python Toolbox for Physiological Signal Annotation"
excerpt: "Open-source GUI toolbox for annotating and processing noisy physiological signals (ECG, PPG, respiration, blood pressure) collected inside and outside the MRI environment.<br/><img src='https://hpfisher3.github.io/PyPhysAnnot/assets/pyphysannot_logo.png'>"
collection: portfolio
---

PyPhysAnnot is a Python package I built to solve a recurring problem in my own research: manually annotating peaks and troughs in noisy cardiac, respiratory, and blood-pressure signals collected during simultaneous PET-EEG-fMRI scanning. It provides an interactive GUI for multi-signal peak/trough editing, real-time interval display, automatic flagging of likely missing or extra annotations, and postprocessing outputs used directly in neuroimaging pipelines (MR trigger detection, RETROICOR regressors, RVT, and HRV-based BOLD correction).

The package supports LabChart, BIDS, and plain-text data formats, and is designed to be usable both as a standalone annotation tool and as part of a larger physiological-preprocessing pipeline.

- **Docs & installation:** [hpfisher3.github.io/PyPhysAnnot](https://hpfisher3.github.io/PyPhysAnnot/)
- **Status:** pre-release, early access sign-up available on the docs site
