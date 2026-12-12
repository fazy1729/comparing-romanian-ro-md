# Comparing Romanian from Romania with Romanian from Moldova

A local, notebook-based comparison of RO-origin and MD-origin Romanian news using MOROCO. The experiments compare four classical classifiers, cross-region topic transfer, vocabulary and collocations.

## Run

Use Python 3.9 or newer. From this directory:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Open `analysis.ipynb` in VS Code with the Python and Jupyter extensions, select `.venv/bin/python` as the kernel, and run the cells in order. The first run downloads the pinned MOROCO revision. Internet access is needed for that download, not for model training.

To execute the entire notebook from a fresh kernel:

```sh
.venv/bin/python - <<'PY'
import nbformat
from nbclient import NotebookClient

notebook = nbformat.read("analysis.ipynb", as_version=4)
NotebookClient(
    notebook,
    timeout=1800,
    kernel_name="python3",
    resources={"metadata": {"path": "."}},
).execute()
nbformat.write(notebook, "analysis.ipynb")
PY
```

The notebook saves metrics, ID-aligned predictions, comparisons and figures under `results/`. Raw data and the virtual environment are not committed.

## Experiments

The four models are Multinomial Naive Bayes, logistic regression, linear SVM and Ridge. Each has its own explicit training cell. They share a training-only word unigram/bigram vocabulary; NB uses counts and the other three use TF-IDF. Model hyperparameters are fixed defaults, not tuned. Validation results are reported separately, and models are not refitted on validation data.

Regional classification uses the official MOROCO splits. Accuracy, macro-F1 and confusion matrices compare all four models. One fixed paired comparison, SVM versus logistic regression, uses exact McNemar's test on the overlap-filtered test subset. No multiple-comparison correction is needed for that single test.

Topic classification trains separately on each region and evaluates both regions, producing RO-to-RO, RO-to-MD, MD-to-MD and MD-to-RO comparisons. Training and evaluation document counts are matched by region and topic. Evaluation excludes overlap with the original training and validation sets. Text groups with conflicting region or topic labels are excluded within each controlled split before deduplication. Training filtering uses training labels only. Text lengths and publisher styles are not matched.

The remaining cells compare word frequencies, adjacent bigram candidates, logistic-regression features and contexts for `plan` and `proiect`. Masked entities and punctuation prevent bigrams from being joined across those boundaries. Publisher markers are not automatically removed.

## Data and limitations

[MOROCO](https://github.com/butnaruandrei/MOROCO), by Andrei M. Butnaru and Radu Tudor Ionescu, contains 33,564 news articles from five websites per country and six topics. The official split sizes are 21,719 training, 5,921 validation and 5,924 test documents. Region labels are based on publisher provenance, not independent linguistic annotation. Named entities are masked with `$NE$`.

Dataset revision: `eb9ee0292d5064ce3bc6c904dcdd4708d3dbe1d3`.

The dataset is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Downloaded text is kept unchanged; derived research results must retain appropriate attribution and applicable license terms. The upstream loader is not copied.

Topic, text length, spelling, publisher style, repeated articles and inconsistent labels can confound regional classification. Country of publication is not equivalent to a distinct language or a sharply bounded dialect. These experiments reproduce an existing benchmark; the test set has already been inspected in prior work and is not a new blind evaluation. Normalized-text deduplication does not detect every near-duplicate or establish publisher-level independence.

Historical texts, POS/parsing and neural language-model perplexity are outside the implemented scope. The supplied UD treebanks are not a matched contemporary RO/MD dataset.

## Prior work and credit

The experiment structure builds on the colleague's [shared notebook](https://colab.research.google.com/drive/16JK3mGTfy5Jeyqj-OHFa6BRyaNYbrZym), including its EDA and four-model comparison. This notebook uses scikit-learn rather than its custom logistic-regression implementation. References are in `report/references.bib`; the written report must use reproduced results and the course's final template.
