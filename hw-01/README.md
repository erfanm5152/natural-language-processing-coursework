# Statistical and neural language models

## Problem

Predict a next word and test how different contexts and lemmatization change the task.

## Approach

Build unigram, bigram and trigram models and a feed-forward neural predictor. Compare the original and lemmatized text settings using the same evaluation workflow.

```mermaid
flowchart LR
    A["Clean and tokenize text"]
    B["Build counts or train the neural model"]
    C["Predict the next word"]
    D["Compare perplexity and predictions"]
    A --> B --> C --> D
```

### Experimental design

Unigram, bigram and trigram models vary how many preceding tokens influence a prediction. The feed-forward model maps a fixed input context to vocabulary scores. Treat lemmatization as a preprocessing condition and compare the locally generated prediction rows under matching input text. Perplexity is best compared under the same tokenization and split.

## Results and examples

Perplexity summarizes sequence likelihood. Run the notebook with authorized local data to generate predictions.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

Python, PyTorch, pandas and NLP preprocessing packages used in the notebook. The course dataset archive supplies train, validation and test CSVs.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)

### Synthetic context example

Consider two invented tokens following the same prefix, 'the robot'. If a worked example assigns the continuations 'waited' and 'moved' probabilities 0.7 and 0.3, the negative log-likelihood for 'waited' is approximately 0.357. The corresponding one-token perplexity is about 1.43. Changing the preceding context changes the distribution available to a bigram or trigram model.
