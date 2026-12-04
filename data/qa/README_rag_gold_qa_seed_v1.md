# Türkiye Energy Efficiency RAG: initial evaluation set

`rag_gold_qa_seed_v1.json` contains 28 example questions, expected answers, and supporting pages prepared from six PDFs. Twenty-seven questions are answerable from the documents; one question tests whether the system abstains when the information is unavailable. The file also contains three `few_shot_examples` that demonstrate answer and citation formats separately from the evaluation questions.

## What the files cover

- `2UlusalEnerjiVerimliliğiEylemPlanı.pdf`: 2024–2030 targets and information about the previous plan.
- `EnerEffi2030Str2ndNatEnerEffiActPlan2024-2030.pdf`: English version of the same plan, used for cross-language retrieval with Turkish questions.
- `UEVEP_2025_Gelisim_Raporu_Yonetici_Ozeti (1).pdf`: 2025 results, progress toward targets, and sectoral savings tables.
- `UEVEP2022Gelisimi.pdf`: Earlier progress results, used for comparing reports across periods.
- `_PortalAdmin_Uploads_Content_News_899c096674739.pdf`: EPDK report on electric vehicles, charging sockets, and charging costs.
- `Turkiye2026.pdf`: IEA review of Türkiye's energy system and outlook.

The PDFs are stored in the user-provided `dokümanlar` folder. In the JSON files, `pdf_page` is the one-based page number shown by the PDF viewer; it may differ from the printed page number at the bottom of a page.

## What the set evaluates

The set evaluates direct fact retrieval, multi-fact answers, table and chart reading, preservation of units and periods, comparisons across years, detection of wording differences between documents, Turkish-to-English retrieval, and abstention when the answer is not in the documents.

Pay particular attention to two points:

1. The Turkish plan calls the 37.1 MTEP target “primary energy savings,” while the English plan calls it “final energy savings.” A good answer should preserve this document-level difference rather than silently reconcile it.
2. Because the English and Turkish plans are two versions of the same content, use the JSON setting `retrieval_constraints.include_only_files` in the cross-language experiment. Otherwise, the system may answer from the Turkish copy and overstate English retrieval performance.

## How to evaluate answers

Follow the `evaluation_guidance` steps in order: first check whether the expected page appears in retrieval results, then whether the answer gives the expected points correctly, and finally whether the citations actually support the claims. For an unanswerable question, expect the system to state its information boundary instead of inventing an answer.

This order helps distinguish failure types: if the page was not retrieved, investigate retrieval; if the page was retrieved but the answer is wrong, investigate generation; if the answer is correct but the citation is wrong, investigate citation handling; if information absent from the documents was supplied, investigate abstention. A language model can support initial evaluation, but page, number, and citation accuracy should also be checked by a human sample.

The three examples in `few_shot_examples` can be added to the prompt to demonstrate answer and citation format. Do not score them as evaluation questions; measure performance on the examples in the `questions` list.

This is a manually checked **seed set** for initial evaluation; it does not represent overall performance by itself. Reusing these questions repeatedly during development can lead to overfitting to the set. Before final evaluation, prepare additional questions from the documents that were not used for tuning.
