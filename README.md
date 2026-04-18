# FYP-Fake-Currency-Detection
# Fake Currency Detection System

## Project Overview

This project is a mobile based system that detects whether a currency note is real or fake using image processing and machine learning. The user captures an image of a note, and the system analyzes it to give a result along with highlighted suspicious regions.

## Objective

* Detect fake currency notes using AI models
* Provide real time results through a mobile application
* Highlight security features or regions that indicate a fake note

## Features

* Capture note image using camera
* Automatic note detection and cropping
* Background removal for better accuracy
* Image classification using trained model
* Result output: Real or Fake
* Highlight suspicious regions
* Store scan history (optional)

## Tech Stack

Frontend:

* Flutter (Dart)

Backend / ML:

* Python
* TensorFlow / PyTorch
* OpenCV

Libraries:

* rembg (background removal)
* NumPy, Pillow

## System Workflow

1. User opens the app
2. Camera opens automatically
3. User captures note image
4. Image is preprocessed (crop + background removal)
5. Model analyzes the image
6. Result is displayed with explanation

## Project Structure

* dataset/ → images of currency notes
* model/ → trained ML models
* scripts/ → preprocessing and training scripts
* app/ → Flutter mobile application
* docs/ → documentation and reports

## Installation and Setup

### Python Setup

* Install Python 3.10 or above
* Install dependencies:
  pip install opencv-python numpy pillow rembg tensorflow

### Flutter Setup

* Install Flutter SDK
* Run:
  flutter pub get
  flutter run

## Usage

* Launch the mobile app
* Capture a currency note
* Wait for processing
* View result on screen

## Team Members

* M Waleed Bin Naeem
* Abdul Manan Kaleem
* M Usman

## Supervisor

* Mr.Junaid Khan

## Future Improvements

* Improve model accuracy with larger dataset
* Add support for multiple currencies
* Real time video detection
* Cloud based model integration

## License

This project is for educational purposes only.
