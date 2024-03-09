# Justification for our choices regarding ML
 >This wiki page provides an in-depth explanation of the key decisions made in the development of our project in relation to Machine Learning, which aims to identify fraudulent transactions using logistic regression. Our goal is to ensure transparency and share the rationale behind choosing specific technologies and methodologies. This document covers our choice of logistic regression as our predictive model, Python as our programming language, and Jupyter Notebook as our development environment.

## Table of Contents

- [Introduction](#introduction)
- [Choosing Logistic Regression](#choosing-logistic-regression)
  - [Advantages of Logistic Regression](#advantages-of-logistic-regression)
- [Why Python?](#why-python)
  - [Libraries and Frameworks](#libraries-and-frameworks)
- [The Role of Jupyter Notebooks](#the-role-of-jupyter-notebooks)
  - [Interactive Development](#interactive-development)
- [Conclusion](#conclusion)

## Introduction

In the realm of fraud detection, accurately identifying fraudulent transactions is paramount. Our project employs machine learning to enhance the precision of fraud detection systems. This wiki page details the reasoning behind our key technological choices.

## Choosing Logistic Regression

Logistic Regression was selected as the cornerstone of our fraud detection model due to its efficiency and effectiveness in binary classification problems.

### Advantages of Logistic Regression

- **Simplicity:** Logistic Regression is straightforward to implement, interpret, and explain. This simplicity is crucial in our project where understanding the impact of each variable is important for insights and compliance.
- **Performance:** For binary classification problems, such as fraud detection, Logistic Regression can provide a high level of accuracy.
- **Scalability:** Logistic Regression models can be easily scaled and updated with new data, making them well-suited for dynamic environments like transaction systems.
- **Probabilistic Interpretation:** It provides probabilities for outcomes, which is valuable in assessing the risk of transactions being fraudulent.

## Why Python?

Python was chosen as the primary programming language for our model due to its versatility and the vast ecosystem of data science libraries it supports.

### Libraries and Frameworks

- **Scikit-learn:** Offers robust tools for data preprocessing and model training, including a straightforward API for logistic regression.
- **Pandas:** Facilitates data manipulation and analysis, particularly useful for handling transaction data.
- **NumPy:** Provides support for complex mathematical operations and multi-dimensional arrays, essential for our data science project.
- **Matplotlib and Seaborn:** These libraries allow for comprehensive data visualization, making it easier to interpret the results of our logistic regression model.

## The Role of Jupyter Notebooks

Jupyter Notebooks were selected for their interactive computing and visualization capabilities, which significantly enhance the model development process.

### Interactive Development

- **Experimentation:** Jupyter Notebooks allow for rapid testing of hypotheses and model adjustments in an interactive environment.
- **Visualization:** They seamlessly integrate with visualization libraries, enabling immediate feedback on the model's performance and data exploration.
- **Documentation:** The ability to combine code, visualizations, and narrative text makes Jupyter Notebooks an excellent tool for documenting the research and development process, fostering collaboration and knowledge sharing.

## Conclusion

The decision to use Logistic Regression, Python, and Jupyter Notebooks in our project was driven by the need for a robust, scalable, and transparent approach to detecting fraudulent transactions. This combination of technology and methodology provides a solid foundation for developing a highly accurate and interpretable model. Through this wiki page, we aim to share our thought process and encourage open discussion and collaboration, Thus updates to this page are bound to happen when roadblocks or challenges arise.



 