# EEL4930 Project 1 - Supermarket Sales Data: Building and Evaluating Machine Learning Models

An analysis of supermarket sales data using machine learning models.

## Table of Contents
- [About The Project](#about-the-project)
- [Built With](#built-with)
- [Getting Started](#getting-started)
  - [Dependencies](#dependencies)
  - [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [Authors](#authors)
- [Acknowledgements](#acknowledgements)

## About The Project

This project analyzes a supermarket sales dataset using machine learning models for both regression and classification tasks. The primary goals include predicting `gross income` and `unit price` and classifying `Day of Purchase` using different machine learning algorithms.

[Supermarket Sales Data Analysis](https://github.com/UF-MLforAISystems-Fall24/project-1-laba-ehehe)

### Built With
* Python 3.x
* scikit-learn
* pandas
* numpy
* matplotlib
* joblib

## Getting Started

### Dependencies

* pandas 1.5.0
* numpy 1.23.0
* scikit-learn 1.2.2
* matplotlib 3.6.1
* joblib 1.1.0

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/UF-MLforAISystems-Fall24/project-1-laba-ehehe.git
   ```
2. Install the required dependencies
   ```sh
   pip install -r requirements.txt
   ```
3. Open the Jupyter notebooks:
   ```bash
   jupyter notebook "training.ipynb"
   jupyter notebook "test.ipynb"
   ```

Make sure the dataset (`supermarket_sales.csv`) is in the same directory as the notebook.

## Usage

The primary tasks of this project are:
- Predicting gross income and unit price using regression models
- Classifying the day of purchase using decision tree and random forest models

Key Jupyter notebooks:
1. `training.ipynb`: Data preprocessing and model training.
2. `test.ipynb`: Model evaluation.

## Contributing

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Authors

Lan Anh Do - [LinkedIn](https://www.linkedin.com/in/lananhnguyendo/)

Project Link: [GitHub](https://github.com/UF-MLforAISystems-Fall24/project-1-laba-ehehe)

## Acknowledgements

* [Dr. Catia Silva](https://faculty.eng.ufl.edu/catia-silva/) - Instructor of EEL4930 - Applied Machine Learning System (Fall 2024)
