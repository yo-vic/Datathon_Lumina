# CommentSense – Datathon Prototype

## 📌 Overview
CommentSense is an AI-powered system that measures the **quality and relevance of comments** at scale.  
It helps L'Oréal’s marketing & product teams understand engagement beyond likes/shares.

---

## ⚙️ Features
- Text cleaning (HTML, emojis, encoding fixes)
- Sentiment analysis (VADER baseline)
- Spam detection (heuristics)
- Category tagging (Skincare, Makeup, Fragrance, Haircare)
- Quality scoring (relevance + richness + sentiment + engagement)
- KPIs: Quality ratio, Spam ratio, Sentiment distribution, Category insights
- Optional interactive Streamlit dashboard

---

## 🚀 Quickstart

### 1. Install dependencies
```bash
pip install -r requirements.txt
python -m nltk.downloader vader_lexicon
