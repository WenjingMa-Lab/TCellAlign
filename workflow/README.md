# TCellAlign Workflow - Agent Procedures

TCellAlign consists of four components: Search, Information Extraction (IE),
Mapping, and Judge. These components jointly perform evidence-grounded
T-cell nomenclature alignment across studies.

## 1. Search Agent

The Search Agent identifies relevant publications and establishes
paper-to-dataset correspondence.

**Input:** Candidate research papers.

**Output:** Retained papers, extracted text, and dataset references.

### Procedure

```text
Search(papers):
  For each paper with eligible T-cell populations:
    Extract data clues.
    Verify the study's single-cell data in CELLxGENE.
    If verified, retain the paper, its text, and the dataset reference.
  Return the retained papers.
```

During benchmark construction, human review was additionally performed
to verify that the corresponding datasets contained sufficiently
resolved T-cell subtype annotations.

**Resources:** [Implementation](./search_agent/) |
[Prompt](./search_agent/prompt.md)

## 2. Information Extraction (IE) Agent

The IE Agent extracts study-specific T-cell population labels and
their supporting biological evidence from preprocessed full-paper text.

**Input:** Full-paper text in Markdown format.

**Output:** Label-evidence records.

### Procedure

```text
IE(paper text):
  For each distinct T-cell population reported in the paper:
    Collect its original label.
    Collect the text spans that describe the population.
  Return the label-evidence records.
```

**Resources:** [Implementation](./ie_agent/) |
[Prompt](./ie_agent/prompt.md)

## 3. Mapping Agent

The Mapping Agent applies expert-established nomenclature rules
to generate standardized T-cell names from label-evidence records.

**Input:** Original label, supporting evidence, and nomenclature rules.

**Output:** Seven modular nomenclature components and a standardized name.

### Procedure

```text
Mapping(label, evidence, rules):
  Assign each of the seven components supported by the label and evidence.
  Leave unspecified components empty.
  Assemble the name in rule-defined order.
  Return the components and the name.
```

**Resources:** [Implementation](./mapping_agent/) |
[Prompt](./mapping_agent/prompt.md) |
[Slot schema](./mapping_agent/slot_schema.py)

## 4. Judge Agent and Iterative Refinement

The Judge Agent evaluates whether the mapped nomenclature components
are supported by the original label, biological evidence, and
nomenclature rules. Feedback is returned to the Mapping Agent
for iterative refinement.

**Input:** Original label, supporting evidence, nomenclature rules,
initial mapping, and maximum number of refinement rounds.

**Output:** Final mapping and review history.

### Procedure

```text
Judge and refinement(label, evidence, rules, mapping, round limit):
  For each round up to the limit:
    Collect three independent verdicts per component.
    Record the majority verdict and feedback for each component.
    If all are confirmed or there is no actionable feedback: stop.
    Ask Mapping to revise flagged components and reassemble the name.
    If the mapping is unchanged: stop.
  Return the final mapping and review history.
```

**Resources:** [Implementation](./judge_agent/) |
[Prompt](./judge_agent/prompt.md)

## Execution Design

Network access, file reading, and transitions between stages are
handled programmatically. IE and Mapping primarily use structured
LLM calls, while Mapping and Judge form a bounded iterative
refinement loop.

The term *agent* describes the functional responsibility of each
component, while the workflow controls their execution and interaction.

Shared utilities for model configuration, LLM communication,
prompt loading, and input/output processing are available in
[`common/`](./common/).

For installation and execution instructions, refer to the
[main repository README](../README.md).
