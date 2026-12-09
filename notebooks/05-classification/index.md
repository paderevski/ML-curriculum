---
title: "Unit 05: Classification Classics"
layout: unit
sidebar:
  nav: "ml"
permalink: /notebooks/05-classification/
---

<!--
  How to write a unit page (layout: unit; see _plugins/unit_pages.rb):

    ## Section Title                  numbered automatically (5.1, 5.2, ...)
    #### Key ideas                    small label; any #### heading works
    #### Notes (draft)                "(draft)" adds the draft tag
    > Notes text in a blockquote      shown as the notes box
    #### Notebooks & materials
    - **Demo** [Title](./notebook.ipynb): One-line description.
    - **Homework** [Title](./notebook.ipynb): Description can wrap
      onto indented lines.
    - **In class** Something with no link: Description.
    - **Demo + HW** ...

  Roles: Demo, In class, Homework (or HW), Demo + HW.
  Links are relative to this file, so VS Code path completion works:
  .ipynb -> notebook card, .csv etc. -> dataset, .html -> interactive.
  "Coming soon" at the start of a description gives a placeholder card.
  The badge key, unit map, and previous/next unit links are added for you.
-->

Three algorithms over three weeks, each one introduced with a different dataset
and a different question. Every section follows the same pattern: we work out the
algorithm in class, you implement it yourself, and only then do you use the library
version. You earn the library.

## Python Review

An overview of the language from the ground up, to make sure you're not missing
anything important. Also we practice a lot with loops and lists and numpy arrays
because those are going to dominate the code from now on.

#### Key ideas

- Functions, lists, loops and dictionaries without any imports
- NumPy arrays vs. lists: element-wise math, `shape`, broadcasting
- A from-scratch Gaussian elimination solver

#### Notes (draft)

> Each drill notebook checks itself: fill in the `# YOUR CODE HERE` cell, then
> run the test cell below it. A `FAIL` shows what was expected and what your
> code produced. Don't edit the tests.

#### Notebooks & materials

- **Homework** [Python Drills, Part 1: Basics](./python-practice/python_drills_1_basics.ipynb):
  Functions, lists, loops, dictionaries. No imports allowed.
- **Homework** [Python Drills, Part 2: NumPy](./python-practice/python_drills_2_numpy.ipynb):
  The same ideas with NumPy, ending in a Gaussian elimination solver.

## Logistic Regression

Our first real classifier. We transform a linear model using a sigmoid curve so it
outputs a probability in $(0,1)$, then fit it to tumor measurements to classify
samples as benign or malignant.

#### Key ideas

- Binary classes become 0/1 numerical outputs
- A sigmoid $\sigma(z) = 1/(1+e^{-z})$ outputs values in the range $(0,1)$ and you can round to get 0 or 1 exactly
- You don't have to round at $y=0.5$. Moving the threshold trades precision for recall

#### Notes (draft)

> Linear regression predicts any real number, but a class label needs a value
> between 0 and 1. Logistic regression keeps the linear score
> $z = \beta_0 + \beta_1 x_1 + \dots$ and passes it through the sigmoid, so
> $P(y=1 \mid x) = \sigma(z)$. When you read the classification report,
> look at recall for the malignant class first.

#### Notebooks & materials

- **Demo + HW** [Cancer Data Logistic Regression](./Cancer_Logistic_Student.ipynb):
  We work through the first half together on the Wisconsin breast-cancer data,
  and you finish the rest for homework.
- **In class** [Split Point Explorer](./widgets/split-point-explorer.html):
  Drag the split point and watch the confusion matrix change. Can you catch every cancer, and what does it cost?
- **Homework** [Loan Data: best-model challenge](./loan_data.csv):
  Open-ended. Build the best logistic regression you can on `loan_data.csv` and
  defend your feature and threshold choices in markdown. Start from your own notebook.

## k-Nearest Neighbors

Classify a point by asking its neighbors. We come up with the algorithm on
the board first, then you write it yourself before using sklearn's version.

#### Key ideas

- No training step: the model *is* the training data
- Small $k$ overfits, large $k$ underfits
- The curse of dimensionality: in high dimensions every point is far from every other

#### Notes (draft)

