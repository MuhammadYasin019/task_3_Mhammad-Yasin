# Tech Stack Recommender 🤖

An AI-driven career guidance system that uses **Content-Based Filtering** to match user skills with optimal job roles.

## 🚀 Project Overview
This project shifts from passive data classification to **Active Prediction**. By mapping user preferences to item attributes, the engine identifies professional paths with absolute precision.

## 🛠️ The AI Pipeline
The system follows a strict 4-step assembly line to ensure accurate matching:
1. **Ingestion**: Captures a minimum of 3 user skills to provide sufficient data density.
2. **Scoring**: Applies **TF-IDF Weighting** to penalize generic terms and reward specific technical skills.
3. **Sorting**: Organizes matches based on **Cosine Similarity** (angular alignment).
4. **Filtering**: Generates a "Top-N" list to prevent information overload.

## 📊 Technical Stack
- **Language**: Python
- **Environment**: Jupyter Notebook
- **Libraries**: Pandas, Scikit-Learn (TfidfVectorizer, cosine_similarity)
- **Math**: Similarity mathematics invariant to vector magnitude.

## 📈 Results
The engine successfully maps qualitative intent to objective, ranked mathematical output, connecting users to roles like "Vibe Coder" or "AI Engineer" based on skill alignment.

---
*Developed as part of the DecodeLabs Industrial Training Kit (Batch 2026).*
