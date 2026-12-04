# Official-Source Energy RAG for Türkiye

This repository contains a reproducible research prototype for a Turkish/English retrieval-augmented generation system about Türkiye's energy transition and energy efficiency policies.

The system is designed to:

- retrieve evidence from official documents;
- preserve document and PDF-page provenance;
- compare semantic retrieval, BM25, hybrid retrieval, and cross-encoder reranking;
- answer in Turkish with source identifiers;
- abstain when the supplied context does not support the question;
- evaluate retrieval and answer quality separately.

## Repository structure

```text
rag-energy-github/
├── data/
│   ├── raw/          # Source PDFs
│   ├── processed/    # Chunks and document embeddings
│   └── qa/           # Questions, evidence pages, and sample answers
├── docs/             # Benchmark reports and evaluation notes
├── notebooks/        # Local retrieval notebook and Colab generation notebook
├── reports/
│   ├── retrieval/    # Semantic/hybrid/reranking reports
│   └── generation/   # Saved Qwen generation outputs and contexts
├── .gitignore
├── requirements.txt
└── requirements-colab.txt
```

## Pipeline

1. Extract text from the six official PDF documents.
2. Clean repeated boilerplate and preserve file/page metadata.
3. Create page-linked chunks with short-chunk merging and overlap-aware splitting.
4. Generate normalized BGE-M3 dense embeddings.
5. Evaluate semantic retrieval and BM25 separately.
6. Combine dense and BM25 rankings with weighted reciprocal rank fusion.
7. Rerank the fixed hybrid top-20 candidate set with `BAAI/bge-reranker-v2-m3`.
8. Pass the top six reranked chunks to Qwen3-4B for answer generation.
9. Attach document and PDF-page information programmatically to cited source identifiers.

### Chunking decision

Chunks shorter than 100 characters are merged on the same page. The short text is appended to the preceding chunk and also prepended to the following chunk when both neighbors exist. Original chunk identifiers are preserved in `source_chunk_ids`. This keeps short headings, table fragments, and continuation text available to both neighboring retrieval contexts.

After this merge step, chunks longer than 2,400 characters are split with 250 characters of overlap. The final chunk set is checked for remaining short chunks, oversized chunks, and exact duplicates.

## Main experiment settings

- Dense embedding model: `BAAI/bge-m3`
- Dense embedding size: 1,024
- Hybrid dense weight: 0.6
- Hybrid BM25 weight: 0.4
- RRF constant: 60
- Hybrid candidate size: 20 chunks per question
- Reranker: `BAAI/bge-reranker-v2-m3`
- Qwen model: `Qwen/Qwen3-4B`
- Qwen quantization: 4-bit NF4 with double quantization
- Generation batch size on Tesla T4: 4
- Maximum new tokens: 256
- Sampling: disabled
- Thinking mode: disabled

The value `0.6` is the selected dense/semantic component weight in the hybrid reciprocal-rank-fusion score; it is not a similarity threshold. It was selected after comparing the semantic, BM25, and hybrid retrieval experiments. The complementary BM25 weight is `0.4`.

## Inference environment

Answer generation was performed in Google Colab with a Tesla T4 GPU. Qwen3-4B was loaded with 4-bit quantization, and batch size 4 was selected after benchmarking. Batch size 8 produced CUDA out-of-memory on the available T4 memory.

## Evaluation set

The seed QA set contains 28 questions. It covers direct facts, multi-fact questions, tables, comparisons across periods, Turkish-to-English retrieval, chart-related questions, and intentionally unanswerable questions.

The QA set is a manually prepared seed set, not a complete evaluation of the system. The sample-answer file contains both correct examples and intentionally incorrect examples. Only entries explicitly marked as grounded gold examples should be treated as positive references.

The initial questions and their related document/page ordering were selected by the GPT-6 Astra model for benchmark construction. This AI-assisted selection is an evaluation artifact, not a substitute for independent human gold-label review.

Retrieval evaluation is performed at page level because most source pages contain one or two chunks. The main retrieval metrics are verified page recall@20, full verified-page coverage, MRR@20, and nDCG@20. Answer quality should additionally be checked by a human reviewer.

## Abstention test

In a controlled test, intentionally unrelated documents were supplied for three questions. With the initial system prompt, the model abstained for one of the three questions. After the relevance and abstention instructions were strengthened, it abstained for two of the three questions. The remaining failure was a leakage of unrelated electric-vehicle and charging facts into the energy-efficiency-target question. This test shows an improvement in abstention behavior, but it also shows that the behavior is not yet perfect.

## Hybrid versus reranked retrieval

Reranking was evaluated on the same fixed hybrid top-20 candidate set. The following values are retrieval-ranking metrics, not answer-quality scores:

| Metric | Hybrid | Reranked | Gain |
|---|---:|---:|---:|
| Mean MRR@20 | 0.6144 | 0.7300 | +0.1156 |
| Mean nDCG@20 | 0.6462 | 0.7314 | +0.0852 |

The full benchmark report is [`docs/RAG_benchmark_Qwen3_4B_v1.md`](docs/RAG_benchmark_Qwen3_4B_v1.md). It is an AI-generated qualitative benchmark produced by GPT-6 Astra and should be complemented by independent human review.

