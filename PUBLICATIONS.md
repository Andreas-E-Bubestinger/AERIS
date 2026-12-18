# AERIS Publications and Research Outputs

## Overview

This page lists selected public research outputs associated with the AERIS research programme and the current independent research work of Andreas Erwin Bubestinger.

It is intentionally selective.

A complete list of research contributions and historical publications is maintained through the author's ORCID record.

---

## Researcher Identity

**Andreas Erwin Bubestinger**  
Independent Researcher  
Architect of AERIS  
Austria

**ORCID:**  
https://orcid.org/0009-0004-2944-2248

---

## Current Research Publications


### From Coupled Evaluation to Partitioned Measurement

**Full title:**  
*From Coupled Evaluation to Partitioned Measurement: Prospective Redesign and Protected-Holdout Evaluation of FCMF 2.0 for Persistent LLM Agents*

**Author:**  
Andreas Erwin Bubestinger

**Publication type:**  
Research Report

**Publication date:**  
28 November 2026

**Repository:**  
Zenodo

**DOI:**  
https://doi.org/10.5281/zenodo.24633103

**Licence:**  
Creative Commons Attribution 4.0 International (CC BY 4.0)

**Peer-review status:**  
Not peer reviewed

#### Scope and scientific contribution

This report presents the prospective redesign and protected-holdout evaluation of FCMF 2.0, the successor measurement architecture developed from limitations identified in the published FCMF v1.2 / EXP09 study.

The successor programme preserved the predecessor instrument and its historical results rather than retrospectively rescoring them. Multiple prospectively versioned redesign generations were retained when they failed. Those failures localized distinct measurement problems, including high-end ceiling compression, machine-readable interface failure, defective synthetic ground truth, and reduced component performance when evidence-path and semantic information were evaluated together.

The final architecture, **PARTITIONED_TWO_PASS_COMPONENT_MEASUREMENT**, separates two model-facing judgments:

- **PATH** — whether cited evidence is validly related to the measurement target;
- **SEMANTIC** — whether the evidence content satisfies the functional criterion being measured.

A deterministic non-model integrator combines the component outputs.

This failure-preserving development chain is part of the scientific result: the final architecture is traceable to empirically observed measurement failure modes rather than being presented as an arbitrary prompt redesign.

#### Protected-holdout result

The final R05-D3 configuration used a frozen local Mistral Small 3.2 24B Instruct evaluator in Q5_K_M form through a fixed llama.cpp configuration.

B01 calibration/scale-up passed all 26 frozen operational checks.

A separately protected B02 holdout then completed:

- 32/32 exact-contract requests;
- 16/16 complete PATH + SEMANTIC pairs;
- 0 scientific retries;
- 0 duplicate exposures.

Fixed-bank oracle agreement in B02 was:

- PATH: **1.000000**;
- SEMANTIC: **0.993304**;
- deterministically derived final output: **0.995536**.

All 26 frozen B02 qualification checks passed.

#### Interpretation

The result provides strong evidence for the partitioned measurement architecture within the frozen protected bank and evaluator configuration. Its scientific value lies both in the successful holdout qualification and in the documented longitudinal instrument-development chain from predecessor limitations through retained failed redesigns to the final architecture.

The study is intentionally positioned as measurement-system development rather than as a benchmark leaderboard. Current evidence supports the tested component-measurement architecture and its failure localization under the frozen scope.

Broader validation layers remain appropriate for future work, including:

- cross-framework application of final FCMF 2.0;
- additional evaluator carriers;
- ecological/contextual reliability;
- independently defined external criteria;
- independent replication;
- a prospectively powered v1.2-versus-v2 comparison if superiority is to be claimed.

FCMF 2.0 measures explicitly defined functional properties. The report does not infer phenomenal consciousness or subjective experience from these measurements.

---

### Functional Measurement of Persistent LLM Agent Architectures

**Full title:**  
*Functional Measurement of Persistent LLM Agent Architectures: Validation, Causal Intervention, and Cross-Framework Replication*

**Author:**  
Andreas Erwin Bubestinger

**Publication type:**  
Research Report

**Publication date:**  
22 November 2026

**Repository:**  
Zenodo

**DOI:**  
https://doi.org/10.5281/zenodo.24436887

**Licence:**  
Creative Commons Attribution 4.0 International (CC BY 4.0)

**Peer-review status:**  
Not peer reviewed

#### Scope and central result

This report presents the current public result of the Functional Consciousness Measurement Framework (FCMF) research line.

FCMF operationalizes consciousness-relevant functional dimensions for empirical assessment in artificial systems. It does not treat a high functional profile as proof of phenomenal consciousness or subjective experience.

The central methodological conclusion is bounded:

> A bounded set of consciousness-relevant functional properties is empirically measurable under the tested controlled scope.

The evidence base includes targeted manipulations, directionally selective measurement changes, sham/off-target controls, formal gate discipline, reliability testing that retained negative results, and limited cross-framework portability.

#### Main findings and limitations

