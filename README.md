# CODTECH Task 4 - Sentiment Analysis

**Company:** CODTECH IT SOLUTION  
**Name:** DEVENDRA KAGE  
**Intern ID:** CTIS9127  
**Domain:** DATA ANALYSIS  
**Duration:** 4 weeks  
**Mentor:** NEELA SANTOSH  

## Output

The output screenshots for this project are stored in the following locations:

1. `outputs/textblob_predictions.png`
2. `outputs/sentiment_visualizations.png`
3. `outputs/wordclouds.png`
4. `outputs/key_insights.png`

### TextBlob Predictions

![TextBlob Predictions](outputs/textblob_predictions.png)

### Sentiment Visualizations

![Sentiment Visualizations](outputs/sentiment_visualizations.png)

### Word Clouds by Sentiment Class

![Word Clouds by Sentiment Class](outputs/wordclouds.png)

### Key Insights

![Key Insights](outputs/key_insights.png)

## Task Description

This project is developed as Task 4 of the CODTECH IT SOLUTION Data Analysis internship. The objective of the task is to perform sentiment analysis on a small but structured text review dataset and classify each review into one of three sentiment categories: positive, negative, or neutral. Sentiment analysis is an important natural language processing technique used to understand opinions, emotions, and attitudes expressed in written text. In business and product environments, this type of analysis helps organizations study customer feedback, social media comments, product reviews, survey responses, and service complaints in a more systematic way.

The notebook included in this repository, `CodTech_Task4_Sentiment_Analysis.ipynb`, demonstrates a complete sentiment analysis workflow using Python. The dataset contains 45 text samples representing product reviews or social media style comments. These samples are balanced across three classes so that the analysis can compare positive, negative, and neutral language patterns fairly. The workflow begins with preparing the dataset and inspecting the review text along with its assigned sentiment label. After this, different sentiment analysis approaches are applied to compare how rule-based, lexicon-based, and machine learning methods perform on the same task.

The first method used in the project is VADER sentiment analysis. VADER is a rule-based sentiment model that is especially useful for social media text because it can understand punctuation, capitalization, intensity, and common informal language patterns. It produces a compound score that helps determine whether a text is positive, negative, or neutral. In this project, VADER achieved an accuracy of 75.56 percent. The second method is TextBlob, a lexicon-based approach that calculates polarity and subjectivity. Polarity indicates whether the text is negative, neutral, or positive, while subjectivity shows how opinionated or factual the text is. TextBlob performed strongly in this experiment and achieved an accuracy of 80.00 percent.

The third approach uses a machine learning model based on Logistic Regression. The text data is converted into numerical features using TF-IDF vectorization with one-word and two-word n-grams. This allows the model to learn important words and short phrases that are connected with each sentiment class. The dataset is split into training and testing parts using a 70 percent training and 30 percent testing strategy, while keeping the class distribution stratified. Logistic Regression achieved 42.86 percent accuracy in this project. Since the dataset is very small, the machine learning model has limited training examples and therefore does not generalize as well as the lexicon-based models. With a larger dataset, the Logistic Regression model could likely improve because it would have more examples from which to learn sentiment patterns.

Several visualizations are created to make the analysis easier to understand. The class distribution chart confirms that the dataset is balanced across positive, negative, and neutral reviews. The VADER compound score distribution shows how sentiment scores differ across categories. The TextBlob polarity versus subjectivity scatter plot helps visualize how emotional direction and opinion strength relate to each other. A confusion matrix is included to inspect the classification behavior of the Logistic Regression model. The model accuracy comparison chart provides a direct view of how VADER, TextBlob, and Logistic Regression performed against each other. A word count by sentiment chart is also included to compare text length patterns across classes.

The project also includes word clouds for each sentiment class. These word clouds make it easy to identify the most frequent and meaningful words in positive, negative, and neutral text. Positive reviews contain words such as love, great, quality, purchase, and experience, which show satisfaction and approval. Negative reviews include words such as terrible, waste, money, broken, worst, and disappointed, which clearly indicate dissatisfaction. Neutral reviews use more factual and moderate words such as arrived, product, okay, average, works, acceptable, and expected. These patterns show how different sentiment classes use different vocabulary and tone.

Overall, this task demonstrates the practical use of natural language processing for sentiment classification. It compares multiple techniques, evaluates their accuracy, and presents the results through clear visual outputs. The analysis shows that TextBlob gave the highest accuracy for this dataset, while VADER also performed well because of its ability to handle emotional and informal text. The machine learning model provides a useful foundation for future improvement, especially if more labeled review data is added. This project helped build understanding of text preprocessing, feature extraction, sentiment scoring, classification, model evaluation, and visual storytelling in data analysis.

## Repository Files

- `CodTech_Task4_Sentiment_Analysis.ipynb` - Main Jupyter notebook for sentiment analysis.
- `outputs/` - Folder containing all output screenshots used in this README.
