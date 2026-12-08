# Week 10 - BERT, GPT-2 and FLAN-T5 Comparison

## About
In this week, I compared three Transformer models: BERT, GPT-2, and FLAN-T5.

The notebook tests how the models handle different language tasks, such as filling in a missing word, continuing a sentence, and summarizing a paragraph.

## What I Used
- Python
- Hugging Face Transformers
- SentencePiece
- BERT
- GPT-2
- FLAN-T5

## Main Files
- `Week_10.ipynb` - Loads the three models and runs the comparison tasks.

## Models Used
- BERT - Encoder-only model.
- GPT-2 - Decoder-only model.
- FLAN-T5 - Encoder-decoder model.

## How It Works
1. The notebook loads BERT, GPT-2, and FLAN-T5.
2. It asks BERT to fill in a missing word.
3. It uses GPT-2 and FLAN-T5 to generate text for the same task.
4. It compares how the models continue a sentence.
5. It compares how the models handle a summarization task.
6. It displays the outputs for each model.

## How to Run
Open `Week_10.ipynb` in Google Colab or Jupyter Notebook.

Run the installation cell:

```bash
pip install transformers sentencepiece
```

Then run the remaining cells in order. The first run may need an internet connection to download the models.

## Result
The notebook displays the outputs of BERT, GPT-2, and FLAN-T5 for the three tasks: fill in the missing word, continue the sentence, and summarization.

## Note
The models have different designs and abilities. Standard BERT is not designed for open-ended text generation or text summarization, while GPT-2 and FLAN-T5 can generate text.
