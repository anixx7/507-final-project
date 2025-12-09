# STATS 507 Final Project: Sentiment vs Emotion Classification

## Project Overview
This project compares DistilBERT models on two NLP tasks:
- **Sentiment Analysis**: 3-class (negative, neutral, positive)
- **Emotion Classification**: 4-class (anger, joy, sadness, optimism)

**Key Finding**: Emotion model (79.0% accuracy) outperforms sentiment model (66.0% accuracy).

## Files in this Repository
- `README.md` - This file
- `requirements.txt` - Python dependencies
- `results_summary.json` - Experimental results  
- `sentiment_emotion_analysis.ipynb` - Complete Jupyter notebook
- `data_distribution.png` - Dataset distribution figure
- `model_comparison_results.png` - Results comparison figure (6 subplots)
- `STATS507_Final_Report.pdf` - Final report (IEEE format,4 pages)

## How to Run
**Note**: All files are in the root directory for easy access.

1. Install dependencies: `pip install -r requirements.txt`
2. Open `sentiment_emotion_analysis.ipynb` in Jupyter
3. Run all cells

## Results Summary
- Sentiment Accuracy: 0.6600
- Emotion Accuracy: 0.7900  
- Performance Difference: -0.1300
- Training Time: ~18 minutes

## Author
Anita Xu | University of Michigan | STATS 507 Fall 2025
