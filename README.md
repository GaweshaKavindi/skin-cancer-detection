# Skin Cancer Detection System

SLIIT | Machine Learning (IT2011) | 2025

## Overview

This academic group project explored the use of image classification to support preliminary skin lesion screening and prioritisation for medical review. The proposed system would assist healthcare professionals rather than replace clinical judgement.

## Dataset

The project dataset contains 1,168 skin lesion images with ISIC identifiers: 584 benign and 584 malignant. Raw images and associated patient metadata are not included in this repository.

## My contribution

My assigned area was missing data handling and file consistency. The notebook checks image counts, missing label information and whether referenced image files exist.

- [Missing data and file consistency notebook](notebooks/missing-data.ipynb)

## Group preprocessing scope

- Missing data and label validation
- Label encoding and stratified dataset splitting
- Image quality and duplicate detection
- Resizing and pixel normalization
- Contrast enhancement and image augmentation

## Technologies

Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, scikit-learn, OpenCV and Pillow.

## Running the notebook

Install the dependencies listed in `requirements.txt` and open the notebook in Jupyter. The notebook expects image folders at `data/raw/benign/` and `data/raw/malignant/`, relative to the repository root, and optionally a `data/raw/labels.csv` file with filename or filepath and label columns. The supplied project dataset instead uses a differently named CSV with a different column structure; that metadata needs to be mapped before the CSV validation can run as intended.

## Project status

The available work covers preprocessing and exploratory data analysis. A trained classifier and evaluation results are not included. This project is not a clinically validated diagnostic tool.
