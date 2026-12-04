# CIS 710 Data Science for CIS
## Final Exam Review and Question List — Fall 2026

Review Chapters 8–14 of *Data Science Foundations with Python* in zyBooks (`UWPCIS710ChenFall2026`). The questions below are practice examples. Study the related concepts and practice explaining your reasoning, since the actual exam questions may differ.

## Part I — Concept Review

### Chapter 8 — Evaluating Model Performance

- Explain underfitting, overfitting, bias, and variance.
- Explain how training, validation, and test sets are used. Describe how k-fold cross-validation differs from bootstrap sampling, and identify out-of-bag observations.
- Interpret regression errors, classification log-loss, and confusion-matrix metrics. Explain how to compare models using an appropriate metric.

**Review materials:** Sections 8.1–8.8 and labs 8.11–8.13.

### Practice question — Underfitting and overfitting

The three regression models below predict clutch size from length. Each panel shows the same training observations as black dots and one fitted model as a blue curve.

<img src="model-fit-practice.svg" alt="Three fitted curves on the same training data. Model A is nearly flat, Model B is a smooth arch, and Model C has multiple peaks and dips." width="600">

1. Which model underfits, which overfits, and which appears to capture the overall trend? Describe one feature of each curve that supports your answer.
2. What training and validation error pattern would you expect for the underfit model and for the overfit model? Connect underfitting to bias and overfitting to variance.
3. Which model would you choose to predict clutch size for new observations within the plotted length range? Explain how you would use validation error to check your choice.

*Illustration based on the Chapter 8 zyBooks example.*

### Practice question — Bias and variance

Each bullseye represents the true target value. Each dot represents a prediction at the same input from a model trained on a different sample. The four panels show how close the predictions are to the target on average and how much they vary across samples.

<img src="bias-variance-practice.svg" alt="Four targets labeled A through D. A has a tight cluster above and left of the bullseye. B has widely spread dots mostly above and left of the bullseye. C has a tight cluster around the bullseye. D has widely spread dots on all sides of the bullseye." width="300">

1. For each panel, classify bias and variance as high or low. Use the location of the center of the dots and their spread to justify your answer.
2. Which two panels have predictions centered near the true value? Which of those two gives more consistent predictions across training samples?
3. Compare Models A and D. Which makes more consistent predictions, and which has an average prediction closer to the target? Explain why those are different properties.

### Practice question — Data splits, cross-validation, and bootstrap sampling

A researcher has 60 observations for a model that predicts car insurance premiums. The researcher sets aside 12 observations as a final test set.

1. Explain why the 12 test observations should be set aside before fitting or tuning the model.
2. The researcher uses **4-fold cross-validation** on the remaining 48 observations. In each round, how many observations are used to train the model and how many are used to validate it? Across the four rounds, how many times does each observation serve in validation?
3. In a separate bootstrap example, the original observation IDs are `A, B, C, D, E, F`. One bootstrap sample is `A, A, C, D, D, F`. Identify the out-of-bag observations for this sample. Explain why some IDs appear twice and how this sampling differs from forming four folds.

