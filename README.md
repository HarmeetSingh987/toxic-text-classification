# AI-Based Toxic Text Classification and Harmful Language Detection

## About the Project

This project focuses on detecting and classifying toxic and harmful language in text using Natural Language Processing (NLP) and Machine Learning.

The objective is to identify harmful comments and classify them into different toxicity categories using TF-IDF-based text feature extraction.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF (Term Frequency-Inverse Document Frequency)
- Google Colab

## Toxicity Categories

The project focuses on six toxicity categories:

1. Toxic
2. Severe Toxic
3. Obscene
4. Threat
5. Insult
6. Identity Hate

## Project Workflow

1. Dataset Loading
2. Data Preprocessing
3. Text Cleaning
4. Text Feature Extraction using TF-IDF
5. Machine Learning Model Training
6. Model Evaluation
7. Toxicity Prediction

## Tools and Environment

- Python
- Google Colab
- Jupyter Notebook

## Future Scope

- Integration with a web application.
- Real-time toxic text detection.
- Extension to speech transcripts and public statements.
- Improved classification performance.

## Dataset Information

This project uses the Jigsaw Toxic Comment Classification dataset.

The training dataset is provided in CSV format (`train.csv`).

The dataset contains text comments and six toxicity labels:
- toxic
- severe_toxic
- obscene
- threat
- insult
- identity_hate

**Note:** The dataset is not included in this repository. Download it separately and upload `train.csv` when running the notebook in Google Colab.

## How to Run the Project

1. Clone or download this GitHub repository.
2. Open `CommentClassificationProject.ipynb` in Google Colab.
3. Upload the required `train.csv` dataset when prompted.
4. Install the required Python libraries.
5. Run the notebook cells sequentially.


