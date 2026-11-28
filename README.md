# describe-to-find
AI-powered multilingual facial attribute retrieval system combining ResNet-50, Qwen LLM, and explainable computer vision.
Describe-to-Find

Multilingual Facial Attribute Recognition and Image Retrieval

Deep Learning & Computer Vision Research Project

Overview

Describe-to-Find is an AI-powered facial image retrieval system designed to search large image collections using natural language descriptions.

Instead of manually examining thousands of photographs, users can describe a person using facial characteristics, such as:

“Find a smiling man with glasses and a beard.”

The system translates the description into structured facial attributes, predicts those attributes for images using a convolutional neural network, and ranks the images according to their relevance to the query.

System Architecture

The proposed system integrates three main components:

1. Facial Attribute Recognition — ResNet-50

An ImageNet-pretrained ResNet-50 is adapted for multi-label classification using the CelebA dataset, containing 202,599 facial images and 40 annotated attributes.

The architecture produces 40 attribute logits, converted into probabilities using sigmoid activation. Binary cross-entropy and class-imbalance-aware training strategies are considered.

2. Multilingual Query Understanding — Qwen2.5

Qwen2.5-7B-Instruct transforms natural language descriptions into structured facial attribute constraints.

Supported query languages include English, Turkish, German, and French.

3. Image Retrieval

Predicted facial attribute probabilities are matched against the attributes extracted from user queries to rank and retrieve relevant images.

Fairness and Explainability

The project also investigates potential biases in facial attribute recognition.

* Dataset Bias Analysis: Attribute distributions, demographic differences, and attribute correlations.
* FairFace: Pretrained demographic classification for group-wise performance evaluation.
* Grad-CAM: Visual explanations of CNN predictions and analysis of potential shortcut learning.

Preliminary Research

Our initial work includes:

* Exploratory statistical analysis of CelebA’s 40 facial attributes.
* Examination of class imbalance and demographic attribute correlations.
* ResNet-50 architecture design and preliminary implementation checks.
* Evaluation of multilingual Qwen query parsing across 60 test queries.
* Literature review and methodology design for fairness and explainability.

The improved query-parsing prompt achieved 80% exact-match accuracy on the preliminary development set. Independent evaluation and full retrieval-system testing are planned for subsequent stages.

Technologies

Python · PyTorch · ResNet-50 · CNNs · Transfer Learning · Qwen2.5 · Ollama · NumPy · Pandas · Computer Vision · Multi-label Classification · Grad-CAM · FairFace

Research Documents

* Project Proposal
* Progress Report



Research and development in progress. This repository currently provides technical documentation and preliminary experimental findings. Source code, model weights, and image datasets are not included.
