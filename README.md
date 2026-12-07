# CDS303-ML-interview-questions
CDS 303 Scientific Data Mining Extra Credit Assignment

1) Fraud Detection and Class Imbalance

This is a situation that 2% of data are fraudulent and 98% are normal and it is a class imbalance problem. Because there is a large difference in the number of samples between the two classes, the model is likely to be biased to the majority class, 98%.

Generally, in my case, failing to detect transactions is much more critical than incorrectly detecting normal transactions as fraudulent. In this case, although the minority class is only 2%, the main purpose of the model would be to detect fraudulent activities such as credit card fraud or identity fraud. I can assume that incorrectly detecting normal transactions as fraudulent would result in relatively less financial loss.

 Even if the model classifies every transaction as normal, the accuracy would be 98%, and 95% accuracy does not guarantee good performance. However, I cannot evaluate this model only based on accuracy. Since I do not know how many fraudulent datas the model actually detected, I cannot conclude that this is a bad model either. (1)
To evaluate this,
First, I would check the actual fraud detection performance through the confusion matrix and performance metrics. I would evaluate recall, precision, and F1-score. In this case, I think recall is the most important because it is important not to miss fraudulent transactions. However, even if the model classifies every transaction as fraudulent, recall would be 100%. Therefore, I would also evaluate precision and F1-score. (2)

Second, I assume that missing fraudlent transaction is much more critical. However, these metrics do not directly reflect how much financial loss each type of error causes. Therefore, I would also consider misclassification cost. For example, if the cost of missing a fraudulent transaction is $1,000 and the cost of incorrectly detecting a normal transaction is $10, missing one fraudulent transaction would result in the same financial loss as incorrectly detecting 100 normal transactions. (3)

Also, since a good model should perform well on new data, I would evaluate its generalization ability through cross-validation and a separate test set. (4)

To improve this, 
I would first use cost-sensitive learning. If the financial loss of missing a fraudulent transaction is greater than that of incorrectly detecting a normal transaction, I would assign a higher penalty to false negatives during the training process. This method has the advantage of not having to remove or duplicate existing data.

Another method is threshold adjustment. Even without retraining the model, recall can be increased by lowering the threshold from 0.5 to 0.2, for example. False positives may increase, but if the financial loss prevented by detecting fraudulent transactions is greater than the additional cost caused by false positives, I think it could be a better model in this case.

I would also consider oversampling and undersampling. If there is enough normal transaction data and removing some of it does not result in a significant loss of important information, I would use undersampling. On the other hand, if I need to preserve as much of the existing data as possible, I would consider oversampling. However, since these methods have the risks of information loss and overfitting, respectively, I would also consider a hybrid approach that uses both methods. (5)

In conclusion, I think the most important thing in this case is to detect as many fraudulent transactions as possible while reducing overall financial loss, rather than simply increasing accuracy.

Footnotes

(1) CDS 303, Imbalanced Class Problem, slides 3, 7–8 (Class Imbalance Problem, Limitations of Accuracy).

(2) CDS 303, Imbalanced Class Problem, slides 4, 9–12 (Confusion Matrix, Precision, Recall, F1-score).

(3) Tan et al., Introduction to Data Mining, Chapter 5, pp. 302–304 (Misclassification Cost, Cost-sensitive Learning, Threshold Adjustment).

(4) CDS 303, Week 3-1, Model Overfitting, slides 16–18 (Generalization Error, Cross-validation, Test Set).
2) Loan-default Prediction
(5) CDS 303, Imbalanced Class Problem, slide 22; Tan et al., Chapter 5, pp. 305–306 (Oversampling, Undersampling, Hybrid Approach).

2) Loan-default Prediction

This is a question which factors I would consider more important in loan screening. The three models have their own advantages and disadvantages in terms of interpretability, predictive performance, and model complexity.

In this case, I think interpretability should be prioritized under the condition that a certain level of predictive performance is achieved. If I were in charge of loan screening at a bank, I would consider it important not only to accurately predict whether a customer would default on a loan but also to clearly explain to the customer why their loan was rejected.

Based on these criteria, I will compare the three models.

First, logistic regression is a model that assigns weights to each feature and predicts the probability of loan default through the sigmoid function. Therefore, it is relatively easy to explain how variables such as a customer's income or debt affect the prediction result. However, basic logistic regression has limitations in learning complex nonlinear relationships. (1)

