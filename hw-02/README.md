# Named entities and part-of-speech tags

## Problem

Assign named-entity and part-of-speech labels to tokens and evaluate each labeling task separately.

## Approach

Prepare token and label sequences for NER, then compare a simple POS baseline with a recurrent GRU tagger. Preserve the mapping between original tokens and labels during evaluation.

```mermaid
flowchart LR
    A["Align tokens with labels"]
    B["Prepare separate NER and POS batches"]
    C["Fit the baseline or sequence model"]
    D["Evaluate labels and sample errors"]
    A --> B --> C --> D
```

### Experimental design

For NER, the task is to identify entity boundaries and classes in a token sequence. For POS, the label describes the grammatical role of each token. The recurrent POS model can learn from token order. Compare its per-tag results with the baseline using the original labels and report rare-tag errors separately from the overall score.

### Worked token-alignment example

![Invented sentence with aligned tokens, example BIO entity tags and grammatical labels](token-label-alignment.png)

In this invented sequence, the entity span for New York uses a begin tag followed by an inside tag. Each token still has its own grammatical label. During evaluation, dropping punctuation or splitting a word requires the expected label sequence to stay aligned. The report below contains the submitted per-tag metrics. The English example uses generic BIO labels for illustration. Use the course tag maps in the notebook for actual evaluation.

## Results and examples

Read per-tag metrics and example sequences alongside aggregate scores, especially for less frequent types.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

Python, PyTorch, transformers and scikit-learn. Use the splits and dataset references in the notebook.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
