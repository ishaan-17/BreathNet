<h1 align="center">Welcome to BreathNet 👋</h1>
<p>
</p>

> Built in collaboration with my teammates Seongjun and Vishnu. Re-uploaded code to my profile for visibility.
This repository contains a deep learning model for classifying respiratory diseases (Asthma, Bronchiectasis, COPD) based on Volatile Organic Compound (VOC) profiles. The model is built with TensorFlow/Keras and is trained on a combination of real and synthetically generated data.


## File & Directory Descriptions

*   `main.py`: The main script for building, training, and saving the classification model.
*   `combine_synthetic_and_real.py`: A utility script to merge real and synthetically generated datasets.
*   `history.py`: A script to visualize the training loss of a saved model.
*   `utils.py`: Contains a helper function for automatic model versioning.
*   `requirements.txt`: A list of Python libraries required for the project.
*   `Dockerfile`: Defines the Docker container for running the training script.
*   `model_weights/`: Stores trained model weights (`.keras` files).
*   `model_info/`: Contains text files with model architecture summaries and hyperparameters.
*   `model_performance/`: Stores serialized training history (`.pkl` files) and loss plots (`.png` files).