A decision tree is a model that predicts results by repeatedly splitting data based on each attribute. It has the advantage of being able to explain why a loan was rejected by following conditions such as the customer's income or debt. However, as the tree becomes larger, interpretability may decrease, and overfitting may occur. (2)

Random forest is a model that generates multiple decision trees and predicts the final result through majority voting. By reducing the correlation between individual trees, it can reduce generalization error. However, since it combines the prediction results of multiple trees, it is relatively difficult to explain to a specific customer why their loan was rejected. (3)

When comparing the main trade-offs among these three models, I would choose logistic regression as my first option. According to Occam's Razor, when two models have the same generalization error, it is preferable to choose the simpler model. Therefore, if there is no significant difference in predictive performance among the three models, I do not think there is a need to sacrifice interpretability by using a more complex model. (4)

However, I also do not think that just sacrificing predictive performance for interpretability is a good choice from a company's perspective. So I would consider using logistic regression as the primary loan screening model and random forest as a supplementary risk assessment model.

For example, I'll assume that the threshold is set at 50%, and logistic regression predicts a customer's probability of loan default to be 20%, while random forest predicts it to be 75%. In this case, rather than relying on the result of only one of the two models, I would further review the customer's income, debt, and repayment history.

I would also evaluate whether this approach can actually reduce generalization error and misclassification cost compared to using a single model through cross-validation and a separate test set.

In conclusion, rather than choosing only one between interpretability and predictive performance, I think the most useful approach in this case is to achieve both as much as possible while reducing financial loss.

Footnotes

(1) CDS 303, Week 6-1, Artificial Neural Networks (1), slide 3 (Logistic Regression, Sigmoid Function).

(2) CDS 303, Week 2-2, Classification – Basic Concepts and Techniques, slides 64–66 (Decision Tree, Interpretability, Overfitting).

(3) CDS 303, Week 4-1, Ensemble Techniques, slides 27–29, 31 (Random Forest, Majority Voting, Decorrelation, Model Complexity).

(4) CDS 303, Week 3-1, Model Overfitting, slides 16–19 (Cross-validation, Generalization Error, Occam's Razor).

3) Cluster Evaluation and Choosing k

I think this question is ultimately about what criteria to use to determine the optimal number of clusters and what I should consider good clustering in a situation where there is no correct answer.

I am personally interested in roles that support decision-making based on data, such as strategy planning(corporate strategy). Although mathematical evaluation metrics are important in this case, I consider the interpretability and business value of the analysis results more important. I am explaining this because data scientists and data analysts are professionals in this field, and I think a good analysis is one whose results can be easily communicated to the people who provide the data and want to make decisions based on it.

This is a situation that have no ground-truth labels, I cannot use evaluation metrics such as accuracy, precision, and recall, which are commonly used in classification. Therefore, I will use internal indices. When data points within the same cluster are as similar as possible and data points in different clusters are as distinct as possible, cluster cohesion and cluster separation are well achieved. (1)

Since I value efficiency, I would first use the elbow method to determine the optimal k by finding the point where the decrease in SSE becomes significantly smaller. This is because if the benefits of conducting additional analysis are not significant compared to the time and cost required, I think reaching a conclusion at a reasonable level and moving on to the next task is also what makes a good employee from an employer's perspective. (2)

However, since this point may not always be clear in the elbow method, I would use the silhouette coefficient, which considers both cluster cohesion and cluster separation, as a supplementary evaluation metric. (3)

For example, l'll assume that I am analyzing customer data from a department store, where Model A has 3 clusters with a silhouette coefficient of 0.72, and Model B has 7 clusters with a silhouette coefficient of 0.81.

When comparing only the silhouette coefficient as a mathematical evaluation metric, Model B would be better than Model A. However, if Model A sufficiently distinguishes customer characteristics while making it easier to establish marketing strategies and being more cost-efficient, I think choosing Model A would be more reasonable. Generally, if the elbow point is relatively clear, I would use the elbow method as my primary criterion to determine k and then check whether my choice is appropriate through the silhouette coefficient and the actual purpose of the analysis.

Also, since the results of K-means can vary depending on the initial centroids, I would check the consistency of the results through multiple runs. (4) If there are significant differences in the measurement units of each attribute, I would also perform standardization before clustering.

In conclusion, I don't think the purpose of clustering is simply to achieve high mathematical evaluation scores or to divide data into as many groups as possible. Under the condition that a certain level of statistical validity and consistency of results is achieved, I think it is more important to communicate the analysis results as simply and clearly as possible and connect them to actual corporate decision-making and business performance.

Footnotes

