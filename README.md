# Markov Text Studio – Markov Chain Text Generation

A Python-based text generation project that uses **Markov Chains** to generate new text by learning patterns and word sequences from a sample dataset.

## Project Overview

This project demonstrates how Markov Chains can generate text by predicting the next word or character based on previously observed sequences.

It includes three generation approaches:
- **Word-Level Model:** Predicts the next word using the current word.
- **Two-Word Model:** Predicts the next word using the previous two words.
- **Character-Level Model:** Predicts the next character using the current character.

## Interactive Application – Markov Text Studio
![Markov Text Studio](markov_text_studio.png)

The project also includes an interactive Gradio application where users can:
- Enter their own starting text.
- Choose between three Markov generation models.
- Adjust the generated text length.
- Generate text interactively.
- Explore next-word transition probabilities.

## Technologies Used

- Python
- Google Colab
- Gradio
- Regular Expressions
- Random Module
- Collections Module

## Project Files

| File | Description |
|---|---|
| `PRODIGY_GA_03_Markov_Text_Generation.ipynb` | Complete implementation and interactive application |
| `technology_dataset.txt` | Text dataset used for training |
| `generated_samples.txt` | Sample outputs from the models |
| `requirements.txt` | Required external Python library |

## Installation

Install the required dependency:

```bash
pip install -r requirements.txt
```

Run the notebook in Google Colab to execute the models and launch the interactive application.

## Learning Outcomes

- Understanding Markov Chains and transition probabilities.
- Building word-level and character-level language models.
- Generating text using statistical prediction.
- Exploring how previous sequences influence generated text.

## Internship

**Organization:** Prodigy Infotech  
**Track:** Generative AI  
**Task:** GA-03 – Markov Chain Text Generation

---

*Developed as part of the Prodigy Infotech Generative AI Internship.*
