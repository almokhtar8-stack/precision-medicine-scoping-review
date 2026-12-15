# Precision Medicine Implementation in Healthcare Systems

Research documentation for an MHA scoping review examining health-system conditions for implementing precision medicine, with relevance to a GCC-adaptable readiness framework.

## Scope

This repository documents the literature-search development and retrieval stage: query design, pilot searches, documented revisions, automated PubMed retrieval, supplementary searching and cross-validation. It is not the final thesis or a complete screened evidence base.

## Methods and materials

- [Search protocol and decision log](search_protocol_lock.md) — search versions, narrowing rationale and database coverage.
- [PubMed retrieval script](pubmed_search.py) — Python workflow using NCBI E-utilities, date-window chunking, batched retrieval, retry handling and checkpoints.
- [Manual database search instructions](manual_search_instructions.md) — platform-specific translations and access limitations.
- [Version D run log](pubmed_run_log_vD_20260619.json) — recorded retrieval metadata.
- [OpenAlex run log](openalex_run_log_20260623.json) — supplementary cross-validation.

## Reproducibility

The retrieval script requires Python, `requests` and `pandas`. Review its query and date settings before running in a separate working directory; a new search may yield different counts as databases change.

```bash
python -m pip install requests pandas
python pubmed_search.py
```

Historical CSV archives and logs are retained as provenance. The broad pilot was not used for screening; the OpenAlex cross-validation archive is explicitly labelled NOT_SCREENED. Retrieved records are not equivalent to included studies, and no review findings or readiness-framework validation are claimed here.

## Limitations

Database access constraints and query changes are recorded in the protocol. The repository is a search-methods archive, not a substitute for the completed review or its eligibility, screening and synthesis records.
