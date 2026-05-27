This model is a fine-tuned version of distilbert-base-cased for Goodreads book review genre classification. The model was trained using the Hugging Face Transformers library on the UCSD Goodreads dataset as part of an MLOps assignment.

The objective of the project was to build a complete MLOps workflow including:

fine-tuning a Hugging Face model
experiment tracking using Weights & Biases (W&B)
training on Kaggle GPU
deployment to Hugging Face Hub
Model Details
Base Model: distilbert-base-cased
Task: Text Classification
Number of Labels: 8
Framework: Hugging Face Transformers
Training Platform: Kaggle GPU
Experiment Tracking: Weights & Biases (W&B)
Labels
The model predicts the following genres:

children
comics_graphic
fantasy_paranormal
history_biography
mystery_thriller_crime
poetry
romance
young_adult
Training Details
Dataset
UCSD Goodreads Reviews Dataset

Training Hyperparameters
Epochs: 5
Batch Size: 16
Learning Rate: 3e-5
Max Sequence Length: 512
Evaluation Metrics
Replace these values with your actual results:

Metric	Score
Accuracy	0.58437
F1 Score	0.58258
Eval Loss	1.17489
Usage
from transformers import pipeline

classifier = pipeline(
    "text-classification",
    model="YOUR_USERNAME/distilbert-goodreads-genres"
)

result = classifier("This book was amazing and full of adventure.")
print(result)

Project Links
GitHub Repository: https://github.com/g25ait2141-pixel/mlops-assignment2
Kaggle Notebook: ttps://www.kaggle.com/code/nallasairevanth/ml-ops-assig-2
Weights & Biases Dashboard: https://wandb.ai/nallasai664-5979/mlops-assignment2/workspace?
nw=nwusernallasai664
Hugging Face Model: https://huggingface.co/sai5979/distilbert-goodreads-genres

Author
Name: Nalla Sai Revanth
Course: MLOps | PGD AI Program | IIT Jodhpur