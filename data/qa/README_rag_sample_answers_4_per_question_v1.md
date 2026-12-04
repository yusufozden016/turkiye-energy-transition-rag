# Four citation-aware answer samples per question

`rag_sample_answers_4_per_question_v1.json` contains four answer samples for each of the 28 benchmark questions and 3 few-shot examples in `rag_gold_qa_seed_v1.json` (124 samples in total).

Each record contains a correct/complete answer, an incomplete answer, an answer with an incorrect citation, and an answer with an unsupported additional claim. For the unanswerable live-station question, the samples cover correct abstention, incomplete abstention, incorrect citation, and an invented live price. Each sample is labeled with `sample_type`, `judge_expectation`, `citations`, and an explanation field.

Only `grounded_complete` and `grounded_abstention` are gold answer samples. The others are deliberate error samples; use them to test evaluation criteria, not as correct prompt examples. The actual filenames for `[S1]`–`[S6]` are listed in the `source_catalog` section. Page numbers are one-based PDF page numbers.

Citation scope: the main plan targets are on PDF page 8 and the detailed 15% energy-intensity target is on page 30; report and table samples cite their respective PDF pages. For the unanswerable question, EPDK page 12 only reports the average cost for December 2025; it is not evidence of a live station price or availability.
