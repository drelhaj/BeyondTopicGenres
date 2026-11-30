# Beyond Topic: Bibliographic Evidence Register

This repository contains the evidence register accompanying *Beyond Topic: A Critical Survey of Text Genre Classification in NLP Across Taxonomies, Languages, and Domains*, submitted to the journal *Natural Language Processing*. The register and its dataset-release verification report are available for inspection during peer review.

The register covers **109 bibliographic records (E000–E108)**. The literature cutoff is **8 September 2026**. For manuscripts included by that date, the register gives later publication details where available.

## Files

| File | Contents |
|---|---|
| [Beyond_Topic_Evidence_Register.csv](Beyond_Topic_Evidence_Register.csv) | Machine-readable register in UTF-8 CSV format, with one row per publication. It includes the audited `dataset_release` field, study characteristics, findings, limitations and source locations. |
| [Dataset_Release_Verification_Report.md](Dataset_Release_Verification_Report.md) | Source-linked report on the dataset-release audit. It documents corrections, distinguishes releases and study-specific subsets, and explains the five records with an unresolved release detail. |
| [Beyond_Topic_Evidence_Register.pdf](Beyond_Topic_Evidence_Register.pdf) | Readable landscape table. Select a record identifier to open the corresponding source. |
| [Beyond_Topic_Evidence_Register.tex](Beyond_Topic_Evidence_Register.tex) | LaTeX source for the eleven-column table. It can be compiled directly with XeLaTeX or included in the manuscript appendix. |

## Reading and verifying an entry

The `record_id` field links each CSV row to the corresponding entry in the PDF and LaTeX table. The `citation_key` links it to the manuscript bibliography. Records E001–E108 retain their original identifiers. E000 identifies Biber’s *Variation across Speech and Writing* (1988).

Each entry describes the languages and varieties examined, the dataset or study population, the classification target and label granularity, the model or analytical method, and the evaluation design. Read `principal_finding` alongside `important_limitations`, particularly when comparing results across datasets, languages or supervision conditions.

To verify a finding, follow `primary_source_url` and consult the sections, tables or figures listed in `source_location`. To trace a dataset-release decision, look up the same record identifier in the [verification report](Dataset_Release_Verification_Report.md).

## Dataset releases and versioning

The `dataset_release` field records the release, corpus version, collection snapshot, catalogue identifier or study-specific subset used in the original experiment, as far as the evidence permits. Entries covering several datasets identify them separately. A catalogue identifier may establish the parent resource even when the exact files selected by the authors remain unknown.

The register uses three conventions for missing or inapplicable information. Each applies to the particular dataset or release detail it describes.

| Entry | Meaning |
|---|---|
| **Not reported** | The study describes the data but gives no release identifier or snapshot for that component. |
| **Not applicable** | The contribution has no single experimental dataset to version, as with the edited volume E020 and the survey E091. |
| **Not established from accessible sources** | The accessible evidence is insufficient or conflicting. This applies to a specific release detail in E000, E018, E050, E053 and E056. The verification report explains what could be confirmed in each case. |

For example, E054 used an early FinCORE collection of **2,237 documents**, while E094 used the **10,754-document FinCORE v1.0** release. E073 used **Universal Dependencies v2.11**, and the authors’ repository identifies the paper’s test set as **UD-MULTIGENRE 1.1**. The repository also contains data generated later from UD v2.16.

When comparing results, read `dataset_release` alongside `dataset_population`, `taxonomy_label_granularity` and `evaluation_split_design`. Studies can use the same named corpus while selecting different texts, mapping labels differently or evaluating on different partitions.

## Evidence roles

| Code | Role | Records | Use in the survey |
|---|---|---:|---|
| D | Direct | 68 | Studies used primarily to examine the prediction or evaluation of communicative text genre or register. |
| S | Supporting | 33 | Resources, annotation frameworks, linguistic analyses, methodological studies, surveys and downstream applications that inform the classification problem. |
| B | Boundary | 8 | Work on adjacent uses of *genre*, including literary, film and symbolic-music categories, that helps define the scope of the survey. |
| | **Total** | **109** | |

These counts refer to publications. E096–E107, for example, comprise the AraGenre task overview and eleven system descriptions. All twelve concern the same benchmark and should be treated as related evidence when assessing generalisation to unseen genre labels.

## Reporting a correction

Please [open an issue](https://github.com/drelhaj/BeyondTopicGenres/issues) with the record identifier, the field concerned, the proposed correction and a supporting source. For a dataset-release correction, include the passage, catalogue entry or repository record that connects the proposed release to the original experiment.
