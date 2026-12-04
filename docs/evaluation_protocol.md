# Evaluation protocol

The project separates retrieval quality, answer quality, citation quality, and abstention behavior.

## Retrieval evaluation

The seed set contains verified evidence pages for each question. Retrieval results are converted from chunks to unique `(file_name, pdf_page_number)` pairs before scoring.

The main metrics are:

- verified page recall@20: the fraction of verified evidence pages found in the top 20 results;
- full verified-page coverage@20: whether all verified evidence pages were found;
- MRR@20: the reciprocal rank of the first verified evidence page;
- nDCG@20: the rank-sensitive score for verified evidence pages.

Semantic retrieval, BM25, hybrid retrieval, and reranking are compared using the same questions and evidence references.

## Reranking evaluation

Reranking receives the fixed hybrid top-20 candidate set. It does not add new candidates. Therefore, reranking can improve MRR and nDCG by moving relevant pages upward, but it cannot recover a page that was absent from the hybrid candidate set.

## Answer evaluation

Answer evaluation should check:

1. whether every requested fact is present;
2. whether units, periods, totals, subcategories, and target/achievement status are preserved;
3. whether every citation supports the claim it follows;
4. whether unrelated context was ignored;
5. whether unsupported questions receive the required abstention response.

The model-generated answers are not the sole evaluation authority. A sample of answers should be reviewed by a human, especially for numerical tables, conflicting translations, page references, and abstention cases.

## Current experiment artifacts

The repository includes retrieval reports and saved Qwen3-4B answers as research artifacts. These files document the experiments and should not be interpreted as official statements or as a complete system validation.
