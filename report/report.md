# Comparing Romanian from Romania with Romanian from Moldova

## Research Questions

How accurately can simple classifiers distinguish RO-origin from MD-origin news? Does topic-classification performance decrease when training and testing across regions? Which lexical, orthographic and source-related features help explain the differences?

This is a reproducible benchmark study, not evidence that the countries have separate languages or a sharp dialect boundary.

## Related Work

| Paper | Data and approach | Relevant finding and implication |
| --- | --- | --- |
| [Butnaru and Ionescu, 2019](https://arxiv.org/abs/1901.06543) | Introduces MOROCO; compares presence-bit character string kernels with character CNNs and squeeze-and-excitation CNNs on regional identification and topic classification. | String kernels perform strongly; named entities and spelling affect discrimination. Supports a classical baseline and examination of confounds. |
| [Zampieri et al., 2019](https://aclanthology.org/W19-1401/) | VarDial MRC includes regional identification and MD-to-RO/RO-to-MD topic classification, with a separate private competition test set. | The best regional-identification submission has macro-F1 0.8950; shallow approaches win the topic-transfer tasks. Competition scores must not be directly compared with the public MOROCO test scores here. |
| [Onose et al., 2019](https://aclanthology.org/W19-1418/) | Compares LSTM, BiGRU and hierarchical attention networks with different pretrained word embeddings. | A file-reading problem corrupts submissions. Corrected experiments report HAN regional macro-F1 0.930 and BiGRU topic-transfer macro-F1 0.701 and 0.803. Correct input/label alignment is essential; official and corrected scores are different results. |
| [Gaman and Ionescu, version 3, 2021](https://arxiv.org/abs/2007.15700v3) | Compares shallow/deep models, human annotation and ensembles on articles, sentences and tweets. | Performance drops as evaluation becomes harder; stacking obtains macro-F1 0.946 on articles and 0.699 on tweets in their reported setup. High article accuracy alone does not establish generalization. |
| [Gaman et al., 2020](https://aclanthology.org/2020.vardial-1.1/) | VarDial RDI trains using news and evaluates on MOROCO-Tweets. | The winning SVM ensemble has macro-F1 0.787592. News-to-tweets evaluation differs substantially from within-news regional classification. |
| [Coltekin, 2020](https://aclanthology.org/2020.vardial-1.17/) | Sparse word/character features, linear SVM ensembles, sentence splitting and adaptation to target data. | Target-domain data and adaptation matter; the winning adapted target-data system has macro-F1 about 0.79. We do not use test-set adaptation in our inductive experiments. |
| [Bobicev et al., 2017](https://aclanthology.org/W17-8102/) | Describes resources and tools for studying historical and geographical Romanian variation. | Relevant to a historical/POS/parsing extension, not a ready-made matched contemporary RO/MD evaluation. This entry is based on the abstract and treebank documentation; its full PDF was unavailable from the supplied link. |

The comparison above is based on the original papers' relevant sections, except where explicitly noted. Full bibliographic entries are in `references.bib`. Our study reproduces established tasks with simpler models and explicit data-quality controls; it does not claim to introduce these tasks.

## Data and Exploratory Analysis

MOROCO was collected by Andrei M. Butnaru and Radu Tudor Ionescu from five news websites per country. Website provenance determines the regional label. Text preprocessing removes HTML, normalizes whitespace and masks named entities with `$NE$`. Six topic labels are provided: culture, finance, politics, science, sports and tech.

| Split | RO | MD | Total |
| --- | ---: | ---: | ---: |
| Training | 11,751 | 9,968 | 21,719 |
| Validation | 3,205 | 2,716 | 5,921 |
| Test | 3,205 | 2,719 | 5,924 |

The release is licensed under CC BY-NC-SA 4.0. The notebook downloads revision `eb9ee0292d5064ce3bc6c904dcdd4708d3dbe1d3` without changing the raw files.

The corpus is appropriate for reproducible news classification, but not a representative sample of all Romanian usage. Topics, text lengths and spelling practices differ between the regional subsets. Publisher and date metadata are not available in the loaded records, so publisher-held-out and period-matched evaluation cannot be claimed.

Normalized-text checks find 390 validation documents and 365 test documents matching training texts, plus repeated texts within splits. Across the full release, four normalized-text groups have conflicting regional labels and 1,548 have conflicting topic labels. Topic ambiguity can represent overlapping subject matter or inconsistent single-label assignments; we do not invent corrected labels.

The controlled test subset removes overlap with training/validation, excludes internally conflicting text groups and retains one document per normalized text. It contains 5,352 documents. The balanced subset contains 1,848 documents, with 154 per region/topic group. These are sensitivity subsets, not replacements for the official benchmark.

## Methods and Evaluation

Four scikit-learn models are compared: Multinomial Naive Bayes, logistic regression, linear SVM and Ridge. Each has its own explicit training cell. They share a training-only word unigram/bigram vocabulary capped at 100,000 features with minimum document frequency two. NB uses counts; the other models use sublinear TF-IDF. Hyperparameters are fixed defaults rather than tuned. Validation scores are reported separately. Neither vocabulary/IDF nor model coefficients are fitted on validation or test data. This compares simple fixed configurations, not each model's best achievable performance.

Evaluation method one uses accuracy, macro-F1 and confusion matrices. Method two is one fixed exact McNemar comparison of SVM versus logistic regression on the controlled test subset. There is no family of multiple significance tests to correct. A p-value does not establish linguistic causation or measure a difference in macro-F1. The official test has already been inspected in prior work; this is benchmark reproduction, not a blind holdout.

Topic models use the same fixed configurations and are trained separately on RO and MD. Each is evaluated on both target regions. Transfer gaps compare cross-region and within-region predictions on the same target documents.

The topic experiment uses 3,402 unique, unambiguous training documents per region, with equal counts per topic. Evaluation uses the balanced test subset, 924 documents per target region, excluding overlap with both original training and validation. Training-set filtering uses training labels only. Text lengths and publisher styles remain uncontrolled.

## Results

### Regional Classification

| Model | Official accuracy | Official macro-F1 | Controlled accuracy |
| --- | ---: | ---: | ---: |
| Naive Bayes | 0.8803 | 0.8793 | 0.8784 |
| Logistic regression | 0.9176 | 0.9164 | 0.9129 |
| Linear SVM | 0.9426 | 0.9419 | 0.9378 |
| Ridge | 0.9392 | 0.9384 | 0.9344 |
| Training-majority reference | 0.5410 | 0.3511 | 0.4944 |

Linear SVM has the highest regional-classification point accuracy here. Its controlled accuracy is 0.9378, compared with logistic regression's 0.9129. The paired comparison has 174 texts correct only for SVM and 41 correct only for logistic regression. Source-marker removal and additional sensitivity experiments are not part of this simpler implementation.

### Matched-Data Topic Transfer

| Model | MD-to-MD accuracy | RO-to-MD accuracy | RO-to-RO accuracy | MD-to-RO accuracy |
| --- | ---: | ---: | ---: | ---: |
| Naive Bayes | 0.8571 | 0.6991 | 0.8063 | 0.7186 |
| Logistic regression | 0.8799 | 0.7348 | 0.8366 | 0.7035 |
| Linear SVM | 0.9015 | 0.7619 | 0.8517 | 0.7262 |
| Ridge | 0.8994 | 0.7641 | 0.8561 | 0.7251 |

Every model loses accuracy under cross-region transfer on this matched sample. The SVM loses 13.96 percentage points on MD target texts and 12.55 on RO target texts. These are target-fixed comparisons, not comparisons of two different test populations. Model metrics, transfer gaps and the fixed paired comparison are saved as CSV files.

### Vocabulary and Collocations

The lexical analysis balances training documents by topic and region and excludes ambiguous duplicate groups. It compares normalized frequencies of alphabetic word tokens and frequent adjacent bigram candidates. Masked entities, numbers and punctuation act as boundaries; bigrams are not joined across those boundaries. Publisher markers are not automatically removed.

The sampled MD texts contain 768,927 counted word tokens and 41,603 types; RO texts contain 906,018 word tokens and 48,536 types. Unequal token totals mean these type counts must not be interpreted as proof of greater lexical diversity. Per-million frequencies, training-model coefficients and context samples for `plan` and `proiect` are available in the saved results. Frequent bigrams are descriptive candidates, not statistically established collocations or universally regional expressions.

## Interpretation and Limitations

The results demonstrate a regional distribution-shift problem for this news topic-classification setup, including after matching training document counts and topic composition. They do not isolate dialect as the cause: publisher style, article content, spelling, length and annotation practices can contribute.

Normalized exact deduplication does not remove every near-duplicate or account for all dependencies between articles. Statistical comparisons are conditional on the evaluated samples and the usual assumptions of paired tests. The matched comparison uses one reproducible sample, not a population-wide estimate.

## Presentation and Remaining Course Requirements

Present the research questions, at least five related works, data provenance/EDA, the four-model comparison, both evaluation methods, transfer results and limitations. For the demo, open the notebook and show the main metric table, matched transfer table and saved results; the README documents a clean full execution.

This is a mid-term report draft. The final LaTeX template and mandatory course-team feedback have not been supplied and must be incorporated for the final submission. Historical data, POS/parsing and neural perplexity remain optional future work.