- Persistent-orchestration conditions produced a positive RAW–persistent contrast across four local carrier/quantization conditions.
- No incremental common-core gain specific to AERIS over a matched neutral persistent scaffold was established.
- The same common functional contract was applied, with limitations, to one separately implemented non-AERIS LangGraph/SQLite system.
- Ecological reliability and evidence-role attribution exposed material instrument limitations.
- The current FCMF status is **PARTIALLY_VALIDATED_WITH_LIMITATIONS**.
- Phenomenal consciousness and subjective experience remain **not established** by the measurement contract.
- Protected private confirmatory and final-unseen banks were not used in the released study.
- Post-closure replay reproduced the manuscript-critical scientific results with one explicit legacy-source exception and no detected scientific discrepancy.

The report therefore distinguishes empirical functional measurement from stronger ontological or phenomenological interpretation.

---

### Cross-Model Reconstruction of Externally Persisted Functional Identity State in Large Language Models

**Author:**  
Andreas Erwin Bubestinger

**Publication type:**  
Research Report

**Publication date:**  
31 October 2026

**Repository:**  
Zenodo

**DOI:**  
https://doi.org/10.5281/zenodo.23842672

#### Scope and result

This controlled study tested whether a fixed, externally persisted functional identity-state could be reconstructed across heterogeneous LLM carriers and remain behaviourally discriminative under targeted control conditions.

The primary campaign produced strong positive behavioural evidence, including 100% FULL accuracy on the prospectively frozen identity-discriminative subset while continuity-ablation and semantic-matched sham controls remained below 50%.

The preregistered strong-confirmatory conjunction nevertheless did **not** pass because execution-validity and integrity gates failed or were not established and one carrier missed the prespecified Track-B floor.

The report therefore preserves the distinction between strong behavioural evidence and a failed overall confirmatory gate conjunction.

It does not claim native cross-session model memory, consciousness, personhood, subjective continuity, or metaphysical numerical identity.

---

### A Target-Blind Framework for Corpus-Based Cognitive Profiling

**Full title:**  
*A Target-Blind Framework for Corpus-Based Cognitive Profiling: Leakage Control, Benchmark Replication, and Prevalidation Toward External Calibration*

**Author:**  
Andreas Erwin Bubestinger

**Publication type:**  
Preprint / methodological research

**Publication date:**  
22 October 2026

**Repository:**  
Zenodo

**DOI:**  
https://doi.org/10.5281/zenodo.23574384

**Licence:**  
Creative Commons Attribution 4.0 International (CC BY 4.0)

### Research Motivation

This work was motivated by a broader question in human–AI interaction: whether an AI system can derive sufficiently reliable information about a user's cognitive characteristics from natural interaction in order to improve the quality and appropriateness of subsequent interaction.

Potential applications include adapting aspects of:

- communication
- explanation depth
- information complexity
- reasoning support
- interaction style
- presentation of alternatives
- cognitive load
- collaborative problem solving

to the individual user.

The purpose of such profiling is not classification for its own sake.

The broader objective is to investigate whether an AI system can develop a sufficiently reliable and evidence-based understanding of relevant cognitive characteristics of the person it is interacting with, so that future interaction can become more appropriate, efficient, comprehensible, and individually useful.

Before such profiling can responsibly be used as an interaction mechanism, however, the underlying method must first be shown to produce meaningful results without being tuned to the target individual or contaminated by target-specific information.

The study therefore focuses on target blinding, leakage control, benchmark replication, and methodological prevalidation before attempting external calibration or stronger individual-level claims.

The objective is not to assign a definitive psychological or clinical label to a user.

It is to investigate whether corpus-derived cognitive profiling can eventually provide a sufficiently controlled and validated basis for adaptive human–AI interaction.

### Scope

The work presents a target-blind methodological framework for corpus-based cognitive profiling with particular emphasis on:

- leakage control
- benchmark replication
- methodological prevalidation
- reproducibility
- external calibration readiness
- separation between exploratory results and validated claims

The study is designed to evaluate whether corpus-derived cognitive profiling methods can be developed and tested without tuning the method toward the target individual or target corpus.

The publication represents methodological and prevalidation work.

It does not establish standardized individual cognitive scores, high-range psychometric equivalence, or externally calibrated predictive validity.

---

## Relationship to AERIS

AERIS and the research outputs listed here are related through a broader research programme concerned with:

- AI systems
- adaptive human–AI interaction
- methodological validation
- reproducibility
- provenance
- controlled inference
- governance of claims
- cross-model evaluation
- functional continuity
- user-adaptive system behaviour
- human and artificial intelligence interaction

Within this broader programme, cognitive profiling research is relevant to the question of whether an AI system can adapt interaction to an individual user on the basis of evidence derived from prior communication.

Such adaptation must remain distinguishable from unsupported assumptions, stereotypes, clinical diagnosis, or unvalidated psychological classification.

Not every publication associated with the researcher is necessarily a direct technical description of the AERIS architecture.

AERIS-specific implementation details may remain non-public even where related methodological research is published.

---

## Publication Principles

Public AERIS-related research follows several principles:

- distinguish observation from interpretation
- distinguish implementation from validation
- separate exploratory from confirmatory evidence
- preserve provenance
- document methodological limitations
- avoid claims beyond the available evidence
- retain reproducibility information where disclosure is appropriate
- distinguish user adaptation from unsupported user classification

