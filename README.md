# BEIR Quora Full

Public packaging of the official BEIR `quora` dataset, prepared for GitHub publication.

## What Is Included

- Full official `corpus.jsonl`
- Full official `queries.jsonl`
- Full official `qrels/` directory
- A normalized `queries.normalized.jsonl` convenience file
- Build metadata in `manifest.json`

## Directory Layout

```text
quora/
  corpus.jsonl
  queries.jsonl
  queries.normalized.jsonl
  qrels/
    dev.tsv
    test.tsv
manifest.json
```

## Counts

- Corpus rows: 522931
- Corpus bytes: 63335960
- Query rows: 15000
- Default evaluation split: `test`
- Qrels:
  - dev: 7626 rows / 5000 queries
  - test: 15675 rows / 10000 queries

## Notes

- The package preserves the official BEIR Quora files byte-for-byte.
- For BEIR-style evaluation, use `quora/queries.jsonl` with `quora/qrels/test.tsv` unless you intentionally need another split.
- The normalized query file is only a convenience layer for systems that expect `query_id` and `query` keys.
