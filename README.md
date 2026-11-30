
# Beyond Topic: Bibliographic Evidence Register

This repository contains the evidence register accompanying *Beyond Topic: A Critical Survey of Text Genre Classification in NLP Across Taxonomies, Languages, and Domains*, submitted to the journal *Natural Language Processing*. The machine-readable register is available for inspection during peer review.

The register covers **109 bibliographic records**. The literature cutoff is **8 September 2026**. For manuscripts already included by that date, later publication details are recorded where available.

## Files

| File | Contents |
|---|---|
| [Beyond_Topic_Evidence_Register.csv](https://github.com/drelhaj/BeyondTopicGenres/blob/main/Beyond_Topic_Evidence_Register.csv) | Machine-readable register in UTF-8 CSV format, with one row per publication. Includes citation keys, study characteristics, dataset releases, findings, limitations and source locations. |
| [Beyond_Topic_Evidence_Register.pdf](https://github.com/drelhaj/BeyondTopicGenres/blob/main/Beyond_Topic_Evidence_Register.pdf) | Readable landscape table. Select a record identifier to open the corresponding source. |
| [Beyond_Topic_Evidence_Register.tex](https://github.com/drelhaj/BeyondTopicGenres/blob/main/Beyond_Topic_Evidence_Register.tex) | LaTeX source for the eleven-column table. It can be compiled directly with XeLaTeX or included in the manuscript appendix. |

## Reading and verifying an entry

The `record_id` field links each CSV row to the corresponding entry in the PDF and LaTeX table. The `citation_key` links it to the manuscript bibliography. Records E001–E108 retain their original identifiers. Biber's *Variation across Speech and Writing* (1988) is assigned E000.

Each entry describes the languages and varieties examined, the dataset or study population, the classification target and label granularity, the model or analytical method, and the evaluation design. The `principal_finding` and `important_limitations` fields should be read together, particularly when comparing results across datasets, languages or supervision conditions.

To check a finding, follow `primary_source_url` and consult the sections, tables or figures identified in `source_location`. Where information is unavailable or an experimental condition is unspecified, the entry identifies the extent to which the relevant study characteristics could be established.

## Dataset releases and versioning

The `dataset_release` field identifies the dataset release, collection snapshot, catalogue identifier or derived corpus version used in the original study, where documented.

Examples include:

- New York Times Annotated Corpus (LDC2008T19).
- GINCO 1.0.
- Universal Dependencies v2.7 and v2.11.
- Czech National Corpus SYN2020.
- HPLT v2.

Dataset versions are distinguished from publication versions. A subsequently published version of an article does not necessarily indicate a different experimental dataset.

The following conventions apply:

- **Not reported:** The original publication does not specify the relevant dataset release or version.
- **Not applicable:** Dataset release information is not applicable to the contribution.
- Where an exact release cannot be established from the available evidence, the entry indicates this limitation without assuming a particular version.

The use of the same dataset name across publications does not necessarily establish equivalence between their underlying collections, extracted texts, annotations, taxonomies, label mappings or evaluation partitions. Dataset-release information should therefore be considered alongside the reported study characteristics and evaluation conditions when interpreting comparative results.

## Evidence roles

| Code | Role | Records | Use in the survey |
|---|---|---:|---|
| D | Direct | 68 | Studies used primarily to examine the prediction or evaluation of communicative text genre or register. |
| S | Supporting | 33 | Resources, annotation frameworks, linguistic analyses, methodological studies, surveys and downstream applications that inform the classification problem. |
| B | Boundary | 8 | Work on adjacent uses of *genre*, including literary, film and symbolic-music categories, that helps define the scope of the survey. |
| | **Total** | **109** | |

The counts refer to publications rather than independent experiments. In particular, E096–E107 comprise the AraGenre task overview and eleven system descriptions using the same benchmark. They should be treated as related evidence when interpreting claims about generalisation to unseen genre labels.

## Reporting a correction

Please [open an issue](../../issues) with the record identifier, the field concerned, the proposed correction and a page, section, table or figure reference from the original publication.
