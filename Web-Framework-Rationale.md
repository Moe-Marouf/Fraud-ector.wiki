# Web Development Choices

> This wiki page outlines the rationale behind the selection of various technologies and frameworks for the web component of our project. Our choices were driven by the project's complexity, particularly its integration with machine learning algorithms. This document provides insights into our decision-making process and the reasons for selecting specific web technologies.

## Table of Contents

- [Introduction](#introduction)
- [Initial Technology Stack](#initial-technology-stack)
  - [Choosing NodeJS](#choosing-nodejs)
  - [HTML, SCSS, CSS, and JavaScript](#html-scss-css-and-javascript)
  - [Database Selection: MongoDB](#database-selection-mongodb)
- [Integration of Machine Learning Components](#integration-of-machine-learning-components)
  - [Adopting Django Framework](#adopting-django-framework)
- [Conclusion](#conclusion)

## Introduction

The development of our web application required careful consideration of several technologies to ensure efficient integration of machine learning algorithms. This section provides an overview of our technological choices and the reasons behind them.

## Initial Technology Stack

### Choosing NodeJS

- **Familiarity:** The team's existing familiarity with NodeJS significantly influenced our initial choice, allowing for a quick start to the project.
- **Versatility:** NodeJS's non-blocking I/O model was appealing for handling multiple requests efficiently, an essential feature for our application.

### HTML, SCSS, CSS, and JavaScript

- **Content Representation:** We used HTML and EJS to dynamically display content on the web pages.
- **Design and Styling:** CSS and SCSS were chosen for their styling capabilities, while JavaScript was utilized for both front-end design aspects and functional features such as web page routing.

### Database Selection: MongoDB

- **Performance:** MongoDB's performance, especially in terms of speed and flexibility, made it an excellent choice for our project's database needs.
- **Ease of Use:** Its simplicity and ease of integration with NodeJS were key factors in its selection.

## Integration of Machine Learning Components

### Adopting Django Framework

- **Alignment with Machine Learning:** After consulting with machine learning experts, we decided to switch to the Django framework because of its better alignment with Python, the language of choice for most machine learning algorithms. 
_see [Machine Learning Rational](https://github.com/Moe-Marouf/Fraud-ector/wiki/Machine-Learning-Rationale) For more information regarding ML choices_.
- **Cohesive Development:** Django allows for a more unified development environment, simplifying the integration of machine learning functionalities into our web application.

## Conclusion

The selection of NodeJS, HTML, SCSS, CSS, JavaScript, MongoDB, and eventually the Django framework (This is no longer the case. see [Why we chose flask rather than django](https://github.com/Moe-Marouf/Fraud-ector/wiki/Flask-vs.-Django:-Choosing-the-Optimal-Framework)) was a strategic decision aimed at optimizing our web application for both performance and integration with machine learning algorithms. This multi-faceted approach ensured that our application could leverage the strengths of each technology, resulting in a robust, efficient, and scalable solution. Through this wiki, we aim to transparently share our decision-making process and foster a deeper understanding of the technological underpinnings of our project.