# Information Extraction, Dialogue, and Intelligent Chatbots

- [Assignment brief](information-extraction-dialogue-and-intelligent-chatbots-brief.pdf)
- [Start with the first notebook](code/lab_07_named_entity_recognition.ipynb)
- [Lab write-up by task](information-extraction-dialogue-and-intelligent-chatbots-report.pdf)

## Overview

This project is composed of five parts which apply neural networks to information extraction, dialogue modelling and prompt engineering. I implemented the main components of the different systems and compared their performance by changing architectures, data handling and hyperparameters.

Follow the notebooks in the order below for Parts A–E of the brief. The PDF brings together my code excerpts, results and discussion for those same tasks.

## Implementations

| Notebook | Description |
| --- | --- |
| [lab_07_named_entity_recognition.ipynb](code/lab_07_named_entity_recognition.ipynb) | Implemented a bidirectional GRU and feedforward network for named entity recognition. |
| [lab_08_coreference_resolution.ipynb](code/lab_08_coreference_resolution.ipynb) | Implemented candidate mention pairs, a mention-ranking model, negative sampling and coreference evaluation. |
| [lab_09_dialogue_act_tagging.ipynb](code/lab_09_dialogue_act_tagging.ipynb) | Compared BiLSTM and CNN-BiLSTM taggers on Switchboard dialogue acts and tested class weighting. The saved CNN-BiLSTM takes one padded utterance per prediction. |
| [lab_10_seq2seq_dialogue_model.ipynb](code/lab_10_seq2seq_dialogue_model.ipynb) | Implemented an encoder-decoder dialogue model using attention and experimented with response generation and beam search. |
| [lab_11_llm_prompt_engineering.ipynb](code/lab_11_llm_prompt_engineering.ipynb) | Used quantised Llama 2 for zero-shot generation, summarisation and translation, and compared one-shot and few-shot prompts for named entity recognition and dialogue act tagging. |

## Results and Observations

In the information extraction experiments I evaluated the predicted entities and coreference clusters using precision, recall and F1 scores. In the dialogue act tagging experiment I compared overall accuracy and the results for minority tags `br` and `bf` across the saved runs.

For the seq2seq dialogue model I compared example responses and attention heatmaps from epochs 5, 50 and 100. I observed more coherent responses in some of the later examples. In the Llama 2 experiments I compared the one-shot and few-shot outputs qualitatively, including which entities and dialogue turns each prompt covered.

## Running the Notebooks

Use each notebook's setup cells in its own environment. For local Jupyter, start from `code/` so the relative paths resolve. Labs 7–10 use the course archives listed below. The notebooks and their saved outputs are included. Downloaded data and model weights are obtained separately.

- **Lab 7:** `NER_data.zip` supplies the CoNLL-2003 JSON splits and filtered 100-dimensional GloVe embeddings.
- **Lab 8:** `Coref_data.zip` supplies the JSONL splits, filtered embeddings and the `metrics.py` module imported by the notebook.
- **Lab 9:** `DA_data.zip` supplies the Switchboard data under `swda/`.
- **Lab 10:** `CA_data.zip` supplies the movie dialogue files, 50-dimensional GloVe embeddings and `final_pairs_v21.pkl`. Run the training section before the checkpoint-loading cells. It writes the encoder and decoder files used for the comparisons at epochs 5, 50 and 100.
- **Lab 11:** The notebook downloads the [Llama 2 13B Chat GGML model](https://huggingface.co/TheBloke/Llama-2-13B-chat-GGML), specifically `llama-2-13b-chat.ggmlv3.q5_1.bin` (about 9.8 GB). It uses `llama-cpp-python==0.1.78` with a CUDA build command in the runnable setup cell. The notebook also shows a CPU setup in its Markdown instructions.

## Folder structure

~~~text
information-extraction-and-dialogue-systems/
├── README.md
├── information-extraction-dialogue-and-intelligent-chatbots-brief.pdf
├── information-extraction-dialogue-and-intelligent-chatbots-report.pdf
└── code/
    ├── .gitignore
    ├── lab_07_named_entity_recognition.ipynb
    ├── lab_08_coreference_resolution.ipynb
    ├── lab_09_dialogue_act_tagging.ipynb
    ├── lab_10_seq2seq_dialogue_model.ipynb
    └── lab_11_llm_prompt_engineering.ipynb
~~~
