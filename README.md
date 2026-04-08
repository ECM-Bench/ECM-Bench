# ECM-Bench

ECM-Bench is an explainable case matching benchmark built from Chinese criminal judicial documents.

This release package is prepared for public repository upload. It includes only the benchmark data files required for use and excludes local build paths, internal experiment artifacts, source data inventories, and build reports.

## Files

- `normalized_cases.jsonl`: 60,000 normalized cases
- `explainable_triplets.jsonl`: 20,000 explainable triplets
- `train.jsonl`: 16,034 triplets
- `dev.jsonl`: 1,969 triplets
- `test.jsonl`: 1,997 triplets
- `claim_verification.jsonl`: 180,940 claim verification records

## Core Sample Format

Each main sample is a triplet `(A, B, C)`:

- `A`: query case
- `B`: better-matching case
- `C`: hard negative case that is partially similar but less appropriate overall

Each triplet includes:

- pairwise matching scores
- multi-dimensional explanation annotations
- evidence sentence anchors and alignments
- a short natural-language triplet summary
- atomic explanation claims

## Supported Tasks

ECM-Bench can support at least the following tasks:

1. case retrieval and ranking
2. triplet preference learning
3. explainable matching and rationale generation
4. evidence grounding and alignment
5. claim verification

## Notes

- This package is anonymized at the repository level. It does not include local machine paths or internal engineering artifacts.
- The judicial text itself is not fully de-identified. Text fields may still contain courts, dates, personal names, locations, and organization names from the original documents.

## Recommended Use

Use `train.jsonl`, `dev.jsonl`, and `test.jsonl` as the official split for benchmark experiments.
Use `explainable_triplets.jsonl` as the full released triplet set.
Use `claim_verification.jsonl` for explanation faithfulness or hallucination-related evaluation.
