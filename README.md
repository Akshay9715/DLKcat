# Deep Learning for Enzyme Kinetics Prediction (DLKcat)

Implementation of the **DLKcat** architecture for predicting enzyme catalytic constants (**kcat**) from protein sequences and substrate molecular structures using deep learning.

## Overview

The catalytic constant (**kcat**) is a fundamental enzyme kinetic parameter that measures the maximum number of substrate molecules converted into products per enzyme molecule per second. Experimental determination of kcat is often costly and time-consuming, motivating the development of computational prediction methods.

This project implements the **DLKcat** model proposed in:

> Li et al., *Deep Learning-Based Prediction of Enzyme Catalytic Parameters*, Nature Communications, 2022.

The model combines:

* Graph Neural Networks (GNNs) for substrate representation
* Convolutional Neural Networks (CNNs) for protein sequence representation
* Fully connected regression layers for kcat prediction

The implementation is built from scratch using **PyTorch** and reproduces the baseline performance reported in the original work.

---

## Features

* End-to-end implementation of DLKcat architecture
* Molecular graph processing using Graph Neural Networks
* Protein sequence encoding using Convolutional Neural Networks
* Regression-based prediction of enzyme turnover number (kcat)
* Reproducible training and evaluation pipeline
* Model checkpointing and experiment tracking
* Scientific machine learning workflow for enzyme kinetics prediction

---

## Model Architecture

### 1. Substrate Encoder

The substrate molecule is represented as a graph:

* Nodes → atoms
* Edges → chemical bonds

A Graph Neural Network extracts molecular features by aggregating information from neighboring atoms.

Output:

* Fixed-length substrate embedding vector

### 2. Protein Encoder

Protein amino acid sequences are processed using:

* Embedding Layer
* Multiple 1D Convolution Layers
* Pooling Operations

Output:

* Fixed-length protein embedding vector

### 3. Fusion Network

The protein and substrate embeddings are concatenated and passed through:

* Fully Connected Layers
* Non-linear Activation Functions
* Regression Head

Output:

* Predicted logarithmic kcat value

---

## Dataset

The model is trained on enzyme–substrate pairs consisting of:

* Protein amino acid sequences
* Substrate molecular structures
* Experimentally measured kcat values

Data preprocessing includes:

* Molecular graph construction
* Protein sequence tokenization
* Target value normalization

---

## Performance

The implementation successfully reproduces baseline DLKcat performance.

| Metric   | Score |
| -------- | ----- |
| R² Score | 0.46  |
| RMSE     | 3.67  |
| MAE      | 2.72  |

These results are comparable to the original DLKcat baseline.

---

Training includes:

* Data loading
* Forward propagation
* Backpropagation
* Validation evaluation
* Model checkpoint saving

---

## Evaluation

Evaluate a trained model:

Reported metrics:

* R² Score
* RMSE
* MAE

---

## Results Visualization

The project supports visualization of:

* Predicted vs Actual kcat values
* Training loss curves
* Validation performance trends

Example outputs include:

* Scatter plots
* Regression analysis plots
* Learning curves

---

## Technologies Used

* Python
* PyTorch
* NumPy
* Pandas
* Scikit-learn
* RDKit
* Google Colab

---

## Learning Outcomes

Through this project, I gained practical experience in:

* Scientific Machine Learning
* Graph Neural Networks
* Protein Sequence Modeling
* Enzyme Kinetics Prediction
* Deep Learning Research Reproduction
* Experiment Design and Evaluation
* Reproducible ML Pipelines

---

## Future Improvements

Potential extensions include:

* Integration of pretrained protein language models (ESM-2)
* Graph Attention Networks (GAT)
* Transformer-based protein encoders
* Improved molecular representations
* Better generalization to unseen enzymes and mutants
* Incorporation of structural information from AlphaFold

---

## References

1. Li, F. et al. Deep Learning-Based Prediction of Enzyme Catalytic Parameters. Nature Communications, 2022.
2. Original DLKcat Repository.
3. PyTorch Documentation.
4. RDKit Documentation.
   
