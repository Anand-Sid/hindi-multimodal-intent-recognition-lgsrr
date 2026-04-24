# ECFMIR-Lite Multimodal Intent Classification

## Overview
This project implements a simplified version of ECFMIR for intent classification using:
- Hinglish text (BERT embeddings)
- Video clips (ResNet features)

## Dataset
- 400 samples
- 9 intent classes

## Method
- Text embeddings: mBERT
- Video features: ResNet18 (frame averaging)
- Fusion: confidence-weighted multimodal fusion

## Results
- Validation Accuracy: ~40%
- Test Accuracy: ~40%

## How to Run
1. Open notebook in Colab
2. Mount Google Drive
3. Run all cells
