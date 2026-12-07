# Source coverage and extraction status

This package preserves all five user-uploaded PDF files under `sources/` without alteration.

## Machine-readable question bank currently included
- `data/questions.json`: 1,516 structured MCQs (4 options and answer key) extracted from the Railway Board Appendix III-A question-bank PDF.
- `data/tests.json`: 90 mock-test sets (30 each for Paper 1, Paper 2 and Paper 3), each generated from the structured MCQ pool. Sets can repeat questions across tests.
- `data/subjective.json`: 5 subjective practice sets with bilingual model answers.
- `source_text/Railway_Board_Appendix_III_A_full_extracted_text.txt`: full text extraction of the 818-page Railway Board PDF. This is a searchable raw transcript, not a verified question-by-question bilingual conversion.

## Important limitations — please read
The other four uploaded PDFs are image/scanned PDFs. They are preserved in full in `sources/`, but a complete OCR pass and question-by-question answer verification for every page has **not** been completed. Consequently, their every question is not yet present in `data/questions.json`. Do not interpret their inclusion in `sources/` as proof that all questions have been converted into interactive MCQs.

The 1,516 structured MCQs are source-derived from the Railway Board question bank; question coverage is not exhaustive. Some original questions are English-only in the interactive bank; empty Hindi fields mean a verified Hindi translation is not present. The Paper 1 question pool currently has no separately verified Rajbhasha MCQ section. The five subjective sets are practice material, not official Railway Board model answers.

Before relying on any answer in an examination or official work, compare it with the applicable current Railway Board rules, codes, circulars and syllabus. Older question banks may contain superseded rates, limits or terminology.
