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

## Results and examples

Read per-tag metrics and example sequences alongside aggregate scores, especially for less frequent types.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

Python, PyTorch, transformers and scikit-learn. Use the splits and dataset references in the notebook.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
