# Neural Networks and Natural Language Processing

This repository contains two projects composed of several neural NLP implementations completed during my MSc in Artificial Intelligence. The first project covers translation, pretrained transformers and text generation. The second explores information extraction and dialogue systems, including experiments with a conversational large language model.

## Projects

Each assignment spans five notebooks. Click a project name for its overview, lab notebooks, and setup instructions. Use the brief for Parts A–E and the write-up for my implementations and results by task.

| Project | Description | Documents |
| --- | --- | --- |
| [Neural Machine Translation and Transformer NLP](neural-machine-translation-and-transformer-nlp/README.md) | Machine translation, aspect-based sentiment, text generation, humour regression and summarisation. | [Lab write-up by task](neural-machine-translation-and-transformer-nlp/neural-machine-translation-and-transformer-nlp-report.pdf)<br><br>[Assignment brief](neural-machine-translation-and-transformer-nlp/neural-machine-translation-and-transformer-nlp-brief.pdf) |
| [Information Extraction, Dialogue, and Intelligent Chatbots](information-extraction-and-dialogue-systems/README.md) | Named entity recognition, coreference resolution, dialogue act tagging, conversational models and prompt engineering. | [Lab write-up by task](information-extraction-and-dialogue-systems/information-extraction-dialogue-and-intelligent-chatbots-report.pdf)<br><br>[Assignment brief](information-extraction-and-dialogue-systems/information-extraction-dialogue-and-intelligent-chatbots-brief.pdf) |

## Setup

The notebooks were developed in separate lab environments. The setup cells show how to obtain the external data and models each experiment uses. Check the project README for the required downloads, working directories and older dependencies before running a notebook.

## Folder structure

~~~text
Neural-Networks-and-Natural-Language-Processing/
├── README.md
├── .gitignore
├── information-extraction-and-dialogue-systems/
│   ├── README.md
│   ├── information-extraction-dialogue-and-intelligent-chatbots-brief.pdf
│   ├── information-extraction-dialogue-and-intelligent-chatbots-report.pdf
│   └── code/
│       ├── .gitignore
│       ├── lab_07_named_entity_recognition.ipynb
│       ├── lab_08_coreference_resolution.ipynb
│       ├── lab_09_dialogue_act_tagging.ipynb
│       ├── lab_10_seq2seq_dialogue_model.ipynb
│       └── lab_11_llm_prompt_engineering.ipynb
└── neural-machine-translation-and-transformer-nlp/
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
