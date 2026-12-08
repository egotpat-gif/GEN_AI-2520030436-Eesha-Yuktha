# Week 9 - BERT and GPT-2 Attention Visualization

## About
In this week, I created a program to view and compare how BERT and GPT-2 pay attention to words in a sentence.

The program loads both models, shows how they split the sentence into tokens, and displays their attention weights as heatmaps.

## What I Used
- Python
- PyTorch
- Hugging Face Transformers
- Matplotlib
- Seaborn
- BERT
- GPT-2

## Main Files
- `Week_9.ipynb` - Loads BERT and GPT-2, extracts their attention weights, and displays the heatmaps.

## How It Works
1. The program asks the user to enter a sentence.
2. It loads the BERT and GPT-2 models and their tokenizers.
3. It splits the sentence into tokens.
4. It extracts the attention weights from the selected layer and attention head.
5. It displays a heatmap for BERT and another for GPT-2.
6. It prints a few observations about how the models use attention.

## How to Run
Open `Week_9.ipynb` in Google Colab or Jupyter Notebook.

Run the installation cell:

```bash
pip install torch transformers matplotlib seaborn
```

Then run the remaining cells in order. Enter a sentence when the program asks for one.

## Result
The notebook displays two attention heatmaps: one for BERT and one for GPT-2. It also displays the tokens and attention tensor shapes.

## Note
BERT can attend to tokens on both sides, while GPT-2 uses previous tokens and the current token. The heatmaps show attention weights for the selected layer and head.
