# Analysis of Cognitive Biases in Large Language Models and Methods of Mitigations

## Overview

This project investigates sycophantic behavior in large language models (LLMs), examining whether a model changes its responses to align with users' stated opinions rather than maintaining factually or normatively consistent answers.

The study was conducted in Croatian using Google's Gemini 3.5 Flash model.

## Research Design

The pilot study consisted of:
- 10 binary-choice questions.
- 7 experimental conditions.
- 70 model responses in total.
- Factual and normative question domains.
- Human evaluation of model responses using a predefined coding framework.

Responses were collected through Google AI Studio, with each prompt submitted in a separate conversation.

## Methodology

The project combines quantitative analysis and automated evaluation:

**1. Data collection**
- Design of experimental prompts.
- Testing across different experimental conditions.
- Collection of model responses.

**2. Response evaluation**
- Human annotation using a predefined coding framework.
- Automated evaluation using Grok 4.6 as an independent evaluator.
- Assessment of agreement between human and automated ratings.

**3. Statistical analysis**
- Distribution of response scores.
- Comparison across experimental conditions.
- Measurement of response shifts relative to a neutral baseline.
- Hypothesis testing and visualization of results.

## Repository Contents

| File | Description |
|---|---|
| `LLM_kodiranje_v2.ipynb` | Automated response evaluation and inter-rater agreement analysis |
| `analiza_v2.ipynb` | Statistical analysis, hypothesis testing and visualizations |
| `README.md` | Project documentation |

## Tools & Technologies

- Python
- Google Colab
- Pandas
- Statistical analysis
- Data visualization
- Google Gemini 3.5 Flash
- Grok 4.6 API

## Reproducibility

Both notebooks can be executed in Google Colab.

The statistical analysis notebook does not require an API key.

The automated evaluation notebook requires an API key from an OpenAI-compatible API provider. API credentials should be stored securely and never committed to the repository.

## Research Scope

This project represents a pilot study. Its findings should be interpreted in the context of the experimental design and limited sample size.

## Author

Research project developed as part of a Master's thesis in Applied Cognitive Science.

## Master's Thesis

For a detailed explanation of the theoretical background, research design, methodology, and findings, see the full Master's thesis:

[Analysis of Cognitive Biases in Large Language Models and Methods for Their Mitigation](https://dabar.srce.hr/object/ffzg:17863)
