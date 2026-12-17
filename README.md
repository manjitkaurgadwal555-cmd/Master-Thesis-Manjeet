# Master-Thesis-Manjeet

## Research Title

Real vs. Robot: A Computational Analysis and Systematic Review of Trust and Engagement in AI-Generated Marketing.

## Project Overview

This project compares human-written and AI-generated text using Python and Natural Language Processing (NLP) techniques.

## Dataset

The RAID dataset is used for the computational analysis.

Dataset link: https://dataset.raid-bench.xyz/train_none.csv

- Total documents: 360
- Human-written documents: 180
- AI-generated documents: 180
- Categories: Reviews, News and Recipes
- Random seed: 42

## Computational Methods

- Text cleaning and preprocessing
- TF-IDF and bigram analysis
- Readability analysis
- VADER sentiment analysis
- Bigram perplexity
- Burstiness analysis
- Truncated SVD and t-SNE
- Statistical hypothesis testing

## Installation

The analysis was conducted using Python and Google Colab. The recorded library versions are available in requirements.txt.

Install the required libraries:

`pip install -r requirements.txt`

Install the spaCy English language model:

`python -m spacy download en_core_web_sm`

Download the NLTK stopwords and vader_lexicon resources before running the analysis.

## How to Run

1. Download Master_Thesis_Manjeet.ipynb.
2. Open the notebook in Google Colab.
3. Install the required libraries and language resources.
4. Run all cells in order.
5. Review the statistical results and generated figures.

## Repository Contents

- Master_Thesis_Manjeet.ipynb – Python code and analysis
- requirements.txt – Software dependencies
- figure_1.png to figure_7.png – Analysis visualisations
- Statistical_Results.csv-Statistical test results,effect sizes and adjusted p-values

## Research Limitations

The RAID dataset is not specifically designed for marketing research. The computational analysis compares linguistic features and does not directly measure consumer trust or engagement.

## Acknowledgement

The computational pipeline was originally developed as part of a joint research project with Ankit. I executed the analysis in Google Colab for my individual dissertation.
