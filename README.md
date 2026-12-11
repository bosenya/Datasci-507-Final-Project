# Context-Aware LLM Evaluation with Bradley–Terry Models

DATASCI 507 Final Project | Fall 2026
University of Michigan | Bosen Yang

## Overview

This project extends the Bradley–Terry model using logistic
regression, task characteristics, response lengths, Transformer
embeddings, and neural networks to model human preferences over LLMs.

## Implementation

Run the three Jupyter notebooks in order:

1. `01_Data_Processing.ipynb` — Data preprocessing and feature engineering.
2. `02_BTL_Logistic_Regression.ipynb` — Statistical models (M0–M2).
3. `03_Transformer_and_Neural_BTL.ipynb` — Transformer and neural models (M3–M4).

Install dependencies using `pip install -r requirements.txt`.

## Dataset and Results

- Dataset: [Arena Human Preference 140K](https://huggingface.co/datasets/lmarena-ai/arena-human-preference-140k)
- Experimental figures and tables are available in `results/`.

## AI Disclosure

ChatGPT assisted with code development, debugging, methodological
discussions, and report writing. The research design and experiments
were led by the author.
