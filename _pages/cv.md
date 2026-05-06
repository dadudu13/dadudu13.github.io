---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

A PDF copy of my CV is available [here](/files/cv.pdf).

Education
======
* **Ph.D., Biomedical Informatics**, The University of Texas Health Science Center at Houston, 2021 – 2025
  * Dean's Excellent Award · GPA 3.85
* **M.S., Public Health (Biostatistics)**, Emory University, Atlanta, 2018 – 2020
* **B.S., Animal Sciences**, Zhejiang University, Hangzhou, China, 2014 – 2018
  * Honors Student, College of Animal Sciences

Research Experience
======
**LLM for Condition Detection & Workflow Automation** &nbsp;&nbsp;&nbsp;&nbsp; *2023 – 2025*  
*Graduate Researcher · Beth Israel Deaconess Medical Center, UChicago, UTHealth*
  * Developed **SAFE-AI**, an ontology-driven, agentic LLM framework that integrates domain expertise into a computational graph — **98% accuracy and 90% F1** on high-stakes anomaly detection.
  * Engineered ontology-guided LLM pipelines that convert unstructured eligibility criteria into computable representations, achieving **95% entity-normalization accuracy** for patient matching.
  * Designed an LLM-driven structured-extraction pipeline for automated form population from free-text inputs, lifting two low-performance entities from **54% / 62% to 100%** and cutting **>80%** of manual review and data-entry time.
  * Built a scalable LLM classification framework that maps **100K+ unstructured records** into standardized condition categories using few-shot prompting and human-in-the-loop refinement.

**AI for Temporal Modeling & Causal Discovery** &nbsp;&nbsp;&nbsp;&nbsp; *2021 – 2025*  
*Graduate Researcher · UTHealth*
  * Developed a GRU-based deep temporal clustering model to learn representations from multivariate longitudinal data, identifying latent progression patterns and improving clustering reproducibility, stability, and statistical significance.
  * Implemented RNNs with attention mechanisms to handle irregular observation sequences and capture dynamic progression trajectories — enabling early-stage pattern detection and benchmarking for temporal prediction.
  * Applied causal-forest algorithms across multi-source datasets to estimate heterogeneous treatment effects and uncover subpopulation-specific response factors.

Technical Skills
======
* **Programming & Data Science:** Python (PyTorch, scikit-learn, Pandas, NumPy, SciPy), R, SQL, SAS; statistical modeling, feature engineering, data mining; DBeaver
* **Machine Learning & AI:** Deep Learning, LLMs, NLP (text embedding, classification), prompt engineering, fine-tuning, RAG, LangChain, Hugging Face, AutoML, CausalML
* **ML Engineering & MLOps:** End-to-end ML pipelines, model evaluation & validation, drift detection, monitoring, reproducible experimentation, model governance
* **DevOps & Cloud:** Git, Docker, Linux, Azure, AWS, GitHub Actions (CI/CD), Streamlit
* **Domain:** Large-scale EHR data (structured & unstructured), clinical trial data

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Community Involvement
======
* **External reviewer** — 2022 IEEE ICHI; 2023 IEEE BIBM
* **Independent reviewer** — 2023 and 2024 AMIA Annual Symposium
* **Student volunteer** — 2023 IEEE ICHI
* **Presenter** — 2023 MSBMI poster sessions and research seminars
* **Presenter** — 2024 AMIA Annual Symposium, Student Paper Session

Awards
======
* Dean's Excellent Award, UTHealth, 2024
* Honors Student, College of Animal Sciences, Zhejiang University
