# PHIE — Project & Capability Catalogue

This catalogue describes selected engineering capabilities and research platforms associated with PHIE. It is a portfolio overview, not a claim that every capability is a released commercial product.

## Industrial intelligence

### GraphRAG for Large Engineering PDFs
**Public implementation:** [tvlnsiva/graphrag-engineering-pdfs](https://github.com/tvlnsiva/graphrag-engineering-pdfs)  
**Status:** Existing public repository.

A deterministic and LLM-assisted pipeline for extracting entities and relationships from engineering PDFs, constructing knowledge graphs, inducing ontology structures, detecting semantic communities, and supporting hybrid graph/vector retrieval. The repository README describes evaluation and documentation generation as implemented, with operationalization still in progress.

### P&ID Knowledge Graph Pipeline
**Status:** Private implementation; overview only pending ownership and confidentiality review.

Engineering drawing intelligence that combines OCR and symbol detection, normalization, entity extraction, graph construction, relationship inference, confidence rollup, and structured exports. Potential applications include connectivity tracing, flow analysis, integrity validation, and impact analysis.

### Technical Knowledge Graph & Lineage
**Status:** Private implementation; overview only pending review.

A deterministic, graph-first direction for parsing technical documents, code, and SQL into structured representations, with a roadmap toward semantic extraction, lineage, impact analysis, and GraphRAG querying. The current repository README identifies the project as early-phase; future capabilities must not be represented as implemented.

## Biometric research

### Face Biometric Research Workbench
**Public implementation:** [tvlnsiva/face-biometric-research-workbench](https://github.com/tvlnsiva/face-biometric-research-workbench)  
**Status:** Existing public repository.

A local research and evaluation environment for face detection, alignment, quality assessment, embedding extraction, verification, 1:N retrieval, robustness, and performance analysis. The repository explicitly states that it is not a production biometric identification, authentication, access-control, or surveillance system. No biometric datasets, identity records, or model weights are distributed with the repository.

### Fingerprint Recognition Research Workbench
**Status:** Private implementation; overview only pending review.

A Windows-native research workbench for fingerprint corpus management, image integrity and quality analysis, structural validity, minutiae extraction and selection, matching, and reproducible experiments. Its documented research scope must be distinguished from production-scale biometric deployment requirements.

## Healthcare AI research

### Medical Imaging AI Research Workbench
**Status:** Private implementation; overview only pending review.

A patient-centric, anatomy- and modality-independent research platform for medical imaging. The documented v0.8.0 baseline includes DICOM/NIfTI/NRRD ingestion, patient/study registry, 2D/MPR and 3D visualization, algorithm and workflow catalogues, research evaluation, domain packages, and security/operations features.

**Limitations:** The repository explicitly describes the platform as research-only, not a clinical diagnostic or treatment system. Pixel-level PHI OCR redaction is not implemented; plugin execution is not an OS-level container sandbox; job execution is single-node; and deformable registration has engineering/synthetic verification rather than clinical validation. These limitations must accompany any detailed public technical description.

### Ambient Clinical Intelligence Platform
**Status:** Private implementation; overview only pending review.

A clinician-in-the-loop direction for converting doctor-patient conversations into structured clinical intelligence, with source-linked facts, encounter documentation, semantic enrichment, longitudinal patient information, and decision-support foundations. Clinical review and authorization remain with clinicians. Do not imply autonomous diagnosis or clinical validation.

## Financial intelligence

### AI Time-Series Forecasting Platform
**Status:** Private implementation; overview only pending review.

A configuration-driven forecasting platform emphasizing temporal correctness, deterministic inference, immutable prediction records, walk-forward evaluation, architecture/version provenance, and input/performance drift monitoring. Its README documents limits including no automated retraining, no alerting subsystem, no partitioned historical tables, and no horizontal scaling.

## Agricultural intelligence

### Unified Agricultural Intelligence Workbench
**Status:** Private implementation; overview only pending review.

A multi-tier agricultural intelligence workbench combining satellite monitoring, UAV/drone canopy analysis, foliar symptom triage, weather and soil context, evidence cataloguing, and auditable case workflows. Its repository explicitly cautions that engineering demonstrations and benchmark tests are not commercial scientific production validation; outputs require qualified ground-truth agronomic verification.

## Vision, video and audio intelligence

### Automatic Audio Description Research
**Status:** Private research prototype; public description requires review.

A multimodal video understanding research prototype that uses scene-based frame selection and vision-language inference to produce accessibility-oriented visual descriptions and video summaries. Do not describe text-to-speech or voice synthesis as a PHIE capability on the basis of this project.

### Video Quality Control AI Assistant
**Status:** Private; do not publish project-specific details until engagement and ownership clearance.

A RAG-based technical assistant for video quality-control knowledge. Keep this separate from any client-owned media-QC product or engagement. Do not imply that a client engagement or product extension is a PHIE-owned standalone product.

### Action Recognition Research
**Status:** Private repositories; overview only pending review.

Research code for video action classification and recognition. Public descriptions should be based on a fresh repository review and should state the actual datasets, evaluation protocol, and implementation maturity before making performance claims.

## Other engineering assets

OCR intelligence, document indexing, token intelligence, project knowledge management, and model gateway repositories require individual review before inclusion. This catalogue intentionally does not infer their detailed capabilities from repository names alone.

## Publication and maturity labels

- **Public implementation:** A repository already published and suitable for linking, subject to ongoing license and security review.
- **Private implementation:** Code remains private; only a sanitized, approved overview may be published.
- **Research prototype:** Exploratory implementation; not represented as production-ready.
- **Planned:** Roadmap item, not yet implemented.
- **Validated:** Use only when a documented evaluation protocol and evidence support the claim.

## Portfolio publication rules

1. Do not publish client names, client data, customer artefacts, internal reports, credentials, secrets, or private source code without explicit clearance.
2. Do not transfer or change the visibility of existing repositories as part of this portfolio exercise.
3. Do not publish datasets, model weights, biometric samples, medical images, or proprietary documents.
4. Check dependency/model licenses and repository license before claiming reuse or redistribution rights.
5. Separate PHIE-owned independent engineering from client engagements and commissioned work.
6. State known limitations and distinguish implemented, experimental, deferred, and planned capabilities.
7. Re-check repository contents, Git history, issues, screenshots, CI logs, and release assets before any repository is made public or transferred.
