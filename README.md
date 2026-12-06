<p align="center">
  <img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExcnQ2MmJldG1kdThudTlmYnpubzJocjM4bm9xZ2Q4Z3gwbHZqMzM1YSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/M9gbBd9nbDrOTu1Mqx/giphy.gif" width="80px" alt="Waving hand animation">
</p>

<h1 align="center">Hi there 👋, I'm Mahdy Firmansyah</h1>

<h3 align="center">Physics graduate (Medical Physics) building machine learning for medical imaging and health tech</h3>

<p align="center">Based in Banjarmasin, Indonesia. Open to junior roles in data science, machine learning and AI engineering, especially in health tech.</p>

<p align="center">
  <img src="https://media.giphy.com/media/qgQUggAC3Pfv687qPC/giphy.gif" alt="Machine learning animation" width="100%">
</p>

## About

I graduated in 2026 with a B.Sc. in Physics (Medical Physics focus) from Universitas Lambung Mangkurat, and I teach myself to ship machine learning that is tested honestly: patient-level data splits, confidence intervals and robustness checks rather than a single accuracy number. I completed the Machine Learning cohort of the Asah program 2025 by Dicoding and Accenture, and did a medical physics internship at RSUD Ulin.

## Featured project

### [rt-imaging-mcp](https://github.com/MLwithDyy/rt-imaging-mcp)

Local, read-only Model Context Protocol (MCP) server that lets AI agents inspect DICOM, NIfTI, and radiotherapy files (RTSTRUCT, RTDOSE, RTPLAN) with PHI-safe output by default.

- Strict tag allowlist, TG-263-style structure name filtering, single-root sandboxing, and static tests enforcing zero write or network operations
- Approximate DVH metrics (D95, D2, V20 Gy) checked against analytical phantoms and dicompyler-core across 39 structures (mean dose, D50, and D2 within tolerance; remaining D95/V(t) gaps and pre-alpha status documented openly)
- Published on PyPI (`uvx rt-imaging-mcp`) with CI across Python 3.11–3.13 on Linux and Windows

[Code](https://github.com/MLwithDyy/rt-imaging-mcp) | [PyPI](https://pypi.org/project/rt-imaging-mcp/)

### [rt-qa-agent](https://github.com/MLwithDyy/rt-qa-agent)

Deterministic AI-assisted Quality Assurance (QA) audit agent for radiation therapy treatment plans (RTPLAN, RTSTRUCT, RTDOSE), built on top of `rt-imaging-mcp`.

- Zero LLM arithmetic: DVH metrics (D95, D0.03cc, V20Gy) are computed deterministically by `rt-imaging-mcp` and threshold comparisons are executed strictly in Python via Pydantic AI tools
- Audits beam parameters, AAPM TG-263 structure naming compliance, and OAR dose constraints against YAML clinical protocols (RTOG 0813 Lung SBRT, EMBRACE-II Cervix EBRT, RTOG 1016 Head & Neck IMRT) into a schema-enforced `QAAuditReport`
- Includes PHI-safe local directory sandboxing with dynamic ROI allowlisting, synthetic DICOM test data generation, a Streamlit dashboard, and automated Pytest CI

[Code](https://github.com/MLwithDyy/rt-qa-agent) | [Live demo](https://adaptive-radiotherapy-ncjaqvdbk5uqezpj9cjyba.streamlit.app/)

### [Pneumonia chest X-ray classifier](https://github.com/MLwithDyy/pneumonia-cxr)

ResNet50 classifier for pediatric chest X-rays, with a live demo that runs entirely in the browser.

- Test AUROC 0.988 (95% CI 0.979 to 0.995), sensitivity 0.978, specificity 0.923
- Removed 50% duplicate images and split by patient ID to avoid data leakage
- Checked robustness with Grad-CAM, occlusion tests and simple baselines, and documented the limits
- Deployed as an in-browser ONNX demo and as a FastAPI + Docker service

[Code](https://github.com/MLwithDyy/pneumonia-cxr) | [Live demo](https://huggingface.co/spaces/DyyFirm/pneumonia-cxr)

### [MedPhys RAG](https://github.com/MLwithDyy/medphys-rag)

Cited Q&A over 33 open-access medical physics papers, English and Indonesian, with refusal when the documents do not contain the answer.

- Refused 10/10 out-of-corpus questions; 95% of answers faithful to the cited text (manual check on 40 answers)
- Hybrid dense + BM25 retrieval, evaluated on 50 hand-written questions with confidence intervals and a documented failure analysis

[Code](https://github.com/MLwithDyy/medphys-rag) | [Live demo](https://huggingface.co/spaces/DyyFirm/medphys-rag)

### [Life expectancy across Indonesian provinces](https://github.com/MLwithDyy/indonesia-life-expectancy-by-province)

Pre-planned analysis of life expectancy and socio-economic factors across 38 provinces (BPS 2024), with an interactive dashboard.

- Analysis plan fixed before the analysis; bootstrap intervals and sensitivity checks reported even when results were weak
- Poverty and sanitation relate to life expectancy (rho -0.65 and +0.66); the relation weakens but holds without the six Papua provinces

[Code](https://github.com/MLwithDyy/indonesia-life-expectancy-by-province) | [Live dashboard](https://indonesia-life-expectancy-by-province-49pudwdszxhgxkepeuveba.streamlit.app/)

### [Gamma index from scratch](https://github.com/MLwithDyy/gamma-index-from-scratch)

Tested implementation of the gamma index, the standard comparison used in radiotherapy quality assurance, with a study of how pass rates respond to controlled errors.

- 13 unit tests with answers derived on paper (shifts, scale errors, global and local normalisation), run in CI on every push
- Plan and expectations fixed before the scenarios were run; mismatches reported openly: local gamma had not fully converged with the search step, and pass rates are nearly blind to random noise unless the distance criterion is tight

[Code](https://github.com/MLwithDyy/gamma-index-from-scratch) | [Results](https://github.com/MLwithDyy/gamma-index-from-scratch/tree/main/results)

## Earlier work

- **AEGIS:** predictive maintenance copilot built with a team (LangChain agent, XGBoost and Isolation Forest for anomaly detection and fault diagnosis)
- **Adaptive radiotherapy research:** machine learning to predict patient anatomy variation for cervical cancer planning
- **Hyscell:** smart hydroponic system using IoT and solar energy

## Recognition

- 2nd place, KMI AWARD XV 2024, Manufacture and Applied Technology category
- National Outstanding Student (Mahasiswa Berprestasi) of FMIPA ULM, 2024

## Tools

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?logo=onnx&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

NumPy, pandas, Matplotlib, LangChain, Model Context Protocol (MCP), XGBoost, Google Colab.

## Contact

- Email: mahdyfirmansyah@gmail.com
- LinkedIn: [mahdyfirmansyah](https://www.linkedin.com/in/mahdyfirmansyah/)
