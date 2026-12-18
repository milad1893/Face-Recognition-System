

# Face Recognition System

A Python-based face recognition system using OpenCV, Haar Cascade, and LBPH.

## Project Overview

A real-time face recognition system developed using Python and OpenCV. The project uses Haar Cascade for face detection and Local Binary Patterns Histograms (LBPH) for face recognition.

This system allows users to register multiple individuals, automatically collect face images, train a recognition model, and identify registered and unknown faces through a webcam.

## Features

- Multi-person face registration
- Automatic collection of 300 face images per person
- Face detection using Haar Cascade Classifier
- Face recognition using LBPH
- Automatic model training
- Real-time face recognition through a webcam
- Unknown face detection
- Recognition statistics for registered individuals

## Technologies & Algorithms

- **Programming Language:** Python
- **Computer Vision Library:** OpenCV
- **Face Detection:** Haar Cascade Classifier
- **Face Recognition:** Local Binary Patterns Histograms (LBPH)
- **Data Processing:** NumPy
- **Data Storage:** JSON

## How It Works

1. Enter the number of people to register.
2. Enter each person's name.
3. Capture and store face images automatically.
4. Train the LBPH recognition model using the collected dataset.
5. Start real-time face recognition.
6. Identify registered individuals and detect unknown faces.

## Demo

![Face Recognition System Demo](face-recognition-demo.png)

## Project Structure

```text
Face-Recognition-System/
├── README.md
└── face-recognition-demo.png
```

