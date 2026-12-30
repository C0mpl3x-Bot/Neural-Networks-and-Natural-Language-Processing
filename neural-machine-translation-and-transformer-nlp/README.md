# Neural Machine Translation and Transformer NLP

- [Assignment brief](neural-machine-translation-and-transformer-nlp-brief.pdf)
- [Start with the first notebook](code/lab_01_02_neural_machine_translation.ipynb)
- [Lab write-up by task](neural-machine-translation-and-transformer-nlp-report.pdf)

## Overview

This project is composed of five parts in which I implemented and evaluated neural networks and pretrained language models for translation, sentiment analysis, generation and summarisation. The notebook for each part contains the implementation and the associated experiments.

Follow the notebooks in the order below for Parts A–E of the brief. The PDF brings together my code excerpts, results and discussion for those same tasks.

## Implementations

| Notebook | Description |
| --- | --- |
| [lab_01_02_neural_machine_translation.ipynb](code/lab_01_02_neural_machine_translation.ipynb) | Implemented a Vietnamese-to-English sequence-to-sequence translation model and compared decoders with and without attention. |
| [lab_03_aspect_based_sentiment_analysis_with_bert.ipynb](code/lab_03_aspect_based_sentiment_analysis_with_bert.ipynb) | Compared DistilBERT classifiers on MAMS aspect-based sentiment data using a sequence classification head, masked average pooling and an LSTM. |
| [lab_04_natural_language_generation.ipynb](code/lab_04_natural_language_generation.ipynb) | Implemented greedy and beam search for GPT-2 text generation, including an approach to reduce repetition in generated text. |
| [lab_05_social_media_humour_regression.ipynb](code/lab_05_social_media_humour_regression.ipynb) | Used DistilBERT for HaHackathon humour regression and compared preprocessing, augmentation, ensembling and multitask learning with offence rating. |
| [lab_06_summarisation_and_data_generation.ipynb](code/lab_06_summarisation_and_data_generation.ipynb) | Fine-tuned T5-small for XSum summarisation and keyword-conditioned text generation. |

## Results and Observations

In the saved translation runs, test BLEU was 4.23 for the model without attention and 15.30 for the model with attention.

For sentiment analysis I compared the training and validation curves of the different architectures. In the humour regression experiment I compared the mean squared error of the single-task, ensemble and multitask models. For summarisation I compared the two T5 models on the same document. The fine-tuned model scored higher on ROUGE-2, ROUGE-L and ROUGE-Lsum. The original model scored higher on ROUGE-1 for that example.

## Running the Notebooks

Use each notebook's setup cells in its own environment. For local Jupyter, start from `code/` so the relative paths resolve. The archive cells use tools such as `wget` and `unzip`. The repository includes the notebooks and their saved outputs. Corpora, model downloads and checkpoints are obtained or generated separately.

- **Labs 1–2:** The course `NMT_data.zip` supplies `data.30.vi` and `data.30.en`. The notebook installs `sacrebleu` for BLEU scoring.
- **Lab 3:** The notebook downloads the MAMS `train.xml`, `val.xml` and `test.xml` files into its working directory and loads pretrained DistilBERT.
- **Lab 4:** The notebook downloads the pretrained GPT-2 model and tokenizer through Transformers.
- **Lab 5:** The extraction cell expects `/content/hahackathon_data.zip` in Colab. The notebook reads `train.csv`, `dev.csv` and `test.csv` from `hahackathon data/` under the working directory. Its `from transformers import AdamW` import is available in `transformers==4.49.0` and was removed in 4.50.0. If you install 4.49.0 for this lab, skip the unpinned Transformers install line.
- **Lab 6:** The notebook uses T5-small and splits the first 10% of the XSum validation split into its own training and validation sets. The saved installation output records `datasets==3.3.2` and `evaluate==0.4.3`.

## Folder structure

~~~text
neural-machine-translation-and-transformer-nlp/
├── README.md
├── neural-machine-translation-and-transformer-nlp-brief.pdf
├── neural-machine-translation-and-transformer-nlp-report.pdf
└── code/
    ├── .gitignore
    ├── lab_01_02_neural_machine_translation.ipynb
    ├── lab_03_aspect_based_sentiment_analysis_with_bert.ipynb
    ├── lab_04_natural_language_generation.ipynb
    ├── lab_05_social_media_humour_regression.ipynb
    └── lab_06_summarisation_and_data_generation.ipynb
~~~
