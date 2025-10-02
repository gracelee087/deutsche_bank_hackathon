# 🧠 Deutsch Bank Techathon Oct 2025: User Sentiment Analysis for FinIntelliRep

## Project Overview

This project is a machine learning-based sentiment analysis and category classification system for analyzing user survey data about the **FinIntelliRep** tool. It leverages state-of-the-art NLP models to extract meaningful insights from user feedback.

## Key Features

### 1. Sentiment Analysis
- Uses **CardiffNLP Twitter-RoBERTa** model to analyze user reviews
- Classifies reviews into **Positive**, **Neutral**, and **Negative** sentiments
- Provides sentiment analysis results for 52 user reviews

### 2. Category Classification
- Employs **TinyLlama-1.1B-Chat** model to classify user feedback into meaningful categories
- Automatically categorizes user reviews for better organization
- Provides structured JSON output for easy processing

### 3. Data Visualization & Statistics
- Sentiment distribution charts (bar charts, pie charts)
- Category-wise review count visualization
- Stacked bar charts showing sentiment distribution per category
- Comprehensive statistical analysis and insights

## Tech Stack

- **Python 3.x**
- **Transformers** (Hugging Face)
- **PyTorch**
- **Pandas**
- **Matplotlib & Seaborn** (Data Visualization)
- **TinyLlama-1.1B-Chat-v1.0** (Category Classification)
- **CardiffNLP Twitter-RoBERTa** (Sentiment Analysis)

## Project Structure

```
deutsch_bank/
├── README.md                           # Project documentation
├── sentiment analysis project.ipynb    # Main analysis notebook
└── FinIntelliRep Survey Analysis.pdf  # Original survey data
```

## Analysis Results Summary

### Sentiment Analysis Results
- **Positive**: 57.7% (30 reviews)
- **Neutral**: 11.5% (6 reviews)  
- **Negative**: 30.8% (16 reviews)

### Key Insights
- Overall positive feedback dominates, but more than 30% negative reviews exist
- Focus on reliability and user experience improvements is recommended
- High positive evaluation for automation features and efficiency

## Installation & Setup

### 1. Install Required Libraries
```bash
pip install transformers torch pandas matplotlib seaborn
```

### 2. Run Jupyter Notebook
```bash
jupyter notebook "sentiment analysis project.ipynb"
```

### 3. GPU Usage (Recommended)
- Automatically uses GPU if CUDA-compatible GPU is available for faster model execution

## Models Used

### TinyLlama-1.1B-Chat-v1.0
- Lightweight conversational language model
- Used for category classification and text generation
- Memory-efficient with fast inference speed

### CardiffNLP Twitter-RoBERTa
- Sentiment analysis model trained on Twitter data
- Accurately classifies emotions in social media text
- Classifies into Positive, Neutral, and Negative sentiments

## Dataset

- **Total of 52 user reviews**
- Diverse feedback about FinIntelliRep tool usage experience
- Composed of user names and response content
- Includes authentic user experiences and testimonials

## Future Improvements

1. **Model Performance Enhancement**: Consider using larger language models
2. **Category Refinement**: More granular category classification
3. **Real-time Analysis**: Real-time analysis functionality for new reviews
4. **Dashboard Development**: Web-based analysis dashboard development

## License

This project is created for educational and research purposes.

## Contributing

Contributions to improve the project are welcome. Please participate through issue reports or pull requests.

---

**FinIntelliRep Survey Analysis** - AI-powered User Feedback Analysis Project
