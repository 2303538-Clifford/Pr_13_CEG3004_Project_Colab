# Pr_13_CEG3004_Project_Colab
Pr_13_CEG3004_Project_Colab
Environmental Sound Classification Project

This project implements an environmental sound classification system using Digital Signal Processing (DSP) techniques combined with machine learning. The goal is to classify short environmental audio recordings into their corresponding sound categories.

Each audio clip is processed to extract acoustic features that represent important characteristics of the signal. These features are then used to train a machine learning model capable of predicting the correct sound class.

The system is designed to perform well not only on clean audio signals but also under distorted conditions such as noisy recordings or limited frequency bandwidth.


Dataset

The dataset used in this project is derived from the ESC-50 environmental sound dataset.

Dataset characteristics:
-2000 labeled audio clips
-50 environmental sound classes
-40 clips per class
-Each clip is 5 seconds long
-Audio format: mono waveform

The dataset is separated into two parts:

Training dataset
-Used to train and validate the machine learning model.

Submission dataset
-Used to evaluate the model performance.
-Includes clean, noisy, and band-limited versions of the audio clips.



Feature Extraction

Digital Signal Processing methods are applied to extract useful information from each audio waveform.

The following acoustic features are extracted:

-MFCC (Mel Frequency Cepstral Coefficients)
  -Captures the spectral characteristics of the sound signal.

-Spectral Centroid
  -Represents the center of mass of the frequency spectrum.

-Zero Crossing Rate (ZCR)
  -Measures how frequently the signal waveform changes sign.

Statistical summaries such as mean and standard deviation are computed from these features to produce a fixed-length feature vector for each audio clip.


Data Preprocessing

Before extracting features, several preprocessing steps are applied to the audio signals to improve consistency and model performance.

Preprocessing steps include:
-Audio normalization
-Trimming of silence segments
-Fixed length waveform handling
-Optional training-time augmentation

Training-time augmentation may include:
-Additive noise
-Random gain adjustment
-Frequency emphasis filtering

These steps help improve model robustness against distorted audio signals.

Machine Learning Model
The classification model is implemented using a Random Forest classifier within a Scikit-learn pipeline.

Pipeline components:
1)StandardScaler
-Standardizes the feature values.

2)RandomForestClassifier
-Used to classify audio clips into sound categories.

Key hyperparameters used in the model:
-Number of trees: 400
-Maximum tree depth: 20
-Class weights: balanced

This model was chosen because it performs well with structured feature data extracted from audio signals.

Reproducible Instructions
1)To reproduce the results of this project, follow the steps below.
2)Open the notebook in Google Colab.
3)Upload or extract the dataset into the correct directory:
4)Run all notebook cells sequentially.
    -The notebook will automatically perform the following steps:
    -Load the dataset
    -Preprocess audio signals
    -Extract DSP features
    -Train the classification model
    -Evaluate validation performance
    -Generate predictions for the submission dataset
5)The trained model and prediction file will be saved automatically.


Conclusion

This project demonstrates how Digital Signal Processing techniques can be combined with machine learning to perform environmental sound classification. By extracting meaningful audio features and training a robust classifier, the system can successfully identify sound categories from short audio clips under different signal conditions.
