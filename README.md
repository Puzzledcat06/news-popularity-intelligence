📰 News Popularity Intelligence System (Transformer-Based)
📌 Overview

Digital news platforms must decide which articles to highlight or promote at publish time, when real popularity signals (clicks, shares, impressions) are unavailable. This project builds a Transformer-based News Popularity Intelligence System that estimates the popularity potential of news articles using only textual content (title + description). The system supports editorial prioritization under cold-start conditions using representation learning and weak supervision.

🎯 Problem Statement

At the time of publishing, news platforms face a cold-start problem:
How can we predict the popularity potential of an article using only its content?

Since true popularity labels are unavailable, popularity is treated as a latent variable inferred indirectly from content-based proxy signals such as urgency, emotional intensity, readability, and length.

🧠 Solution Approach

Core Idea:
Leverage pretrained Transformer models to learn deep semantic representations of news articles and estimate popularity potential using weakly supervised proxy signals.

Pipeline:

Input: News title + description

Representation Learning: DistilBERT encoder → CLS embeddings

Popularity Scoring: Lightweight PyTorch regression head

Explainability: Proxy-driven interpretation (urgency, emotion, readability, length)

Ranking: Compare and rank multiple articles by predicted popularity score

🏗️ System Architecture

Text Encoder: DistilBERT (Hugging Face Transformers)

Representation: CLS token embedding (768-dim)

Scoring Head: Lightweight feedforward neural network (PyTorch)

Explainability:

Urgency keyword hits

Sentiment intensity (VADER)

Readability (Flesch Reading Ease)

Length normalization

Frontend: Streamlit web application

🧪 Dataset

Source: Open news dataset (unlabeled)

Columns Used:

Title

Description

Nature:

Large-scale editorial text

Multi-source

Fully unlabeled (no popularity metrics)

📊 Evaluation Strategy (Without Labels)

Since no ground-truth popularity labels are available:

Qualitative case studies

Ranking consistency checks

Comparative examples across different news articles

Human-interpretable explanations

Note: The system estimates popularity potential, not actual user engagement.

🖥️ Application (Streamlit)

The Streamlit app provides:

🏠 Home

Problem overview

Cold-start challenge

High-level system architecture

📰 News Intelligence

Input: Title + Description

Output:

Popularity score (proxy)

Article ranking (multi-article comparison)

Explanatory highlights

🧠 Model Reasoning

Explanation of scoring logic

Why certain articles rank higher

Evaluation methodology without labels

🚀 How to Run
1️⃣ Create virtual environment
python -m venv .venv
.venv\Scripts\activate   # Windows

2️⃣ Install dependencies
pip install -r requirements.txt

3️⃣ Run the app
streamlit run app.py

🔐 (Optional) Live News Integration

The app optionally supports live news ranking using NewsAPI.

To enable:

Create .streamlit/secrets.toml

Add:

NEWS_API_KEY = "your_api_key_here"


This feature is optional and not required for core functionality.

⚠️ Limitations

Popularity is inferred using proxy signals, not real user engagement

No online learning from actual clicks or impressions

Domain shift possible if deployed on different news sources

🔮 Future Improvements

Fine-tuning the Transformer with pairwise ranking loss

Incorporating temporal signals (recency, breaking-news detection)

Online learning using real engagement data

Multi-lingual news support

🧰 Tech Stack

Python

PyTorch

Hugging Face Transformers

Streamlit

NLTK (VADER)

TextStat