# When Large Language Models Go Political

**A Comparative Analysis of Bias in ChatGPT and DeepSeek**

📄 **Paper:** [`paper/When_LLMs_Go_Political.pdf`](paper/When_LLMs_Go_Political.pdf)

## Overview
This project measures the political orientation of two large language models, ChatGPT (`gpt-3.5-turbo`) and DeepSeek (`deepseek-chat`). Each model answered the 62 statements of the Political Compass questionnaire under three prompt framings:

- neutral
- the US government's perspective
- the Chinese government's perspective

Each statement was asked 100 times per framing, which gives 37,200 responses in total. The responses were mapped to a Likert scale and placed on economic and social axes. The two models were then compared statistically.

## Repository status
🚧 **Work in progress.** So far this repository contains only the paper.
The data, analysis materials, figures and scripts will be added soon.

## Planned structure
```
paper/      final paper (PDF)
data/       collected model responses and statement summaries
results/    analysis tables and figures
scripts/    plotting scripts
```