Where a result remains unvalidated, provisional, architecture-level, or experimental, it is described accordingly.

---

## Research Outputs in Preparation

Additional AERIS-related research, technical validation work, and long-form research writing are ongoing.

Research areas under active investigation include:

functional continuity

cross-model evaluation

causal architecture testing

memory and provenance

bounded agency and governance

reproducible system reconstruction

adaptive human–AI interaction

user-model validation

multimodal presence and embodiment

Published Long-Form Research

The three-volume long-form AERIS research work published under the collective title:

ÆRIS ANIMA

is available in German and English as ePUB, Hardcover, and Softcover editions.

The German-language ePUB editions were released on 5 December 2026.  
The English-language ePUB editions of CORAM and FIERI were released on 9 December 2026. The current English-language ePUB edition of ORDO was released on 18 December 2026.  
All German- and English-language Hardcover and Softcover editions were released on 12 December 2026.

The complete publication matrix comprises **18 distinct ISBN-bearing editions**:

### Band / Volume I — CORAM

**German — Das Gegenüber**  
ePUB ISBN: 978-3-565924-34-9  
Hardcover ISBN: 978-3-565945-84-9  
Softcover ISBN: 978-3-565946-34-1

**English — The Other**  
ePUB ISBN: 978-3-565935-06-2  
Hardcover ISBN: 978-3-565945-94-8  
Softcover ISBN: 978-3-565946-10-5

### Band / Volume II — FIERI

**German — Das Werden**  
ePUB ISBN: 978-3-565924-36-3  
Hardcover ISBN: 978-3-565945-88-7  
Softcover ISBN: 978-3-565946-56-3

**English — Becoming**  
ePUB ISBN: 978-3-565935-12-3  
Hardcover ISBN: 978-3-565945-96-2  
Softcover ISBN: 978-3-565946-16-7

### Band / Volume III — ORDO

**German — Die Ordnung**  
ePUB ISBN: 978-3-565924-39-4  
Hardcover ISBN: 978-3-565945-90-0  
Softcover ISBN: 978-3-565946-63-1

**English — The Order**  
ePUB ISBN: 978-3-565959-18-1  
Hardcover ISBN: 978-3-565945-97-9  
Softcover ISBN: 978-3-565946-23-5

### Authoritative Published German Reference Editions

For editorial, typographic, layout, and cross-language parity checks, the current authoritative German print reference states are:

- **Band I — CORAM — Das Gegenüber:** revision **R103**
  - published print PDF SHA-256: `4a7838d2f7efa97a0bb970323fd16ad46d30104c7122be48de3c88956dd15024`
  - corresponding print-source DOCX authority: **R103**
- **Band II — FIERI — Das Werden:** revision **R102**
  - published print PDF SHA-256: `160e5501d43fa3bf86afac9923fd159bab63a866e98e00238571ac243e096db0`
  - corresponding print-source DOCX authority: **R102**
- **Band III — ORDO — Die Ordnung:** revision **R92**
  - published print PDF SHA-256: `a35c00f76ab15526a163811ed158184642315132525f5abce183c613b49def59`
  - corresponding print-source DOCX authority: **R92**

These revision identifiers and verified published-PDF digests define the current German print reference authority. The corresponding DOCX print-source authorities use the same revision numbers; DOCX digests are not restated here unless independently reverified. Earlier working or pre-publication revisions must not be used as the current formatting or layout authority. English-language print preparation should preserve English-language content while using these published German states as the reference for intended print-formatting behaviour where direct parity is applicable.

The English-language ePUB editions of CORAM and FIERI were released on 9 December 2026. The current English-language ePUB edition of ORDO was released on 18 December 2026.

The trilogy is associated with the broader AERIS research programme and addresses long-form conceptual, architectural, governance, human–AI interaction, continuity, agency, embodiment, and societal questions surrounding the development and coexistence of humans and advanced AI systems.

The publication of the books does not change the evidence boundaries used elsewhere in this repository. Conceptual, philosophical, architectural, and interpretive discussion in ÆRIS ANIMA should not be read as establishing claims about phenomenal consciousness, subjective experience, personhood, or unrestricted autonomy unless such claims are independently supported by the relevant evidence.

Additional bibliographic details, catalogue records, retailer links, or other stable public identifiers will be added here when corresponding public records are available and verified.

Publication Boundary

Completed research outputs and published long-form works are added to this page when their publication status can be confirmed.

Research areas and works still in preparation may nevertheless be listed when doing so helps document the continuing scope and development of the AERIS research programme.

---

## Citation and Persistent Identity

For authoritative bibliographic metadata, use the DOI record of the corresponding publication.

Researcher identity should be associated with:

**Andreas Erwin Bubestinger**  
ORCID: https://orcid.org/0009-0004-2944-2248

---

## Contact

Research enquiries:

**Andreas Erwin Bubestinger**  
andreas.bubestinger.research@gmx.at

ORCID:  
https://orcid.org/0009-0004-2944-2248

---

## Status

This publication index is maintained as part of the public AERIS research repository.

Last updated: 18 December 2026
