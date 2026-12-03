# Research proposal and project evolution

**Undergraduate Final Year Project — Xiamen University Malaysia, School of Computing and Data Science**

**Original proposal (20 June 2025):** Dual-Model AI Framework for Independent Stroke Risk Prediction and CT-Based Subtype Classification

**Final presentation title:** Towards Integrated Stroke Diagnosis Support: Clinical Risk Prediction with XGBoost and CT Subtype Classification with ResNet

[Download the original proposal (public PDF)](research-proposal.pdf)

## Research motivation

The proposal identifies three challenges: opaque model decisions, limited generalizability across patient populations, and separation of clinical records from medical images. Its aim was to investigate explainable AI for stroke-related prediction and subtype classification, including situations where paired clinical and imaging data are unavailable.

## Objectives and implementation

| Proposal objective | Delivered portfolio scope |
| --- | --- |
| Clinical-data risk prediction and interpretable risk factors | Logistic regression and XGBoost with fold-local preprocessing, stratified cross-validation and feature importance. SHAP was proposed but is not verified in the packaged workflow. |
| CT subtype classification with transfer learning and Grad-CAM | Three-class residual-network workflow, configurable architectures and optional Grad-CAM. Historical trained-model results are not independently reproduced. |
| Independent models for non-integrated datasets | Two separate notebooks, each with its own inputs, training and evaluation. No patient-level multimodal fusion is claimed. |
| Attention mechanism within CNN | Proposed objective; implementation and performance benefit are not established in the available portfolio. |

## Methodology

The proposal outlined five phases: literature review, dataset acquisition, modality-specific preprocessing, training and evaluation, and multimodal integration. The delivered project retains the first four phases as separate tabular and imaging workflows. The fifth phase remains future research because paired patient-level data are unavailable.

The proposal originally envisaged a deep learning tabular classifier, SHAP and TensorFlow. The final portfolio instead documents logistic regression and XGBoost for structured data and PyTorch residual networks for imaging. These changes are recorded rather than presenting the proposal as a completed experimental record.

## Research limitations and future work

- The tabular dataset's stroke label is not a validated prospective clinical risk endpoint.
- Patient-disjoint CT evaluation, duplicate-free external testing and checkpoint provenance are required before stronger performance claims.
- Grad-CAM provides qualitative visualization, not validated lesion localization.
- Attention mechanisms, SHAP analysis and paired-data fusion are potential extensions, not verified deliverables.
- The project is academic research and is not intended for clinical use.

See the [main README](../README.md), [data guide](../data/README.md) and [notebook audit](notebook-audit.md) for implementation details and results.

*Source: undergraduate FYP proposal, sections on aims and objectives, research gap, methodology and expected outcomes (pp. 2–10). This public-facing summary omits the signed administrative form and personal contact information. Proposal literature references have not been independently verified.*