## Answer quality benchmark

Answer quality was evaluated separately from retrieval ranking. The benchmark covered all 28 questions and compared the reranked condition with the earlier Batch4 condition. The average scores were **7.36/10 for Reranked** and **7.29/10 for Batch4**. At the question level, Reranked scored higher on 7 questions, Batch4 scored higher on 7 questions, and 14 questions were treated as near ties. The overall difference is therefore small in practical terms.

The two conditions used different retrieval contexts and prompt versions, so this is an end-to-end RAG comparison rather than an isolated causal measurement of reranking alone.

| Dimension | Reranked | Batch4 |
|---|---:|---:|
| Content accuracy and coverage (/5) | **3.41** | 3.09 |
| Support from the condition's own retrieval context (/3) | 2.52 | **2.66** |
| Focus and answer completeness (/1.5) | 0.95 | **1.06** |
| Citation quality (/0.5) | 0.48 | 0.48 |
| **Total (/10)** | **7.36** | **7.29** |

Reranked answers had higher content accuracy and coverage. Batch4 was slightly stronger on context support and answer completeness. Citation scores were equal. Each answer was scored by summing four dimensions:

- content accuracy and coverage: 0–5;
- support from the sources in the answer's own retrieval context: 0–3;
- focus and completeness, including repetition and truncated answers: 0–1.5;
- citation linkage to the relevant source passage: 0–0.5.

This qualitative scoring was produced by GPT-6 Astra. It is an AI-assisted benchmark, not a replacement for independent human review.

## Answer analysis examples

The following examples are taken from the reranked answer review. They illustrate both successful grounding and a recurring table-row attribution error.

### Strong answer: `progress_2022_annual` — 10/10

**Question:** What investment, energy savings, and monetary value were reported for energy-efficiency activities in 2022?

**Model answer:**

> The reported 2022 figures were:
>
> - **Investment:** 1.01 billion USD [S1].
> - **Energy savings:** 743 thousand TEP [S1].
> - **Monetary value:** 260 million USD [S1].

The answer directly reports the 2022 investment of 1.01 billion USD, energy savings of 743 thousand TEP, and monetary value of 260 million USD. A single citation, `[S1]`, points to PDF page 6 and supports all three values. The answer is concise and preserves the requested scope.

### Strong answer: `city_sockets` — 10/10

**Question:** Which province had the most charging sockets in the end-2025 provincial table, and how many were reported?

**Model answer:**

> İstanbul had the most charging sockets, with 12,240 in total, including 8,561 AC sockets and 3,679 DC sockets [S1].

The answer identifies İstanbul as the province with the most charging sockets at 12,240, including 8,561 AC and 3,679 DC sockets. `[S1]`, PDF page 7, supports the total and the AC/DC breakdown. The citation is direct and the additional detail remains relevant.

### Recurring error: `sector_savings_table` — 6.75/10

**Question:** What were the energy-savings values by sector and the total in the 2025 table?

**Model answer:**

> The reported sector values were:
>
> - Buildings and services: 605.8 thousand TEP.
> - Industry: 380.3 thousand TEP.
> - Transportation: 265.9 thousand TEP.
> - Agriculture: 31.3 thousand TEP.
> - Energy: 7.3 thousand TEP.
> - Total: 1,496.3 thousand TEP [S2].

The answer correctly lists several values from `[S2]`, PDF page 10, but assigns 7.3 thousand TEP to the energy sector. That value belongs to horizontal themes; the energy-sector value is 205.8 thousand TEP. The table was retrieved correctly, but the model mapped a value to the wrong row. Similar total-versus-subcategory confusion appears in `buildings_measure` and `energy_sector_savings`.

## Notebooks

- `notebooks/local_retrieval_reranking.ipynb` contains PDF processing, chunking, embedding, semantic retrieval, BM25, hybrid retrieval, and reranking experiments.
- `notebooks/qwen3_colab_generation.ipynb` contains the Colab/Tesla-T4 setup, Qwen3-4B generation, prompt experiments, abstention tests, reranked generation, and saved-answer inspection.

The notebooks are research records rather than a packaged Python library. Expensive GPU cells should be run selectively, not blindly in a fresh Colab runtime.

## Data and provenance

The source PDFs are stored once under `data/raw/`. Their filenames and PDF page numbers are preserved in the processed chunks and QA references. A PDF page number in this project is the one-based page index in the PDF viewer; it may differ from the printed page number inside a document.

The source documents may have different redistribution and attribution conditions. Check `data/raw/README.md` before publishing the repository publicly.

## Reproducibility notes

The Colab notebook expects project artifacts under a Google Drive directory named `rag_energy_project`. Model caches are intentionally excluded from version control. The Qwen model and embedding/reranker models must be downloaded separately in the target runtime.

The current reports are saved experiment outputs. They should not be interpreted as official policy conclusions or as a guarantee that every answer is correct.

## License

No project-level open-source license has been selected yet. Add an appropriate license before public distribution. Source documents may carry separate terms and should not automatically be treated as covered by the project license.
