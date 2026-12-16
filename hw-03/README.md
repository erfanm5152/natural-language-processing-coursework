# Prompting for sentiment classification

## Problem

Compare learned continuous prompts with text instructions for classifying sentiment.

## Approach

Train prompt embeddings in a soft-prompt setup. A decoder-only model uses discrete hard prompts and a separate tuning configuration. Apply consistent input truncation and sentiment-label mapping before comparing.

```mermaid
flowchart LR
    A["Prepare labeled sentiment texts"]
    B["Select soft or hard prompting"]
    C["Tune or generate predictions"]
    D["Map outputs and evaluate"]
    A --> B --> C --> D
```

## Results and examples

Saved outputs distinguish which runs produced classification metrics. The notebook includes a recorded error; the report and captions identify the archived evidence used.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

Python, PyTorch, transformers, Hugging Face datasets and the packages listed in the notebook. Provide authentication via HF_TOKEN for gated models.

Set the HF_TOKEN environment variable before running cells that require Hugging Face authentication.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