(1) CDS 303, Week 13-2, Cluster Analysis, slides 17–20 (Internal Indices, Cluster Cohesion, Cluster Separation).

(2) CDS 303, Week 13-2, Cluster Analysis, slides 33–34 (SSE, Determining the Number of Clusters).

(3) CDS 303, Week 13-2, Cluster Analysis, slides 23–26 (Silhouette Coefficient).

(4) CDS 303, Week 13-1, Cluster Analysis (1), slides 18–21 (Initial Centroids, Multiple Runs).

4) Why do distance-based methods like k-NN and k-means struggle in high dimensions, and what would you do about it?

I think this question is ultimately about whether having more data and features necessarily leads to a better model and how to conduct an analysis efficiently when there is a lot of unnecessary information.

Personally, when when I work, I value the results I can achieve compared to the time and cost invested. From a company perspective, I also think it is more reasonable to select the data that is actually necessary for the analysis and efficiently produce good results rather than using all the available data.

k-NN is a method that classifies data using the class labels of the nearest data points based on the distance between them, while K-means is a method that forms clusters based on the distance between each data point and a centroid. So distance is important for both models. (1)

However, as the number of features increases, the space occupied by the data increases rapidly, and the density of the data decreases when the number of data points remains the same. This is called the curse of dimensionality. Also in high-dimensional space, distances between data points tend to become relatively similar, making it difficult to distinguish which data points are actually similar to each other. (2)

For example, when assumimg that each feature is divided into 10 intervals, if there is one feature, there are 10 intervals, but if there are two features, there are 100, and if there are ten features, there are 10 billion intervals. 
So, much more data is required to maintain the same data density.

To solve this, I would first use feature selection. For example, when analyzing a company's customer purchasing patterns, information such as customer income, purchase frequency, and spending amount may be important, but a simple customer identification number may be unnecessary for the analysis. By removing these irrelevant and redundant features, I can reduce unnecessary computations and make the analysis results easier to explain.

However, if there are many features that are difficult to remove or many variables that are highly correlated with each other, I would consider PCA. PCA is a method that creates new principal components by linearly combining existing features and reduces dimensionality while preserving the main variance of the data. However, I would also consider that interpretability may decrease because the original features are transformed into new components. (3)

For example, I will assume that a model using 100 features has a validation accuracy of 92%, while a model using only 20 features through feature selection has an accuracy of 91.8%. If there is no significant difference in other important evaluation metrics and computational time and costs can be significantly reduced, I would choose the latter model. This decision is also related to Occam's Razor. (4)

Since important information may also be lost during dimensionality reduction, I would compare the performance before and after dimensionality reduction through cross-validation for k-NN and the silhouette coefficient for K-means.

In conclusion, I think it is more important to select the key information that fits the purpose of the analysis rather than using all the data a company possesses. Under the condition that a certain level of model performance is achieved, I think reducing unnecessary computational costs and working time while clearly communicating the analysis results makes the analysis more valuable from both the company's and the employer's perspectives.

Footnotes

(1) CDS 303, Week 4-2, Nearest Neighbor, slides 5, 9; Week 13-1, Cluster Analysis (1), slides 13–17 (k-NN, K-means, Distance Measure).

(2) CDS 303, Week 11-1, Dimensionality Reduction, slides 6–8; Tan et al., Introduction to Data Mining, Chapter 9, p. 572 (Curse of Dimensionality, Density, Proximity).

(3) CDS 303, Week 11-1, Dimensionality Reduction, slides 9–15; Tan et al., Chapter 2, p. 52 (Feature Selection, Feature Extraction, PCA, Redundant and Irrelevant Features).

(4) CDS 303, Week 3-1, Model Overfitting, slide 19 (Occam's Razor).

5) Walk me through using PCA before training a classifier: what preprocessing it needs, how you choose the number of components, and when it can hurt.

PCA is a method that reduces dimensionality by linearly combining existing features while preserving as much of the data's variance as possible. I will explain the steps I would take when applying PCA before training a classifier.

First, I'll separate the training set and the test set and handle missing values. Then, I'll make the mean of each feature zero through mean centering, and if there are significant differences in measurement units or scales, I'll perform standardization. For example, when analyzing customers' annual income and number of purchases, if standardization is not performed, income may have an excessively large influence on the PCA results due to differences in measurement units. (1) Also, to prevent data leakage, I'll calculate the values required for preprocessing and fit PCA using only the training set, and apply the same transformation to the test set.