**Review material:** [zyBooks Section 8.2 — Training, validation, and test sets](https://learn.zybooks.com/zybook/UWPCIS710ChenFall2026/chapter/8/section/2) for the role of each data split. The cross-validation and bootstrap parts extend the data-splitting example to resampling.

### Chapter 9 — Supervised Learning

- Identify regression and classification tasks from the target variable.
- Explain how k-nearest neighbors makes classification and regression predictions.
- Explain the role of priors, conditional probabilities, and smoothing in Naive Bayes. Interpret the margin, support vectors, and kernels in an SVM.

**Review materials:** Sections 9.1–9.4 and labs 9.7–9.9.

### Practice question — Regression or classification?

A real estate company uses a home's floor area, age, and neighborhood to make three predictions about the home.

| Task | What the model predicts |
| --- | --- |
| A | The sale price in dollars |
| B | Whether the home will sell within 30 days |
| C | The monthly heating cost in dollars |

For each task, name the target variable and decide whether the task is regression or classification. Explain your choice based on what the output represents.

**Review material:** [zyBooks Section 9.1](https://learn.zybooks.com/zybook/UWPCIS710ChenFall2026/chapter/9/section/1), especially Participation Activities **9.1.4** and **9.1.6**.

### Practice question — kNN classification and regression

A new dry bean has a perimeter of 100 mm. Use absolute difference in perimeter as the distance. Use `k = 3` and give each selected neighbor equal weight.

| Training bean | Perimeter (mm) | Bean variety | Convex area (mm²) |
| --- | ---: | --- | ---: |
| A | 92 | Seker | 540 |
| B | 103 | Barbunya | 610 |
| C | 99 | Seker | 570 |
| D | 105 | Seker | 620 |
| E | 111 | Barbunya | 700 |

1. Calculate the distances and identify the three nearest neighbors.
2. Use kNN classification to predict the new bean’s variety. Show the vote counts.
3. Use kNN regression to predict the new bean’s convex area. Show your calculation.

**Review material:** [zyBooks Section 9.2 — k-nearest neighbors](https://learn.zybooks.com/zybook/UWPCIS710ChenFall2026/chapter/9/section/2), especially Algorithms **9.2.1** and **9.2.2**.

### Practice question — Naive Bayes

A club’s account has 10 training posts. The president wrote 6 posts, and staff wrote 4. The president’s posts contain 20 word tokens, including 2 occurrences of `tickets`. The staff posts contain 10 word tokens, including 4 occurrences of `tickets`.

A new post contains the single word `tickets`.

1. Calculate the prior probability for each author class.
2. Calculate the conditional probability of `tickets` for each class.
3. For each class, multiply its prior by its conditional probability. Which author does Naive Bayes predict?

**Worked solution**

| Calculation | President | Staff |
| --- | ---: | ---: |
| Prior probability | 6/10 = 0.60 | 4/10 = 0.40 |
| Conditional probability of `tickets` | 2/20 = 0.10 | 4/10 = 0.40 |
| Class score (prior × conditional probability) | 0.60 × 0.10 = **0.06** | 0.40 × 0.40 = **0.16** |

Naive Bayes predicts **staff** because 0.16 is greater than 0.06. The president has the higher prior, but `tickets` occurs more often among staff word tokens, which gives staff the higher score.

**Review material:** [zyBooks Section 9.3 — Naive Bayes](https://learn.zybooks.com/zybook/UWPCIS710ChenFall2026/chapter/9/section/3).

### Chapter 10 — Unsupervised Learning

- Explain how k-means assigns points and updates centroids. Interpret a hierarchical clustering dendrogram and compare linkage rules.
- Explain how DBSCAN uses the **ε-neighborhood** and `min_samples` to identify dense regions and noise.
- Explain what factor loadings and communalities describe. Interpret explained variance in PCA and use it to choose how many components to retain.

**Review materials:** Sections 10.1–10.6 and labs 10.9–10.11.

### Practice question — k-means assignments and centroid updates

Apply k-means with `k = 2` to the five one-dimensional points `0, 1, 3, 4, 10`. The initial centroids are `0` for Cluster A and `4` for Cluster B. Use absolute difference to measure distance.

1. Assign each point to its closest initial centroid. List the points in each cluster.
2. Compute the new centroid of each cluster by averaging its assigned points.
3. Assign the points again using the updated centroids. Which point, if any, changes clusters?
4. Explain how you would tell whether the algorithm can stop.

**Review material:** [zyBooks Section 10.2 — k-means clustering](https://learn.zybooks.com/zybook/UWPCIS710ChenFall2026/chapter/10/section/2), especially Algorithm **10.2.1**.

### Practice question — DBSCAN core points, border points, and outliers

Eight points lie on a number line. DBSCAN uses **ε = 10** and `min_samples = 6`. A point’s **ε-neighborhood** includes the point itself and every point at distance **at most** 10. Use absolute difference to measure distance.

| Point | A | D | E | F | G | H | B | C |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Position | 0 | 2 | 4 | 6 | 8 | 10 | 18 | 30 |

1. List the points in the ε-neighborhoods of A, B, and C. Give the number of points in each neighborhood.
2. Classify A, B, and C as **core**, **border**, or **outlier (noise)**. If a point is a border point, name a core point in its neighborhood.
3. Keep **ε = 10** and lower `min_samples` to 3. How does B’s classification change? Explain using its neighborhood count.

**Worked solution**

Each ε-neighborhood extends 10 units to either side of its center. Points on the endpoints count, as does the center point itself.

<img src="dbscan-neighborhoods.svg" width="520" alt="Three number lines show the inclusive neighborhoods. A’s interval from −10 to 10 includes A, D, E, F, G, and H. B’s interval from 8 to 28 includes G, H, and B. C’s interval from 20 to 40 includes only C.">

| Point | ε-neighborhood | Count | Classification when `min_samples = 6` |
| --- | --- | ---: | --- |
| A | A, D, E, F, G, H | 6 | **Core.** Its neighborhood meets the minimum. |
| B | G, H, B | 3 | **Border.** Its count is below the minimum, but G is a core point within 10 units of B. |
| C | C | 1 | **Outlier.** Its count is below the minimum and there is no core point within 10 units. |

To verify that **G is a core point**, look at its interval from −2 to 18. It includes A, D, E, F, G, H, and B, for a count of 7. B is exactly 10 units from G, so it belongs to G’s neighborhood.

When `min_samples` falls to **3**, **B becomes a core point**. Its neighborhood still contains G, H, and B, so it now meets the minimum.

**Review material:** [zyBooks Section 10.4 — Detecting outliers using DBSCAN](https://learn.zybooks.com/zybook/UWPCIS710ChenFall2026/chapter/10/section/4), especially Participation Activity **10.4.3 — DBSCAN terminology**.

### Practice question — PCA and explained variance

A researcher measures four features of rock samples. The features are standardized before PCA. The table shows how much of the total variation is retained when the researcher keeps the first one, two, three, or four principal components.

| First components retained | Cumulative variance explained |
| ---: | ---: |
| 1 | 67% |
| 2 | 89% |
| 3 | 97% |
| 4 | 100% |

1. The researcher wants to retain at least **85%** of the variation while using as few components as possible. How many components should the researcher keep? Use the table to explain.
2. A colleague says, “Keeping two components means keeping two of the four original measurements.” Is that correct? Explain what a principal component represents.
3. If the researcher wants to show the samples on a two-dimensional scatterplot, what would go on the two axes? What information would the plot leave out?

**Worked solution**

1. **Keep two components.** PC1 alone retains 67%, which is below 85%. PC1 and PC2 together retain 89%, so two is the smallest number that meets the target.
2. **A component is a weighted combination of the original standardized measurements.** Keeping two components replaces the four measurements with two component scores for each sample.
3. **Plot the PC1 score on the horizontal axis and the PC2 score on the vertical axis.** Each point represents one rock sample. The plot captures 89% of the total variance and omits the remaining 11% represented by PC3 and PC4. Samples that differ along those omitted components can appear close together in the plot.

**Review material:** [zyBooks Section 10.6 — Principal component analysis](https://learn.zybooks.com/zybook/UWPCIS710ChenFall2026/chapter/10/section/6), especially Participation Activities **10.6.7** and **10.6.8** on choosing how many components to retain.

### Chapter 11 — Decision Trees

- Trace a record through a tree to a leaf and interpret the prediction for a classification or regression task.
- Calculate Gini impurity and compare candidate splits using child impurities weighted by sample count.
- Explain how random forests create different trees and how they combine the trees’ predictions.

**Review materials:** Sections 11.1–11.4 and labs 11.6–11.8.

### Practice question — CART regression and split selection

A regression tree predicts the sale price of a home. The table shows four training homes. Prices are in thousands of dollars.

| Home | Floor area (sq ft) | Garage | Sale price (thousands of dollars) |
| --- | ---: | --- | ---: |
| A | 1,000 | Yes | 200 |
| B | 1,200 | No | 220 |
| C | 1,600 | Yes | 300 |
| D | 1,800 | No | 320 |

At the root node, compare two candidate splits: **floor area ≤ 1,400 sq ft versus floor area > 1,400 sq ft**, and **garage versus no garage**. Assume the tree stops after this one split.

1. For each split, list the homes in each of its two regions and compute the mean sale price in each region. Use that mean as the prediction for every home in the region.
2. For each split, calculate the total residual sum of squares (RSS). Square the difference between each home’s actual price and its region’s predicted price, then add the four squared differences.
3. Which split would CART choose? Use the selected split to predict the sale price of a **1,500 sq ft home without a garage**. Show how the home reaches its leaf.

**Worked solution**

For each split, predict each home’s price using the mean of the training prices in its region. Prices and predictions below are in thousands of dollars.

| Candidate split | Region | Homes | Mean price | Region RSS |
| --- | --- | --- | ---: | --- |
| Floor area | At most 1,400 sq ft | A, B | (200 + 220) / 2 = 210 | (200 − 210)² + (220 − 210)² = 200 |
| Floor area | Over 1,400 sq ft | C, D | (300 + 320) / 2 = 310 | (300 − 310)² + (320 − 310)² = 200 |
| Garage | Yes | A, C | (200 + 300) / 2 = 250 | (200 − 250)² + (300 − 250)² = 5,000 |
| Garage | No | B, D | (220 + 320) / 2 = 270 | (220 − 270)² + (320 − 270)² = 5,000 |

CART chooses the **floor-area split** because its total RSS is **400**, compared with **10,000** for the garage split.

The new home has 1,500 sq ft, so it follows the **over 1,400 sq ft** branch and reaches the leaf with a mean of 310. The predicted sale price is **$310,000**. The selected split uses floor area, so garage status does not affect this prediction.

**Review material:** [zyBooks Section 11.2 — Regression trees](https://learn.zybooks.com/zybook/UWPCIS710ChenFall2026/chapter/11/section/2), especially **Algorithm 11.2.1 — CART algorithm for regression**.

### Practice question — CART classification and the Gini index

A classification tree predicts a dry bean’s variety from its perimeter.

| Bean | Perimeter (mm) | Variety |
| --- | ---: | --- |
| A | 100 | Sira |
| B | 110 | Sira |
| C | 120 | Cali |
| D | 130 | Sira |
| E | 140 | Cali |
| F | 150 | Cali |

Compare two candidate root splits, **perimeter ≤ 115 mm** and **perimeter ≤ 125 mm**. For each split, beans that meet the condition go to the left child and the others go to the right child. Assume the tree stops after one split and each leaf predicts its majority class.

1. For each split, list the beans in each child and count how many belong to each variety.
2. Calculate each child’s Gini impurity using `1 − (p_Sira² + p_Cali²)`, where each proportion is calculated within that child. Then compute each split’s overall Gini impurity by weighting each child’s Gini impurity by its fraction of the six beans.
3. Which split would CART choose? Use that split to predict the variety of a new bean with a perimeter of **128 mm**. Show which leaf it reaches.

**Worked solution**

| Split | Child | Beans | Sira | Cali | Gini impurity |
| --- | --- | --- | ---: | ---: | --- |
| 115 mm | Left | A, B | 2 | 0 | 1 − (2/2)² − (0/2)² = 0 |
| 115 mm | Right | C, D, E, F | 1 | 3 | 1 − (1/4)² − (3/4)² = 3/8 |
| 125 mm | Left | A, B, C | 2 | 1 | 1 − (2/3)² − (1/3)² = 4/9 |
| 125 mm | Right | D, E, F | 1 | 2 | 1 − (1/3)² − (2/3)² = 4/9 |

- **115 mm split:** (2/6) × 0 + (4/6) × (3/8) = **1/4 = 0.250**.
- **125 mm split:** (3/6) × (4/9) + (3/6) × (4/9) = **4/9 ≈ 0.444**.

CART chooses the **115 mm split** because it has lower weighted Gini impurity. The new bean’s perimeter is **128 mm**, so it goes to the right leaf. That leaf contains three Cali beans and one Sira bean, so the prediction is **Cali**.

**Review material:** [zyBooks Section 11.3 — Classification trees](https://learn.zybooks.com/zybook/UWPCIS710ChenFall2026/chapter/11/section/3), especially **Algorithm 11.3.1 — CART algorithm** and **Participation Activity 11.3.5 — Calculating the Gini index**.

### Chapter 12 — Artificial Neural Networks

- Calculate a neuron’s weighted sum, including its bias, and apply an activation function.
- Explain what nonlinear activations and hidden layers allow a network to learn. Distinguish the forward pass from backpropagation.
- Interpret training and validation loss and explain what the output layer represents for a given task.

**Review materials:** Sections 12.1–12.4 and labs 12.6–12.7.

### Practice question — From inputs to a neural network prediction

**A. Single perceptron.** An AND perceptron has weights `w1 = 1` and `w2 = 1`, and bias `b = −1.5`. Compute `z = w1 × x1 + w2 × x2 + b`. The output is 1 if `z ≥ 0` and 0 otherwise. For each input, `(1, 0)` and `(1, 1)`, give the weighted sum and the predicted output.

**B. Network with a hidden layer.** For one input to an XOR network, the two hidden neurons have already produced activations of `1` and `0`. Those activations feed an output neuron with weights `1` and `−1`, bias `−0.5`, and the same threshold rule as in Part A. Calculate the output neuron’s weighted sum and prediction.

**C. Explain the two passes.** In one or two sentences, explain what a forward pass computes and what backpropagation computes to help train the network. No weight updates or derivatives are required.

**Worked solution**

**A. Single perceptron.** Use the weights and bias to compute the weighted sum, then apply the threshold.

| Input | Weighted sum | Predicted output |
| --- | --- | ---: |
| (1, 0) | 1 × 1 + 1 × 0 − 1.5 = −0.5 | 0 |
| (1, 1) | 1 × 1 + 1 × 1 − 1.5 = 0.5 | 1 |

**B. Network with a hidden layer.** Use the given hidden activations as the output neuron’s inputs. Its weighted sum is `1 × 1 + (−1) × 0 − 0.5 = 0.5`. Since the sum is at least zero, the prediction is **1**.

**C. The two passes.** A forward pass computes the prediction by passing activations from the inputs through the hidden layer to the output. In a network with differentiable activations, backpropagation computes how the loss changes with each weight and bias so the training algorithm can update them.

**Review materials:** [AND perceptron example](https://github.com/orientchen/Data-Science-notes/blob/main/Perceptron_AND_Gate_Training_Explained.md) and [XOR forward propagation and backpropagation example](https://github.com/orientchen/Data-Science-notes/blob/main/Forward_Backpropagation_XOR_Worked_Example.md).

### Chapter 13 — Ensemble Techniques

- Compare how bagging, boosting, and stacking train and combine base models.
- Explain bootstrap sampling in bagging, changes in training weights in AdaBoost, and the role of the meta-model in stacking.

**Review materials:** Sections 13.1–13.4 and labs 13.6–13.7.

### Practice question — One round of AdaBoost

A classifier predicts whether a flight will be delayed. The four training flights start with equal weights of `1/4`. The first classifier makes these predictions.

| Flight | Actual result | Predicted result |
| --- | --- | --- |
| A | On time | On time |
| B | Delayed | On time |
| C | Delayed | Delayed |
| D | On time | On time |

1. Which flight was misclassified? Find the classifier’s weighted error by adding the starting weights of the misclassified flights.
2. For this round, the AdaBoost update gives the misclassified flight three times the weight of each correctly classified flight. Start with relative weights of 3 and 1, respectively. Normalize the four weights so they sum to 1.
3. Which flight will have the greatest influence when training the next classifier? Explain why AdaBoost changes its weight.

**Worked solution**

1. **Weighted error.** Flight B was delayed, but the classifier predicted on time. It was the only misclassified flight, so the weighted error is **1/4 = 25%**.
2. **Normalize the updated weights.** The relative weights for A, B, C, and D are `1, 3, 1, 1`. Their sum is 6, so divide each by 6.

   | Flight | Relative weight | Normalized weight |
   | --- | ---: | ---: |
   | A | 1 | 1/6 |
   | B | 3 | 3/6 = 1/2 |
   | C | 1 | 1/6 |
   | D | 1 | 1/6 |

3. **Flight B has the greatest influence.** It now carries half of the total training weight, so a mistake on B counts more when fitting the next classifier.

**Review material:** [zyBooks Section 13.2 — Boosting](https://learn.zybooks.com/zybook/UWPCIS710ChenFall2026/chapter/13/section/2), especially **Algorithm 13.2.1** and **Participation Activity 13.2.3**.

### Chapter 14 — Artificial Intelligence

- Relate machine learning to AI and distinguish computer vision from natural language processing tasks.
- Explain the role of convolution, pooling, and flattening in the image-classification pipeline. Identify what the flattened vector represents and what the output layer predicts.
- Explain a risk of generative AI, such as fabricated claims or biased outputs. Write a prompt that states the task, the source to use, and how to handle missing information.

**Review materials:** Sections 14.1–14.7, including the CNN participation activity in Section 14.3.

## Part II — Representative Problem-Solving Questions

### 1. Model evaluation — Compare classifiers

On the same test set, Model A has 36 true positives, 12 false positives, 4 false negatives, and 48 true negatives. Model B has 32 true positives, 4 false positives, 8 false negatives, and 56 true negatives.

- Compute positive-class precision and recall for both models.
- Which model would you favor if false alarms were especially costly? Explain using the metrics.
- Explain which data split you would use to tune a decision threshold before reporting test performance.

**Review materials:** Sections 8.2, 8.5, and 8.8, plus Lab 8.13.

### 2. Supervised learning — kNN regression

Three homes are located 1, 3, and 5 km from the target home. Their sale prices are $220,000, $280,000, and $340,000, respectively. Assume distance is the only criterion for selecting neighbors and all selected neighbors receive equal weight.

- Predict the target home’s price with `k = 2` and `k = 3`.
- Explain why the prediction changes when `k` changes.
- If floor area and age were added as features, explain why checking their scales would matter.

**Review materials:** Section 9.2 and Lab 9.8.

### 3. Unsupervised learning — PCA

Four principal components explain 46%, 27%, 17%, and 10% of the total variance, respectively.

- Calculate the cumulative explained variance after the first two and first three components.
- What is the smallest number of components needed to retain at least 85% of the variance?
- Explain what information is lost when you retain only those components.

**Review materials:** Section 10.6 and Lab 10.10.

### 4. Decision trees — Compare candidate splits

At one node there are eight positive and eight negative observations. Split A produces children with class counts (7 positive, 1 negative) and (1 positive, 7 negative). Split B produces children with counts (6 positive, 2 negative) and (2 positive, 6 negative).

- Compute the Gini impurity of each child.
- Compute the weighted child impurity for each split.
- Choose the split that produces purer children on average and justify your choice.

**Review materials:** Section 11.3 and Lab 11.7.

### 5. Neural networks — Trace a forward pass

A hidden layer receives inputs 2 and 1. Its first neuron has weights (1, −1), bias 0, and ReLU activation. Its second neuron has weights (−1, 2), bias −1, and ReLU activation. The output neuron has weights (2, 1) and bias 0.5. Use an identity activation at the output.

- Compute the weighted sum and activation output for each hidden neuron.
- Use the two hidden activations to compute the final output.
- Explain what would change in the interpretation if this were a binary classifier with a sigmoid output.

**Review materials:** Sections 12.2–12.4 and Lab 12.7.

### 6. Ensemble methods — Combine predictions

Three classifiers predict the labels `A`, `B`, and `A` for the same observation.

- Give the unweighted majority-vote prediction.
- If their voting weights are 0.2, 0.6, and 0.2, give the weighted-vote prediction.
- Explain how stacking would use these base-model predictions to produce a final prediction.

**Review materials:** Sections 13.1–13.4.

### 7. Artificial intelligence — CNN features and responsible use

An image classifier produces three pooled feature maps, each of size 4 × 4, before a dense layer.

- How many values are in the flattened vector?
- Explain what the values represent and how the dense layer uses them.
- If this system performs well overall but poorly on a particular group of images, describe one evaluation step you would take before using it.

**Review materials:** Sections 14.3 and 14.5.

## Preparation

Work through the relevant zyBooks participation activities, challenge activities, and labs. For calculation questions, show the formula, substitute the values, and interpret the result. For model comparisons, explain why your choice fits the data and the goal.
