# Contributing to Hydro-SE Bench

We welcome contributions that help improve and extend Hydro-SE Bench, including new questions, corrections to existing questions, and evaluation results for newly released models. Please open a GitHub issue to discuss a proposal before submitting a pull request. You may also contact us at zhaojianshi@tsinghua.edu.cn or husr@mail.tsinghua.edu.cn.

## Current scope and future development

Hydro-SE Bench currently focuses on objectively scored single-answer and multiple-answer multiple-choice questions. Questions proposed for inclusion in the current benchmark should follow this format.

We plan to expand the benchmark to other formats, such as open-ended engineering questions, multimodal tasks, and interactive agent-based evaluations involving external data or tools. As these formats are introduced, we will update these guidelines with their submission and validation requirements. We welcome discussion and collaboration on future changes to the number of questions, question formats, and evaluation dimensions.

## Proposing new questions

A proposed question should address a hydro-science or engineering topic within the benchmark's scope and add useful coverage without duplicating an existing item.

Please provide the following information with every initial proposal:

- The question, answer options, and correct answer;
- The proposed subfield and task category: A (basic conceptual knowledge), B (engineering application), or C (reasoning and calculation);
- Whether the question is single-answer or multiple-answer; and
- Whether an LLM assisted in drafting the question.

An explanation of the correct answer and a verifiable supporting source are encouraged for an initial proposal. 

Please follow the fields described in the [benchmark data format](https://github.com/cwthu26/Hydro-SE_Bench#-data-format). Submit only material that you have the right to share, and do not include confidential or restricted content.

## Review and inclusion

Before submitting a question for inclusion, contributors should arrange for three Hydro-SE domain experts to review it. Each reviewer should check the technical correctness and source support of the answer, the clarity of the question and options, the proposed subfield and task category, and possible ambiguity or duplication. Please provide a brief record of each review, including the reviewer's assessment, any revisions made, and approval of the final version. Include reviewer names and affiliations only with their permission; review records containing personal contact details may be sent to the maintainers by email rather than posted publicly.

A question should be submitted for inclusion only after all three reviewers have approved its final version. Maintainers will check the question and review records for completeness and consistency with the benchmark's criteria. We may request clarification, revisions, or additional review before deciding whether to include an item. Approval by the contributor's reviewers does not guarantee inclusion.

Approved questions will be incorporated into a future benchmark version. The original 4,000-question release will remain identifiable, and results obtained with different benchmark versions will be labelled separately.

## Contributing new model results

Researchers may propose results for additional models using the procedure in the [evaluation code guide](https://github.com/cwthu26/Hydro-SE_Bench/blob/main/code/README.md). Please provide the benchmark version and language, exact model identifier and access date, API or inference settings, and any departures from the documented procedure. Include question-level predictions and the run manifest where sharing is permitted, together with the calculated scores.

Maintainers will check submissions for completeness and consistency with the evaluation protocol before adding them to the reference results. Results obtained using different benchmark versions or evaluation settings will be labelled separately.

## Reporting corrections

Please open a GitHub issue to report a suspected answer-key error, ambiguous question, translation issue, or outdated standard. Include the question ID, an explanation of the problem, and supporting evidence. Accepted corrections will be documented in the relevant release notes.

## Contributor credit and rights

We will record the names of contributors of accepted questions and identify their contributions by question ID in the dataset documentation. Please provide the name you wish to have displayed, and confirm that you agree to its publication.

Contributors retain any copyright they hold in their original submissions; submitting a question does not transfer that copyright to the Hydro-SE Bench team. By submitting material for inclusion, contributors confirm that they have the right to share it and agree that accepted material may be distributed as part of Hydro-SE Bench under the repository's [MIT License](https://github.com/cwthu26/Hydro-SE_Bench/blob/main/LICENSE). Please do not submit questions copied from textbooks, examination papers, other benchmarks, or restricted materials without the necessary permission.