After that, I'll calculate the covariance matrix to obtain eigenvalues and eigenvectors. An eigenvector represents the direction of each principal component, while an eigenvalue represents the amount of variance explained by that principal component. The eigenvectors are orthogonal to each other, and the covariance between the newly generated principal components is zero. (2)

When determining the number of principal components,I'll first arrange them in descending order of their eigenvalues and select only enough PCs to reach at least 80% of the cumulative explained variance. For example, if each PC explains 50%, 30%, 12%, 5%, and 3% of the total variance, I'll select only PC1 and PC2 to preserve 80% of the total variance. I'll use a scree plot to check the point where the decrease in eigenvalues becomes significantly smaller. (3)

Then, I'll transform the original data into lower-dimensional data by projecting it onto the selected eigenvectors and train the classifier using the generated principal component scores as new input variables. Since 80% is not an absolute criterion, I'll compare the actual classification performance for different numbers of PCs through cross-validation. (4) In this process, I'll prevent data leakage by fitting the preprocessing steps and PCA using only each training fold and applying the same transformation to the validation fold.

However, preserving 80% of the total variance through PCA does not mean that 80% of the information necessary for classification is preserved. This is because PCA does not consider class labels. For example, if PC1 explains 95% of the total variance, but the key information that distinguishes the two classes is contained in PC2, which explains the remaining 5%, using only PC1 may significantly decrease the performance of the model. Also, interpretability may decrease because multiple features are linearly combined, and PCA has limitations in reflecting complex nonlinear relationships.

Therefore, I'll compare the classification performance and computational time of models with and without PCA. If I can achieve similar or better performance while reducing dimensionality and computational costs through PCA, I'll use PCA. On the other hand, if performance significantly decreases due to the loss of important information, I would try increasing the number of principal components or simply not apply PCA. Finally I'll evaluate the selected model using a separate test set.

Footnotes

(1) CDS 303, Week 1-2, Data, slide 29; Week 11-1, Dimensionality Reduction, slide 28 (Missing Values, Feature Standardization).

(2) CDS 303, Week 11-1, Dimensionality Reduction, slides 16–23, 34–36 (Covariance Matrix, Eigenvalues, Eigenvectors, Projection, Orthogonality).

(3) CDS 303, Week 11-1, Dimensionality Reduction, slides 30–33 (Explained Variance, Scree Plot, Number of Principal Components).

(4) CDS 303, Week 3-1, Model Overfitting, slides 16–18 (Validation Set, Test Set, Cross-validation).

AI(claude response)

1. Fraud detection with 95% accuracy

Not necessarily, and it's probably worse than it sounds. A trivial model that predicts "not fraud" for every transaction scores 98% accuracy, so 95% may be below baseline and could be missing most fraud. Accuracy is the wrong metric under this imbalance.

I'd start with the confusion matrix and look at precision, recall, and F1 on the fraud class, plus PR-AUC, which is more informative than ROC-AUC when positives are rare. The metric should reflect business cost. A missed fraud usually costs far more than a false alarm, so I'd pick an operating threshold by minimizing expected cost, or by fixing recall at a target while monitoring review workload.

To improve it, I'd first tune the decision threshold, since the default 0.5 is rarely right. Then I'd try class weights or a cost-sensitive loss, and resampling such as undersampling the majority class or SMOTE, applied only inside training folds to avoid leakage. Gradient-boosted trees often work well here, along with feature engineering like transaction velocity. I'd validate with stratified, time-based splits, since fraud patterns drift, and calibrate probabilities if scores feed downstream decisions.

2. Loan default: logistic regression vs. decision tree vs. random forest

I'd start with logistic regression as the baseline and likely the production choice, and benchmark a tree ensemble against it.

Logistic regression is interpretable, well calibrated, fast, and stable. In lending that matters: regulators expect you to explain why an applicant was declined, and coefficients or scorecards make that straightforward. Its weakness is that it only captures linear, additive effects unless I engineer interactions or bins.

A single decision tree is easy to visualize but high-variance and prone to overfitting. Small data changes produce very different trees, so I wouldn't ship it alone.

A random forest averages many decorrelated trees, capturing non-linearities and interactions with little tuning, and usually beats the other two on pure discrimination. The cost is opacity and poorer probability calibration, though SHAP and post-hoc calibration partly address both.

I'd compare all three with cross-validation on AUC, PR-AUC, and KS, using a time-based holdout. If the forest's lift is marginal, I'd choose logistic regression for transparency and governance. If the lift is material, I'd deploy the ensemble (or gradient boosting) with explainability tooling and monitoring.

