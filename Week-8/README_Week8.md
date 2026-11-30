# Week 8 - Scaled Dot-Product Attention and Multi-Head Attention

## About
In this week, I created a Python program to understand how attention works in a Transformer model.

The program implements Scaled Dot-Product Attention and Multi-Head Attention using PyTorch. It displays the attention weights and output shapes.

## What I Used
- Python
- PyTorch
- VS Code
- math

## Main Files
- `main.py` - Implements Scaled Dot-Product Attention and Multi-Head Attention, runs sample inputs, and displays the results.
- `requirements.txt` - Lists the Python package needed for the project.

## How It Works
1. The program creates Query, Key, and Value tensors.
2. It calculates the attention scores using Query and Key.
3. It scales the scores and converts them into attention weights.
4. It uses the attention weights with the Value tensor to get the output.
5. It creates a Multi-Head Attention class using PyTorch.
6. It splits the input into multiple attention heads and combines their outputs.
7. It displays the attention weights, output values, and tensor shapes.

## How to Run
Install the required package:

```bash
pip install -r requirements.txt
```

Run the program:

```bash
python main.py
```

## Result
The program displays the Scaled Dot-Product Attention weights and output. It also displays the Multi-Head Attention weights, output, and tensor shapes.

## Note
The program uses randomly generated tensors as sample inputs. Therefore, the numerical output may be different each time you run it.
