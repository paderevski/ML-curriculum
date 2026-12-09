---
title: "Unit 06: SVM, Cross-Validation, and Ensembles"
layout: unit
sidebar:
  nav: "ml"
permalink: /notebooks/06-svm-cv-ensembles/
---

The last classical-ML push before deep learning. This unit adds the
professional-practice layer: how to evaluate a model honestly, how to tune
hyperparameters without overfitting to your test set, and how to combine many
weak models into a stronger one. It also introduces the first learned text
representations, word embeddings, as a bridge toward the sequence models
coming later.

## Support Vector Machines

Find the line that separates two classes with the widest possible margin.
When no straight line works, the kernel trick finds one in a higher-dimensional
space without ever going there.

#### Key ideas

- The maximum-margin boundary depends only on the points closest to it, the support vectors
- Soft margins allow some mistakes, and $C$ sets how much they cost
- Kernels (like RBF) give nonlinear boundaries
- TF-IDF turns text into vectors an SVM can classify

#### Notebooks & materials

- **Demo** [SVM Notes](./Notes-SVM.ipynb):
  Linear and RBF SVMs on a three-cluster Gaussian mixture, then the TF-IDF
  text encoding.
- **In class** [SVM Lab](./SVM_Lab-Student.ipynb):
  Classify news headlines as real or fake, first with bag-of-words counts and
  then with TF-IDF. Then try it on headlines you find yourself.
- **Reference** [Fake_News.csv](../../data/Fake_News.csv):
  The fake-news dataset for the lab.

## Cross-Validation and Grid Search

One train/test split gives you one number, and you don't know how lucky it
was. Cross-validation reuses the data to measure the spread, and grid search
uses it to pick hyperparameters without touching the test set.

#### Key ideas

- $k$-fold CV: train on $k-1$ folds, validate on the last one, and rotate
- Report the mean *and* the spread of the scores
- Grid search runs CV for every combination of hyperparameters
- Tuning on the test set leaks information. Keep it for the very end

#### Notebooks & materials

- **Demo** [Cross Validation and Grid Search](./CrossValidation.ipynb):
  CV and grid search with SGD and k-NN classifiers on MNIST digits.
- **Demo** [Twitter Sentiment Analysis](./Twitter.ipynb):
  SVM + TF-IDF on tweets, tuned with grid search, then compared against
  sentence-transformer embeddings.
- **Demo** [Airline Twitter Sentiment](./Twitter-Airline.ipynb):
  The same pipeline on tweets about airlines.
- **Reference** [twitter_training.csv](../../data/twitter_training.csv):
  Tweets labeled by sentiment.
- **Reference** [airline_tweets.csv](../../data/airline_tweets.csv):
  Tweets about US airlines, labeled by sentiment.

## Word Embeddings

Bag-of-words and TF-IDF treat every word as unrelated to every other. A word
embedding gives each word a dense vector learned from huge amounts of text, so
words with similar meanings land near each other.

#### Key ideas

- TF-IDF vectors are long and sparse; embeddings are short and dense
- Similar meanings give nearby vectors
- Average a headline's word vectors to get one vector for the whole headline

#### Notebooks & materials

- **In class** Fake news with word embeddings: Redo the SVM lab with word2vec
  vectors in place of TF-IDF.
- **Reference** [word2vec starter code](../../data/word2vec.md):
  Loads Google's pre-trained word2vec model with gensim.

## Ensemble Methods

Many mediocre models, voting together, can beat one good one. We try voting,
bagging, boosting and stacking on the same small datasets.

#### Key ideas

- If each voter is right 60% of the time and they err independently, the majority is right more often
- Bagging trains models on bootstrap samples; a random forest is bagged trees
- Boosting trains models in sequence, each one fixing the last one's mistakes
- Stacking trains a model to combine the others' predictions

#### Notebooks & materials

- **Demo + HW** [Ensemble Methods](./Ensemble_Methods.ipynb):
  Voting, bagging, random forests, AdaBoost, gradient boosting and stacking on
  the moons and iris datasets, with a to-do after each one.
- **Homework** Ensembles on your own data: Apply ensemble methods to a dataset
  you analyzed earlier in the course and submit it.

## AET Challenge Day

The end-of-semester competition event.
