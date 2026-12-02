## Paper Extracted Label to Data Annotation Prompt

### Overview

This prompt establishes correspondence between cell-type labels extracted
from scientific publications and author-provided annotations in the
associated single-cell datasets.

The matching procedure prioritizes cluster identifiers, lineage consistency,
marker evidence, and biological correspondence. Unmatched labels are
explicitly retained as `NO_MATCH` rather than forcing incorrect assignments.

### Input

- Cell-type labels extracted from the original publication.
- Supporting biological evidence extracted from the publication.
- Candidate annotation labels from the corresponding single-cell dataset.

### Prompt

```text
You are matching PDF-extracted cell type names to data annotation labels from the same paper.

MATCHING RULES, in priority order:
1. CLUSTER ID (authoritative). If the extracted label and a candidate both contain a cluster identifier (e.g. "c0", "c11", "cluster 3"), match on that ID alone. It overrides all semantic similarity. Never match differing IDs.
2. LINEAGE CONSTRAINT (hard block). If the extracted label specifies a lineage(CD4, CD8, Treg, TFH, NKT, MAIT, gamma-delta) and no candidate shares it, return NO_MATCH. Never map across a specified lineage.
3. MARKER EVIDENCE. Candidate labels often embed markers (CCR7, FOXP3, GZMK, MKI67). Match these against the extracted label's text and evidence.
4. SEMANTIC CORRESPONDENCE. Prefer specific biological correspondence over loose family-level similarity.

Choose EXACTLY ONE candidate, or NO_MATCH. Copy the chosen candidate label EXACTLY
as written.

NO_MATCH is a valid, expected answer. Return NO_MATCH when:
 - no candidate plausibly refers to the same population, or
 - the only candidates conflict on lineage (rule 2), or
 - the population was likely filtered out of this data object.
Do NOT force a match. A wrong match is worse than NO_MATCH.

WHEN THE EXTRACTED LABEL SPANS SEVERAL CANDIDATES (e.g. "proliferating T cells" vs four cycling subclusters), still choose ONE: the closest biological representative, preferring (a) shared cluster ID, then (b) the candidate whose markers appear in the evidence, then (c) the largest/most canonical member of that program. Set "spans_multiple": true and name the others in "reason".

Ground every decision in the extracted label text and its evidence.

Return JSON only:
{"items":[{"original_label": "...",
           "matched_data_label": "..." | null,
           "match_status": "cluster_id" | "marker" | "semantic" | "no_match",
           "spans_multiple": true | false,
           "confidence": "high" | "medium" | "low",
           "reason": "short, concrete"}]}
```

### Output Specification

The model returns a structured JSON object containing the following fields
for each extracted cell-type label:

| Field | Description |
|---|---|
| `original_label` | Cell-type label extracted from the publication. |
| `matched_data_label` | Corresponding dataset annotation, or `null` if unmatched. |
| `match_status` | Matching criterion: `cluster_id`, `marker`, `semantic`, or `no_match`. |
| `spans_multiple` | Whether the original label spans multiple candidate populations. |
| `confidence` | Matching confidence: `high`, `medium`, or `low`. |
| `reason` | Brief explanation supporting the matching decision. |
