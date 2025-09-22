# Facial-Expression-Recognition-Using-Pytorch
Facial Expression Recognition Project
This project focuses on building a deep learning model for facial expression recognition using the Facial Expression Recognition Dataset.

Dataset
The dataset used in this project is available on Kaggle: https://www.kaggle.com/jonathanoheix/face-expression-recognition-dataset

Project Structure
The notebook is structured as follows:

Setup: Installation of necessary libraries and cloning the dataset.
Imports: Importing required Python libraries.
Configurations: Setting up parameters like image paths, learning rate, batch size, and epochs.
Load Dataset: Loading the dataset using ImageFolder and defining transformations for data augmentation.
Load Dataset into Batches: Creating data loaders for training and validation sets.
Create Model: Defining the model architecture using a pre-trained EfficientNet-b0.
Create Train and Eval Function: Implementing functions for training and evaluating the model, including accuracy calculation.
Create Training Loop: Running the training process for a specified number of epochs and saving the best model weights.
Inference: Loading the saved weights and visualizing the model's predictions on a sample image.
Dependencies
The project requires the following libraries:

numpy
matplotlib
torch
torchvision
timm
albumentations
opencv-contrib-python
tqdm
These can be installed using pip as shown in the notebook.

How to Run
Clone the dataset repository as shown in the notebook.
Install the required libraries.
Run the code cells sequentially in the provided Jupyter notebook.
The trained model weights will be saved as best-weights.pt.
The inference section demonstrates how to load these weights and test the model.
Model Details
The model uses a pre-trained efficientnet_b0 from the timm library. The final layer is modified to classify into 7 facial expression categories: angry, disgust, fear, happy, neutral, sad, and surprise.

Results
The training loop saves the best model based on validation loss. The inference section demonstrates how to visualize the predicted class probabilities for a given image.

Future Work
Experiment with different pre-trained models.
Implement more advanced data augmentation techniques.
Explore different optimization strategies and learning rate schedules.
Evaluate the model on external datasets.
