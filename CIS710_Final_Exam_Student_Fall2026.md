# CIS 710 Data Science Final Exam

**Fall 2026** · Chapters 8–14 · **100 points**

**Name** __________________________________________

## Part I — Multiple choice (50 points)

Choose one answer for each question. Each question is worth 2 points.

### Chapter 8 — Evaluating Model Performance

**1.** A model's _____ is how much the predictions differ from the observed values due to assumptions built into the model.

- **a.** bias
- **b.** irreducible error
- **c.** total error
- **d.** variance

**2.** Which data split is used to compare model settings or feature selections before final evaluation?

- **a.** sample
- **b.** testing
- **c.** training
- **d.** validation

**3.** The log-loss of different models are computed using the same test set. The log-loss that represents the model with the best performance is _____.

- **a.** 0.001
- **b.** 0.1
- **c.** 1
- **d.** 10

**4.** In six-fold cross-validation, how many models are fitted for one fixed set of hyperparameters?

- **a.** 1
- **b.** 5
- **c.** 6
- **d.** 7

**5.** In the bootstrap method of model evaluation, the out-of-bag sample is  _____

- **a.** the instances reserved for testing the model after the model has been fit.
- **b.** the instances that have not been selected by any bootstrap sample.
- **c.** the instances that have not been selected for a particular bootstrap sample.
- **d.** the instances that have been selected in every bootstrap sample.

### Chapter 9 — Supervised Learning

**6.** Which task is a regression problem?

- **a.** Group similar students together based on prior courses taken and grades.
- **b.** Identify birds whose physical features fall  outside the normal range for their species.
- **c.** Predict the time of a track athlete based on prior times and weather conditions.
- **d.** Predict the type of drink a shopper prefers based on their shopping history.

**7.** Which argument sets the number of neighbors to 5 in `KNeighborsClassifier()`?

- **a.** `k = 5`
- **b.** `neighbors = 5`
- **c.** `n = 5`
- **d.** `n_neighbors = 5`

**8.** Why can Laplace smoothing help a multinomial Naive Bayes text classifier?

- **a.** It selects the nearest review in the training data.
- **b.** It makes all features equally important.
- **c.** It gives a word a nonzero estimated probability even if it was absent from a class’s training examples.
- **d.** It removes the need to estimate class priors.

**9.** Which of the following defines a support vector machine using a polynomial kernel of degree 4?

- **a.** `svmClf = svm.SVC(kernel="poly", C=1, degree = 3)`
- **b.** `svmClf = svm.SVC(kernel="poly", C=1, degree = 4)`
- **c.** `svmClf = svm.SVC( C=1, degree = 4)`
- **d.** `svmClf = svm.SVC(kernel="poly", C=4, degree = 1)`

### Chapter 10 — Unsupervised Learning

**10.** If points (1, 8) and (-3, -2) are in a cluster and (5, 3) is added to that cluster, the centroid is _____.

- **a.** (3, 9)
- **b.** (1, 3)
- **c.** (5, 3)
- **d.** (9, 13)

**11.** What code initializes a k-means clustering model with 4 clusters?

- **a.** `kModel = KMeans(n_clusters=4)`
- **b.** `kModel = k_means(clusters=4)`
- **c.** `KMeans(kModel, n_clusters=4)`
- **d.** `kModel.k_means(clusters=4)`

**12.** Which is an advantage of DBSCAN?

- **a.** DBSCAN works well with regions of varying densities.
- **b.** DBSCAN works well with a predefined number of clusters.
- **c.** DBSCAN works well for clusters with arbitrary shape.
- **d.** DBSCAN works well with high-dimensional data.

**13.** In PCA, which of the first four principal components explains the least variance?

- **a.** First component
- **b.** Second component
- **c.** Third component
- **d.** Fourth component

### Chapter 11 — Decision Trees

**14.** Which part of a decision tree stores the prediction reached at the end of a path?

- **a.** Layer
- **b.** Leaf node
- **c.** Decision node
- **d.** Root node

**15.** What type of decision tree would be best used to predict a student's GPA based on the student's major, high school performance, job status, and other factors?

- **a.** Binary decision tree
- **b.** Classification tree
- **c.** Regression tree
- **d.** Any of the three could be used

**16.** In a random forest with several decision trees, why are the root nodes for the different decision trees not necessarily the same?

- **a.** Individual decision trees in a random forest are meant to make overall predictions based on the attribute at the node.
- **b.** Each attribute in a dataset must be used as a root node for one decision tree.
- **c.** Researchers choose the root nodes in a random forest based on experience.
- **d.** Attributes considered for the splits in the decision trees are selected at random.

