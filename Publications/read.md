# Publications

Use the following links to navigate to the start of the sections

[1. Exploring	an AI-driven	solution	for	analysing consultation results in the European Commission](#exploring-an-ai--driven-solution-for-analysing-consultation-results-in-the-european-commission)

[2. Trends and patterns of EU AI governance: A text-mining-supported analysis](#trends-and-patterns-of-eu-ai-governance-a-text-mining-supported-analysis)

[3. The Regulatory Spectrum: design, implementation and sensitivity analysis of an NLP tool for mapping AI governance](#the-regulatory-spectrum-design-implementation-and-sensitivity-analysis-of-an-nlp-tool-for-mapping-ai-governance)


# Exploring	an AI-driven	solution	for	analysing consultation results in the European Commission

DG.O 2026 Proceedings - 27th Annual International Conference on Digital Government Research June 01-04, 2026, Omaha, Nebraska, U.S.A., forthcoming 2027


## Abstract

The European Commission, as the executive branch of the European Union, operates within a well-established Better Regulation framework that underpins EU policymaking across the entire policy cycle through evaluation, impact assessment, and stakeholder consultation. The Have Your Say (HYS) portal functions as a single-entry point for citizen engagement. However, the growing volume, multilingual nature, and heterogeneous formats of stakeholder contributions, ranging from short comments to detailed position papers, pose significant analytical and resource challenges for Directorates General. 

Although this research primarily examines the Commission’s public consultations and feedback mechanisms, its findings and the proposed AI-driven solution are equally relevant to public administrations in western liberal democracies at national, regional, and municipal levels that seek to systematically analyse and integrate stakeholder input into policymaking processes. From a practical perspective, the study addresses a critical operational gap, namely the absence of a systematic AI-driven approach capable of processing and analysing large scale, multilingual consultation data. 

From an academic perspective, it responds to a research gap arising from the limited availability of AI system designs tailored to consultation analysis in public governance and the scarcity of scholarly work at the intersection of artificial intelligence, stakeholder engagement, and policy analysis. The study is guided by two central research questions. First, to what extent can AI-enabled tools support policymakers in processing consultation results more efficiently, effectively, and reliably. Second, what institutional, methodological, technical, operational, and usability requirements condition their adoption. Methodologically, the research leads to a qualitative use case focused on the European Commission, structured around the CRISP-DM process model and informed by documentary analysis and expert interviews. 

The main output is a conceptual service design and requirements specification for an AI-driven consultation analysis tool that integrates sentiment analysis, summarisation, clustering, and multilingual processing. Academically, the study contributes by operationalising Large Language Models capabilities within governance contexts. Practically, it offers a model with the potential to reduce analysis time and costs, enhance evidence-based policymaking, and strengthen transparency and trust. The scope is explicitly limited to the European Commission, with emphasis on requirement-driven service design rather than full scale deployment.

**Keywords:** stakeholder consultation, AI-driven solution, natural language processing, large language models, European Commission.

**DOI:** number to be added after acceptance

**ORCID:** https://orcid.org/0009-0003-5941-4291


<img width="1536" height="1024" alt="ChatGPT Image Aug 20, 2026, 10_40_15 AM" src="https://github.com/user-attachments/assets/7f1c90dc-111f-416a-ba1d-d8676ad2db8a" />


[Back to the top](#publications)


# Trends and patterns of EU AI governance: A text-mining-supported analysis

Publication, forthcoming 2027.

## Overview

The article examines the evolution of European Union artificial intelligence governance across three regulatory phases, from the early period of coordination and soft law, through the adoption of binding regulation, and into the subsequent stage of implementation and simplification. Drawing on documentary analysis of eighteen EU instruments, a text-mining artefact developed for the purpose, and interviews with four experts, it identifies the trends and patterns characterising this trajectory and considers the trade-offs arising between innovation, competitiveness and societal protection.

The project develops a reproducible NLP-based artefact that analyses selected legislative, policy and strategic documents and maps them across two axes:

- **X-axis:** rights- and citizen-oriented safeguards ↔ innovation
- **Y-axis:** voluntary/soft-law ↔ mandatory/control

The artefact uses dictionary-based NLP techniques, text extraction from PDF documents, tokenisation, lemmatisation, predefined analytical vocabularies and document-level legal-force multipliers.

## Abstract

This article examines the evolution of European Union (EU) artificial intelligence (AI) governance between 2018 and 2026 across three regulatory phases, namely coordination and soft law, binding regulation and implementation and simplification. The analysis combines documentary analysis of legislative, policy and strategic instruments with secondary literature,  a NLP-based text mining artefact that classifies each instrument along an innovation/citizens' safeguards dimension and a mandatory/voluntary dimension, and four expert interviews, with the three sources of evidence triangulated. 

The findings characterise EU AI governance as a dual track model, in which a small core of binding instruments, centred on the AI Act and its amending Regulation (EU) 2026/1744, concentrates regulatory force on citizen rights and safeguards, while an extensive voluntary layer of strategies, guidelines and codes carries both protective guidance and the entirety of the innovation agenda. Notably, no instrument occupies the mandatory innovation quadrant, and regulatory force and innovation orientation are strongly and inversely correlated across the corpus. 

The discussion examines the resulting trade-offs between innovation, competitiveness and societal protection, the pursuit of digital sovereignty through voluntary instruments, and the prospects for a Brussels effect, which is assessed as probable but contingent rather than automatic, given EU technological position relative to the United States and China. The article concludes with recommendations and implications for jurisdictions observing the EU model, including those of Latin America and the Caribbean.

**Keywords:** artificial intelligence, EU AI governance, text-mining, regulatory spectrum, Brussels effect 

**DOI:** number to be added after acceptance

**ORCID:** https://orcid.org/0009-0003-5941-4291

## Artefact

The artefact is implemented as a reproducible Python/Google Colab notebook. It processes 18 EU AI governance documents and generates:

- regulatory spectrum scatter plot;
- four-component vocabulary profile;
- heatmap of component intensity;
- quadrant distribution chart;
- EU analytical word clouds;
- top driver terms by jurisdiction;
- vocabulary audit tables;
- reproducible Excel and HTML outputs.

## Final modelling logic

The final version of the artefact is **v1.3**.

No word-level weights are applied. All vocabulary terms and phrases are counted equally. The only weighting mechanism is the document-level legal-force multiplier applied to the mandatory/control count.

## Repository

The reproducible research material accompanying the article, comprising the analytical notebook and the full corpus of eighteen documents, is available here:

[EU AI Governance Corpus Replication v1.3](https://github.com/narchondas/eu-ai-governance-corpus-v1-3_Replication) — [Zenodo DOI](https://doi.org/10.5281/zenodo.24893482)

### Custom single-jurisdiction artefact

Following the reproducible EU corpus analysis, a separate Custom implementation enables researchers to apply the same analytical framework to their own AI governance documents within any single jurisdiction.

[Custom Regulatory Spectrum — Single-Jurisdiction Artefact](https://github.com/narchondas/regulatory-spectrum-custom-single-jurisdiction) — [Zenodo DOI](https://doi.org/10.5281/zenodo.24894365)

## Open in Colab

- [Open the replication notebook in Google Colab](https://colab.research.google.com/drive/1g3W9HM54VAt0YzOB5Q0VjDz1R2MnFjGs?usp=sharing)
- [Run the Custom single-jurisdiction notebook in Google Colab](https://colab.research.google.com/github/narchondas/regulatory-spectrum-custom-single-jurisdiction/blob/main/Regulatory_Spectrum_Custom_Single_Jurisdiction_v1_1.ipynb)


<img width="1448" height="1086" alt="ChatGPT Image May 24, 2026, 10_58_33 PM (2)" src="https://github.com/user-attachments/assets/37ed8aa2-4011-475a-b8ba-aa9c09ebf31d" />


[Back to the top](#publications)


# The Regulatory Spectrum: design, implementation and sensitivity analysis of an NLP tool for mapping AI governance

Manuscript in preparation, 2027.

## Overview

The paper presents the Regulatory Spectrum, a reproducible dictionary-based NLP tool that positions legislative, policy and strategy documents on AI along two axes: rights- and citizen-oriented safeguards versus innovation, and voluntary versus mandatory-binding orientation. Existing computational text analysis methods tend to treat all documents as equal regardless of their legal status. The tool addresses this through a document-level legal-force multiplier applied to the mandatory vocabulary, while every other term is counted equally.

The tool is offered at two levels. A Python pipeline in Google Colab serves as the reference implementation, in a single-jurisdiction (EU) and a two-jurisdiction (EU and US) configuration, and can be rerun on the same corpus or applied to a new one. A web application provides a lighter version that runs in the browser without programming.

The paper explains the rules, assumptions and processing steps of the pipeline and reports a sensitivity analysis on four exemplar documents, one per category of instrument. The analysis tests how far the results depend on the legal-force multiplier and compares the tool with three large language models and with the web application.


## Abstract

AI governance is expressed through a fast-growing body of instruments, from binding regulations to strategies, guidelines and voluntary codes. The computational methods applied to AI policy so far map what these documents talk about and treat them as equivalent, irrespective of their legal force. This paper presents a reproducible dictionary-based tool, the Regulatory Spectrum, that positions AI governance instruments on the two dimensions that structure current debate: policy orientation, from citizen safeguards to innovation, and legal force, from voluntary to mandatory language. 

Theoretically, the tool draws on the concept of legalisation to introduce a document-level legal-force multiplier, applied to mandatory language only, so that identical wording weighs more in a regulation than in a voluntary code. Methodologically, it builds on established computational text analysis, combining lemmatisation, four domain-specific vocabularies, and ratio-based scores normalised per 1,000 tokens. It is implemented in open notebooks for a single corpus (EU) and a two-jurisdiction corpus (EU-US), for replication and for new corpora, and in a lightweight web application for users without programming skills. 

A sensitivity analysis compares the results with and without legal force, with three commercial large language models and with the web version, showing that removing legal force moves only the voluntary code document across the vertical axis and that the tested language models divide on that same document as well. The tool does not capture context, negation or regulatory effect. Its practical value lies in giving policymakers, researchers and AI companies a transparent, auditable and reusable reading of where AI governance instruments, and the jurisdictions adopting them, stand.

**Keywords:** computational text analysis, natural language processing, AI governance, legal force, reproducibility

**ORCID:** https://orcid.org/0009-0003-5941-4291

## Repositories

- [Sensitivity analysis replication material](https://github.com/narchondas/regulatory-spectrum-sensitivity-analysis) — [Zenodo DOI](https://doi.org/10.5281/zenodo.24894557)
- [EU replication notebook and corpus](https://github.com/narchondas/eu-ai-governance-corpus-v1-3_Replication) — [Zenodo DOI](https://doi.org/10.5281/zenodo.24893482)
- [EU and US notebook](https://github.com/narchondas/ai-governance-regulatory-spectrum-v1-3) — [Zenodo DOI](https://doi.org/10.5281/zenodo.24894006)
- [Custom notebook for new corpora — two-jurisdiction analysis](https://github.com/narchondas/custom-ai-governance-regulatory-spectrum-v1-3) — [Zenodo DOI](https://doi.org/10.5281/zenodo.24894191)
- [Custom notebook for single-jurisdiction analysis](https://github.com/narchondas/regulatory-spectrum-custom-single-jurisdiction) — [Zenodo DOI](https://doi.org/10.5281/zenodo.24894365)

## Open in Colab

- [Run the sensitivity analysis in Google Colab](https://colab.research.google.com/github/narchondas/regulatory-spectrum-sensitivity-analysis/blob/main/notebook/Quick_reproduction_sensitivity_analysis_EU_v1_3.ipynb)
- [Run the EU replication notebook in Google Colab](https://colab.research.google.com/github/narchondas/eu-ai-governance-corpus-v1-3_Replication/blob/main/notebook/Artefact_EU_only_documents_1_Replication.ipynb)
- [Run the EU–US comparative notebook in Google Colab](https://colab.research.google.com/github/narchondas/ai-governance-regulatory-spectrum-v1-3/blob/main/notebooks/Copy_of_AI_governance_regulatory_spectrum_artefact_v1_3_plus_Replication.ipynb)
- [Run the Custom two-jurisdiction notebook in Google Colab](https://colab.research.google.com/github/narchondas/custom-ai-governance-regulatory-spectrum-v1-3/blob/main/notebooks/AI_Governance_Regulatory_Spectrum_Artefact_v1_3_Custom_Test.ipynb)
- [Run the Custom single-jurisdiction notebook in Google Colab](https://colab.research.google.com/github/narchondas/regulatory-spectrum-custom-single-jurisdiction/blob/main/Regulatory_Spectrum_Custom_Single_Jurisdiction_v1_1.ipynb)

<img width="1672" height="941" alt="The Regulatory Spectrum Infographic" src="https://github.com/user-attachments/assets/3c876a8e-2278-454a-8af6-09284a3cc31b" />


[Back to the top](#publications)


[Go to main Menu](https://narchondas.github.io/)


