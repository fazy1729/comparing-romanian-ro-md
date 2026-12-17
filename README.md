# Comparing Romanian from Romania with Romanian from Moldova
 
A local, notebook-based comparison of RO-origin and MD-origin Romanian news using MOROCO. The experiments compare four classical classifiers, cross-region topic transfer and word frequencies.
 
## Run
 
Use Python 3.9 or newer. From this directory:
 
```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```
 
Open `presentation.ipynb` in VS Code with the Python and Jupyter extensions, select `.venv/bin/python` as the kernel, and run the cells in order. The first run downloads the pinned MOROCO revision. Internet access is needed for that download, not for model training.
 
To execute the entire notebook from a fresh kernel:
 
```sh
.venv/bin/python - <<'PY'
import nbformat
from nbclient import NotebookClient
 
notebook = nbformat.read("presentation.ipynb", as_version=4)
NotebookClient(
    notebook,
    timeout=1800,
    kernel_name="python3",
    resources={"metadata": {"path": "."}},
).execute()
nbformat.write(notebook, "presentation.ipynb")
PY
```
 
The notebook saves dataset sizes, metrics, predictions with document IDs, the McNemar comparison, topic-transfer scores, word frequencies and the confusion-matrix figure under `results/presentation/`. Raw data and the virtual environment are not committed.
 
## Experiments
 
The four models are Multinomial Naive Bayes, logistic regression, linear SVM and Ridge. Each has its own explicit training cell. They share a training-only word unigram/bigram vocabulary; NB uses counts and the other three use TF-IDF. Model hyperparameters are fixed defaults, not tuned. Validation accuracy is reported separately, and models are not refitted on validation data.
 
Regional classification uses the official MOROCO splits. Accuracy, macro-F1 and confusion matrices compare all four models. One fixed paired comparison, SVM versus logistic regression, uses exact McNemar's test on the overlap-filtered test subset. No multiple-comparison correction is needed for that single test.
 
Topic classification uses linear SVM only, with a separate TF-IDF vocabulary and model for each region. Each model is evaluated on both regions, producing RO-to-RO, RO-to-MD, MD-to-MD and MD-to-RO comparisons. Training and evaluation document counts are matched by region and topic. Evaluation excludes overlap with the original training and validation sets. Text groups with conflicting region or topic labels are excluded within each controlled split before deduplication. Training filtering uses training labels only. Text lengths and publisher styles are not matched.
 
The last analysis compares word frequencies per million words in the matched training texts, with a separate look at `plan` and `proiect`. Only words with at least 20 occurrences are kept. Masked entities are excluded; publisher markers are not. Diacritics are not unified, so `în` and `in` are counted as different words. Because some texts are written without diacritics, the largest differences partly reflect spelling, not word choice.
 
## Data and limitations
 
