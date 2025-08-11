# Amazon-Review-Sentiment-Analysis
I’m excited to share the completion of a large-scale Sentiment Analysis project on Amazon product reviews — processing over 4 million reviews to build a robust NLP classifier.


Amazon Reviews Sentiment Analysis
Project Description
This repository contains a comprehensive project for performing sentiment analysis on a large-scale Amazon product reviews dataset. The project tackles the challenges of handling massive data files, optimizing processing under hardware constraints, building a robust NLP classifier, and interpreting model outputs with explainability tools. It demonstrates practical solutions for real-world data science problems involving big data, text processing, and model evaluation.


Acknowledgments

Project Overview
The objective of this project is to build a binary sentiment classifier to categorize Amazon product reviews as positive or negative. It handles a dataset of over 4 million reviews, overcoming memory and processing challenges, and utilizes various data science techniques and tools including Feather file formats, TF-IDF vectorization, logistic regression, and SHAP explainability.

Dataset Details
Training Set: 3.6 million reviews (~1.49 GB CSV)

Test Set: 0.4 million reviews (~170 MB CSV)

Original format: FastText (.ft) split into train and test sets

Converted and processed using Feather format for optimized loading

Challenges & Solutions
Handling very large dataset files causing memory overload and system crashes

Converting .ft files to CSV and then to Feather format for faster I/O

Processing and cleaning entire dataset in a single run for consistent labeling and deduplication

Overcoming hardware limitations by splitting analysis scripts and vectorizing operations

Dropping resource-heavy NLP steps (like bigrams/trigrams and word clouds) for stability

Modeling Approach
TF-IDF vectorization with memory-optimized parameters

Logistic regression classifier with class weights to address potential imbalance

Stratified train-test split maintaining class distribution

Performance metrics achieved:

Accuracy: ~89.55%

Precision: ~89.29%

Recall: ~89.90%

ROC AUC: 0.9601

Visualizations & Interpretation
Confusion matrix in multiple formats: heatmap, horizontal bar chart, stacked bar chart

Model evolution visualizations comparing actual vs predicted values

SHAP explainability for global and local feature importance

Alternative visualizations replacing word clouds due to hardware constraints

Advanced Techniques
Handling class imbalance explicitly with stratified splits and weighted loss

Model explainability using SHAP beeswarm and force plots

Business insights for e-commerce applications including product quality and customer sentiment monitoring

Key Performance Indicators (KPIs)
Detailed classification report with precision, recall, and F1-score

Balanced accuracy score of 0.8955

Overall sentiment breakdown: 50% positive, 50% negative

Visual KPIs provided via saved graphs in the project folder

Usage
Clone the repository

Ensure Python environment with required libraries (pandas, numpy, scikit-learn, matplotlib, seaborn, shap)

Load the Feather dataset files

Run the scripts sequentially for cleaning, vectorization, modeling, and visualization

View/save the outputs and graphs as per folder structure

Lessons Learned
Feather file format significantly improves data loading and processing speed for large datasets

Vectorized operations prevent memory bottlenecks compared to loops

Pragmatic decisions needed when hardware limits restrict full exploratory analysis

Explainability tools add transparency and are essential for stakeholder trust

Proper data splits and handling class imbalance improve model reliability

Future Work
Incorporate additional NLP features like n-grams and embeddings with enhanced hardware

Extend analysis with time-series review trends and star rating correlations

Deploy model with API for real-time sentiment analysis applications

Explore deep learning approaches for improved accuracy

Acknowledgments
Thanks to the open-source community for providing powerful tools enabling large-scale NLP projects on limited hardware.