### Chapter 12 — Artificial Neural Networks

**17.** In a forward pass through a neural network with a hidden layer, in what order do the layers operate?

- **a.** Hidden layer, output layer, input layer
- **b.** Input layer, output layer, hidden layer
- **c.** Input layer, hidden layer, output layer
- **d.** Output layer, Input layer, hidden layer

**18.** What quantity is passed to a perceptron’s activation function?

- **a.** Inputs
- **b.** Weights
- **c.** Weighted sum plus bias
- **d.** Output

**19.** Which output activation is appropriate when a network must assign probabilities to five mutually exclusive classes?

- **a.** Unit step function
- **b.** Linear regression
- **c.** Sigmoid
- **d.** Softmax

### Chapter 13 — Ensemble Techniques

**20.** How does AdaBoost train its base classifiers?

- **a.** in small groups, updating weights after each group is fit
- **b.** all at once, with no updating of weights
- **c.** one at a time, with no updating of weights
- **d.** One at a time, increasing the weight on misclassified training examples

**21.** Which of the following changes for each base model in bagging?

- **a.** The features used in the dataset
- **b.** The instances used in the dataset
- **c.** The type of model used for the base model
- **d.** The weights on each instance in the dataset

**22.** Stacking combines predictions from base models using _____.

- **a.** averaging
- **b.** weighted averaging
- **c.** majority voting
- **d.** meta models

### Chapter 14 — Artificial Intelligence

**23.** What does flattening do before a dense layer in an image-classification CNN?

- **a.** It averages all activations into one number.
- **b.** It turns the feature-map activations into a one-dimensional vector.
- **c.** It converts the predicted class into pixel values.
- **d.** It learns a new convolution filter.

**24.** Which task is an example of natural language processing?

- **a.** Grouping unlabeled sensor readings by similarity.
- **b.** Predicting temperature from numerical sensor readings.
- **c.** Identifying an object in a photograph.
- **d.** Classifying a written review as positive or negative.

**25.** Which prompt best supports a grounded summary of a supplied passage?

- **a.** Summarize the supplied passage in three bullets. Use only facts from the passage and flag missing information.
- **b.** Write a polished summary and fill any gaps with plausible facts.
- **c.** Write anything useful about the topic in as much detail as possible.
- **d.** Summarize the passage and invent citations where none are provided.

## Part II — Applied problems (50 points)

Show your work and explain your reasoning. Use a separate answer sheet if you need more space. Each problem is worth 10 points.

### 26. Model evaluation

On a held-out test set, a binary classifier produces 18 true positives, 6 false positives, 2 false negatives, and 74 true negatives.

- **a.** Calculate positive-class precision. (3 points)
- **b.** Calculate positive-class recall. (3 points)
- **c.** Calculate accuracy. In a screening application where missing a positive is costly, explain which of precision or recall to monitor closely. (4 points)

### 27. K-nearest neighbors

Classify the query point (1, 1) using Euclidean distance and uniform voting. Training points are A: (0, 1), Red; B: (1, 3), Blue; C: (2, 2), Red; D: (4, 1), Blue.

- **a.** Compute the distance from the query to each training point. (4 points)
- **b.** Name the three nearest points and give the predicted class for k = 3. (4 points)
- **c.** Explain why scaling matters when one feature is measured in meters and another in dollars. (2 points)

### 28. Clustering

Run one k-means iteration on four one-dimensional points (0, 2, 8, 10), starting with centroids 0 and 8. Use absolute distance for the assignment step.

- **a.** Assign each point to the nearest starting centroid. (4 points)
- **b.** Compute both updated centroids. (4 points)
- **c.** In agglomerative hierarchical clustering, what does a horizontal cut through a dendrogram determine? (2 points)

### 29. Classification trees

A node contains 10 observations, 6 positive and 4 negative. A candidate split yields a left child with 4 positive and 0 negative, and a right child with 2 positive and 4 negative.

- **a.** Compute the parent node’s Gini impurity. (3 points)
- **b.** Compute the weighted Gini impurity of the children. (4 points)
- **c.** Compute the impurity decrease and explain whether this split makes the children purer on average. (3 points)

### 30. Neural networks

A neuron has weights w₁ = 2 and w₂ = −1, bias b = −1, and inputs x₁ = 1 and x₂ = 3. Its activation is ReLU, defined as ReLU(z) = max(0, z).

- **a.** Calculate the weighted sum including the bias. (3 points)
- **b.** Calculate the activation output. (2 points)
- **c.** Explain why one linear threshold perceptron cannot represent XOR. Describe what a nonlinear hidden layer adds. (5 points)