[MOROCO](https://github.com/butnaruandrei/MOROCO), by Andrei M. Butnaru and Radu Tudor Ionescu, contains 33,564 news articles from five websites per country and six topics. The official split sizes are 21,719 training, 5,921 validation and 5,924 test documents. Region labels are based on publisher provenance, not independent linguistic annotation. Named entities are masked with `$NE$`.
 
Dataset revision: `eb9ee0292d5064ce3bc6c904dcdd4708d3dbe1d3`.
 
The dataset is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Downloaded text is kept unchanged; derived research results must retain appropriate attribution and applicable license terms. The upstream loader is not copied.
 
Topic, text length, spelling, publisher style, repeated articles and inconsistent labels can confound regional classification. Country of publication is not equivalent to a distinct language or a sharply bounded dialect. These experiments reproduce an existing benchmark; the test set has already been inspected in prior work and is not a new blind evaluation. Normalized-text deduplication does not detect every near-duplicate or establish publisher-level independence.
 
Historical texts, POS/parsing and neural language-model perplexity are outside the implemented scope. The supplied UD treebanks are not a matched contemporary RO/MD dataset.
 
## Prior work and credit
 
Computational work on Romanian from Romania versus Romanian from Moldova starts with the release of MOROCO in 2019. VarDial shared tasks followed: cross-dialect topic identification on news (MRC, 2019) and Romanian dialect identification (RDI, 2020 and 2021), where the 2020 test set consists of tweets. Across these studies, sparse n-gram models with linear or kernel classifiers remain competitive with neural networks, and scores fall sharply when the test texts are shorter or come from another genre.
 
| Paper | What it did | Main result | Link to this project |
| --- | --- | --- | --- |
| [Butnaru and Ionescu, 2019](https://aclanthology.org/P19-1068/) | Introduced MOROCO. Compared string-kernel ridge regression with character CNNs on region and topic classification. | The string kernel wins: 0.9413 accuracy and 0.9406 macro-F1 for region on the official test split. | Source of our data, splits, labels and tasks. |
| [Zampieri et al., 2019](https://aclanthology.org/W19-1401/) | Report on VarDial 2019, including the MRC task with a separate private test set. Five teams took part. | Best region macro-F1 is 0.8950, from an ensemble of character CNNs and SVMs. A linear SVM wins both topic-transfer subtasks. | Same region and topic-transfer tasks. Different test set, so scores are not directly comparable. |
| [Wu et al., 2019](https://aclanthology.org/W19-1406/) | Linear SVM on character and word n-grams with BM25 weighting; `C` and n-gram ranges tuned by random search. | First place in both topic-transfer subtasks. After fixing a label-alignment error, macro-F1 is 0.9620 for region, 0.6908 for MD-to-RO and 0.8193 for RO-to-MD. | Closest method to our linear SVM. We use word n-grams only, TF-IDF and the default `C`. |
| [Găman and Ionescu, 2022](https://arxiv.org/abs/2007.15700v3) | Compared string kernels, neural networks, Romanian BERT, ensembles and human annotators on articles, sentences and tweets. | The stacking ensemble reaches 0.946 macro-F1 on articles but 0.699 on tweets. Ten human annotators average 53.2% accuracy on single sentences. | High accuracy on full articles does not show that a model generalizes beyond news. |
| [Çöltekin, 2020](https://aclanthology.org/2020.vardial-1.17/) | Linear SVMs trained on news and/or a small set of tweets, then tested on tweets (RDI 2020). | First place with 0.788 macro-F1 when trained on tweets only; training on all the news gives 0.784. In-domain cross-validation on whole news articles gives 0.963. | Shows how much of a regional SVM's score depends on the news domain. |
 
**Most representative paper: Butnaru and Ionescu (2019).** It defines the corpus, the official splits and both tasks reproduced here, and the other four papers build on its data. Its regional scores can also be set directly beside ours, because both use the official 5,924-document test split:
 
| Regional classification, official test split | Accuracy | Macro-F1 |
| --- | ---: | ---: |
| String kernels + kernel ridge regression (Butnaru and Ionescu, 2019) | 0.9413 | 0.9406 |
| Character CNN + squeeze-and-excitation (Butnaru and Ionescu, 2019) | 0.9299 | 0.9293 |
| Linear SVM, word unigrams and bigrams (this notebook) | 0.9426 | 0.9419 |
 
The gap between our SVM and the string kernel is about eight documents, so we treat the two results as equivalent, not as an improvement. The paper also reports lower topic scores across regions than within a region, and it lists spellings such as `sînt`, `cînd` and `pînă` among the strongest MD features. Our notebook shows the same two patterns: topic accuracy drops across regions, and in the matched training texts `sînt` occurs 606 times in MD and 2 times in RO, `cînd` 328 and 4, `pînă` 345 and 1.
 
This project does not introduce a new task or dataset. It adds an overlap-filtered test subset, topic transfer with matched document counts, and an exact McNemar test between two classifiers.
 
MOROCO was created by Andrei M. Butnaru and Radu Tudor Ionescu. Full references are in `report/references.bib`.
 
