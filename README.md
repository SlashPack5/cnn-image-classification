Chest X-Ray CNN Classifier

This is a simple CNN model I built for classifying chest x-ray images into 2 classes.
It was more of a learning project for me to practice image classification and CNNs.

About the project:

- Dataset: Chest X-ray images (binary classification)

- Model: Basic CNN (Conv2D + MaxPooling + Dense)

- Trained for 15 epochs

- Achieved around 93%+ accuracy on validation

I also plotted accuracy curves and checked performance using classification report and confusion matrix.

Features:

- Image preprocessing with TensorFlow/Keras

- Custom CNN model (no transfer learning, but can be added later)

- Evaluation using accuracy, precision, recall, f1-score

- Visualization of training history

Possible upgrades:

- Try transfer learning (MobileNet, VGG16, ResNet etc.)

- Add data augmentation for better generalization

- Save the trained model and make predictions on new x-ray images

How to run:

Clone this repo

Install requirements

pip install -r requirements.txt


Run the training notebook/script

Notes

I made this mainly to practice CNNs. It’s not meant for medical use, just for learning.