3. Choosing k and validating clusters without labels

There's no single correct k, so I triangulate using several methods and then validate against the use case.

To choose k, I'd use the elbow method on within-cluster sum of squares, the silhouette score, and the gap statistic, which compares inertia to a null reference distribution. For model-based clustering like Gaussian mixtures, BIC or AIC give a principled penalty. I'd look for agreement across methods rather than trusting one, since elbows are often ambiguous.

Without labels, I'd argue quality on three fronts. Internal validity: silhouette, Davies-Bouldin, and Calinski-Harabasz show compact, well-separated clusters. Stability: I'd bootstrap or subsample the data, re-cluster, and measure agreement with adjusted Rand index. Clusters that persist across resamples and initializations are likely real structure, not noise. Interpretability and utility: I'd profile each cluster on its features, check that the segments are distinct and meaningful to domain experts, and test whether they're actionable, for instance whether they predict a downstream outcome or support differentiated marketing.

I'd also visualize with PCA or UMAP as a sanity check, and be candid that clustering is exploratory: the final k is a judgment call balancing statistical evidence and business usefulness.

4. Distance-based methods in high dimensions

High dimensions undermine the intuition that distance is informative. As dimensionality grows, space expands exponentially, so data becomes sparse, and pairwise distances concentrate: the gap between the nearest and farthest neighbor shrinks relative to the distances themselves. When every point is roughly equidistant, "nearest neighbor" loses meaning, so k-NN predictions get noisy and k-means centroids become hard to distinguish. Irrelevant features compound this, since Euclidean distance weights every dimension equally and noise swamps signal.

To address it, I'd first reduce dimensionality: feature selection to drop irrelevant inputs, PCA for linear structure, UMAP or autoencoders for non-linear structure, or pretrained embeddings for text and images. I'd standardize features so none dominates. I'd also reconsider the metric, since cosine distance often behaves better on sparse, high-dimensional data, and learned or Mahalanobis metrics can emphasize informative directions. For clustering, I might use spectral or subspace methods, or Gaussian mixtures on reduced features. At scale, approximate nearest-neighbor indexes like HNSW or FAISS help with speed, and more data helps with sparsity. I'd confirm the fix by cross-validating before and after reduction.

5. PCA before a classifier

PCA before a classifier is straightforward but has several pitfalls.

For preprocessing, I'd split the data first, then fit everything on the training set only, including imputation, scaling, and PCA itself, to avoid leakage. I'd wrap it in a pipeline so cross-validation refits each fold. I'd impute missing values, encode categoricals appropriately (PCA expects numeric, continuous-ish features), and center the data, which most implementations do automatically. Crucially, I'd standardize features on different scales, since PCA maximizes variance and would otherwise be dominated by large-unit variables.

To choose the number of components, I'd plot the scree curve and cumulative explained variance, commonly keeping 90–95%, or look for an elbow. Better still, I'd treat the number of components as a hyperparameter and tune it by cross-validated classifier performance, since the goal is predictive accuracy, not variance retention.

PCA can hurt for a few reasons. It's unsupervised, so high-variance directions needn't be discriminative, and the class signal may live in low-variance components that get discarded. It's linear, so it misses non-linear structure. It reduces interpretability, and it can be unnecessary for regularized or tree-based models. Supervised alternatives like LDA or PLS may do better.

Critique of AI-Generated Answers (Claude)

I think Claude answered well in terms of technical knowledge. It also mentioned some concepts that I did not consider in my answers, such as PR-AUC, SMOTE, and different distance metrics in high-dimensional space.

However, I think there is a difference between explaining what methods can be used and explaining why I would actually choose those methods in a given situation. For example, in question 1, Claude mentioned business cost, but I explained misclassification cost with an actual numerical example of $1,000 and $10.

In question 2, Claude would consider using random forest if its predictive performance is significantly better. However, I would consider using both models and further reviewing the customer's information if the two models give significantly different results.

In question 3, Claude used many evaluation metrics. If I were the interviewer, I would ask which metric the applicant would prioritize and why. Since I personally value efficiency, I explained why I would prioritize the elbow method and how I would consider business value through a department store example.

In question 4, I think Claude responsed many useful methods, but I think it would be better to add how much improvement it could actually achieve compared to the time and cost invested.

In question 5, I think handling categorical variables is something I should have also considered in my answer.

In conclusion, I think Claude provided more technical options than I did. However, from a company's job interview perspective, I think explaining why I would make a certain decision and priortize is as important as knowing various methods.
