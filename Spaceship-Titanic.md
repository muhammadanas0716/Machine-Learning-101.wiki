## Introduction
Hey everyone! In this project, we're going to go through an end-to-end machine learning project with the goal of predicting if the passenger will be transferred to an alternate dimension or not.

Since we're trying to predict a class (`True` or `False`), this kind of problem is known as a classification problem.

The data we'll use is here from a [Kaggle competition](https://www.kaggle.com/competitions/spaceship-titanic/overview) - Spaceship Titanic, Predict which passengers are transported to an alternate dimension.

## Background & Problem Statement (Copied from Kaggle)
Welcome to the year 2912, where your data science skills are needed to solve a cosmic mystery. We've received a transmission from four lightyears away and things aren't looking good.

The Spaceship Titanic was an interstellar passenger liner launched a month ago. With almost 13,000 passengers on board, the vessel set out on its maiden voyage transporting emigrants from our solar system to three newly habitable exoplanets orbiting nearby stars.

While rounding Alpha Centauri en route to its first destination—the torrid 55 Cancri E—the unwary Spaceship Titanic collided with a spacetime anomaly hidden within a dust cloud. Sadly, it met a similar fate as its namesake from 1000 years before. Though the ship stayed intact, almost half of the passengers were transported to an alternate dimension!

What we'll end up with

Since we already have a dataset, we'll approach the problem with the following machine learning modeling framework.

| 6 Step Machine Learning Modelling Framework ([read more](https://whimsical.com/9g65jgoRYTxMXxDosndYTB)) |

To work through these topics, we'll use Pandas, Matplotlib, and NumPy for data analysis, as well as, Scikit-Learn for machine learning and modeling tasks.

We'll work through each step and by the end of the notebook, we'll have a trained machine-learning model which predicts the sale price of a bulldozer given different characteristics about it.

So before further due, let's get started.