> To classify $q$: compute its distance to every training point, take the $k$
> closest, and let them vote. That is the whole algorithm. The design choices
> are the distance metric (usually Euclidean), the value of $k$ (odd, to avoid
> ties, picked with a validation set), and feature scaling. A feature measured
> in thousands will swamp one measured in decimals unless you standardize.
> Further reading: a
> [survey of approximate nearest-neighbor algorithms](https://towardsdatascience.com/comprehensive-guide-to-approximate-nearest-neighbors-algorithms-8b94f057d6b6)
> used at Spotify and Netflix scale.

#### Notebooks & materials

- **In class** [k-NN from scratch](./knn-Student.ipynb):
  Write your own k-NN classifier on a three-cluster Gaussian mixture.
- **Homework** [Recognizing Digits with k-NN](./digits-student.ipynb):
  Apply k-NN to handwritten digits (sklearn's MNIST subset) and pick the best $k$.

## k-d Trees

Brute-force k-NN checks every point on every query. A k-d tree splits space
on alternating axes, so a nearest-neighbor search can skip most of the data.

#### Key ideas

- Split at the median, alternating $x$, $y$, $x$, ... down the tree
- Every node owns a rectangle, and the tree and the boxes hold the same information
- Backtracking: the closest point isn't always in the leaf you land in
- About $\log_2 n$ levels, so search drops from $O(n)$ to roughly $O(\log n)$, once the tree is built

#### Notes

> **[k-d Trees for Nearest-Neighbor Search &rarr;](../../notes/kd-trees.md)**

#### Notebooks & materials

- **In class** [k-d Tree Explorer](./kdtree-explorer.html):
  Build a tree point by point and step through a search. Do this after the reading.
- **Demo** [k-d Trees for Nearest Neighbors](./KDTree_Demo.ipynb):
  Build a 2D k-d tree in Python, query it, and count the distance checks it saves.
- **Homework** k-d tree packet: Paper packet, handed out in class. Turn it in the same day.

## Decision Trees

Ask the most useful yes/no question first, then repeat. We classify a small
restaurant dataset by hand to see why "most useful" means "most information
gained", then run the lab on census income data.

#### Key ideas

- Recursive partitioning: greedy, one feature at a time
- **Entropy** $H = -\sum p_i \log_2 p_i$ measures how mixed a node is
- Information gain = parent entropy minus weighted child entropy
- Deep trees memorize everything. Limit depth or prune them

#### Notes (draft)

> **[Decision Trees: choosing the best question &rarr;](../../notes/decision-trees.md)**

#### Notebooks & materials

- **In class** [WillWait? by hand (handout)](./decision-tree-handout.pdf)
  Read a sample tree, then build your own tree that sorts all 12 restaurants.
- **In class** [Decision Tree Explorer](./widgets/decision-tree-explorer.html):
  Build a WillWait? tree yourself, one question at a time. Can you sort all 12 restaurants with 4 questions?
- **Homework** [Decision Tree: Income Data](./Decision_Tree_Student.ipynb):
  Fit an entropy-based tree on UCI income data, then tune its depth.
- **In class** [Decision Trees and Forests](./Decision_Tree_And_Forests.ipynb):
  Tune a tree on the noisy moons dataset, then grow a forest of 1,000 small
  trees by hand and let them vote.

## Shannon Entropy

Here entropy stands on its own, apart from decision trees: information as
surprise, measured in bits. This sets up arithmetic coding, next.

#### Key ideas

- A rare event carries more information: $-\log_2 p$ bits
- Entropy is the average surprise, and the fewest bits per symbol any code can use
- Huffman coding gets close to that limit

#### Notes (draft)

> If a source emits symbols with probabilities $p_i$, no encoding can average
> fewer than $H = -\sum p_i \log_2 p_i$ bits per symbol. A fair coin needs 1
> bit per flip, and a coin that lands heads 99% of the time needs about 0.08.
> We'll encode a few short strings by hand and compare them against this limit.

#### Notebooks & materials

- **In class** [Shannon Guessing Game](./widgets/shannon-guessing-game.html):
  Guess a hidden sentence one character at a time, the way Shannon did in 1951.
  How many bits does each letter of English really carry?
- **Homework** [Entropy and Compression](./Entropy_Compression_Student.ipynb):
  How many bits does it take to store a book? Compare file size, Shannon
  entropy and zip on Jane Austen's *Emma*, then work out why they disagree.

## Arithmetic Codes

Huffman coding gives every symbol a whole number of bits, so it can't quite
reach the entropy limit. Arithmetic coding encodes the whole message as a
single number and gets almost all the way there.

#### Key ideas

- Each symbol narrows an interval in $[0, 1)$ in proportion to its probability
- The final interval picks out the message, and any number inside it encodes it
- The total length comes within about 2 bits of the entropy, for the whole message
