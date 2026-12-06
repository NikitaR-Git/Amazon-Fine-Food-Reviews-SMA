# Amazon Fine Food Reviews – Social Media Analytics

## Project Overview

This project applies Natural Language Processing (NLP), machine learning and topic modelling techniques to analyse Amazon Fine Food Reviews and extract actionable customer and marketing insights.

## Author

**Nikita Rohilla**

MBA 2025–27 | Indian Institute of Management Jammu

Course: Social Media Analytics

## Project Objectives

- Understand customer preferences and review patterns.
- Identify frequently discussed products, attributes and entities.
- Classify customer reviews into positive, negative and neutral sentiments.
- Compare lexicon-based and machine learning-based sentiment analysis.
- Discover hidden customer discussion themes using topic modelling.
- Generate actionable marketing and business recommendations.

## Dataset

- **Source:** Kaggle – Amazon Fine Food Reviews
- **Original dataset:** 568,454 reviews
- **Initial sample:** 5,000 randomly selected reviews
- **Sampling method:** Random sampling with random state 42
- **Dataset link:** https://www.kaggle.com/datasets/snap/Amazon-fine-food-reviews

## Project Methodology

### 1. Exploratory Data Analysis
- Missing value and duplicate analysis
- Customer rating distribution
- Review length analysis
- Product and customer analysis

### 2. Text Preprocessing
- HTML and URL removal
- Contraction expansion
- Lowercase conversion
- Special character removal
- Tokenisation
- Stopword removal
- Stemming
- Lemmatisation

### 3. Natural Language Processing
- Named Entity Recognition using spaCy
- Part-of-Speech tagging
- Word frequency analysis
- Word cloud visualisation

### 4. Sentiment Analysis
- Lexicon-based sentiment analysis using VADER
- TF-IDF feature extraction
- Logistic Regression classification
- Confusion matrix
- Accuracy, precision, recall and F1-score
- Sentiment model comparison

### 5. Topic Modelling
- LDA using Little MALLET Wrapper
- LDA using Tomotopy
- Topic distribution analysis
- C_V coherence score evaluation
- Topic model comparison
- Optimal topic selection among tested configurations

### 6. Business Analytics
- Topic-wise sentiment analysis
- Customer satisfaction and dissatisfaction
- Identification of potential customer pain points
- Marketing recommendations

## Tools and Libraries

Python, Google Colab, Pandas, NumPy, Matplotlib, Seaborn, NLTK, spaCy, Scikit-learn, Gensim, Little MALLET Wrapper, Tomotopy and WordCloud.

## Business Applications

- Product development
- Customer experience management
- Marketing communication
- Brand monitoring
- Customer relationship management
- Automated customer feedback analysis

## How to Run the Project

1. Download the Jupyter notebook.
2. Open the notebook in Google Colab.
3. Download the original dataset from Kaggle.
4. Upload Reviews.csv to the Colab environment.
5. Execute the notebook sequentially.
6. Review the analytical outputs and visualisations.

## Limitations

The study uses a sampled historical dataset, rating-based proxy sentiment labels and manually interpreted topics. Overall review sentiment may not accurately represent sentiment towards individual product attributes.

## Conclusion

The project demonstrates how unstructured customer reviews can be transformed into actionable marketing intelligence through NLP, sentiment analysis and topic modelling.

The findings can support customer-centric marketing strategies, product improvements and strategic business decision-making.

## Academic Disclaimer

This project has been developed for academic purposes as part of the Social Media Analytics course at IIM Jammu.
