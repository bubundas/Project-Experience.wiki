Identify Persons of Interest
Udacity Machine Learning Project
Author: Indranil Das


1.	Introduction
In 2000, Enron was one of the largest companies in the United States; it had collapsed into bankruptcy due to widespread corporate fraud. In the resulting Federal investigation, there was a significant amount of typically confidential information entered into public record, including tens of thousands of emails and detailed financial data for top executives.
The objective is to identify persons of interest (POIs) in the Enron scandal using machine learning tools and techniques. A person of interest (POI) is someone who is indicted to be involved in fraud, settled with the government, or testified in exchange for immunity. 
This project uses information from the Enron corpus, which contains the email messages of about 145 people, mostly senior management of Enron. The corpus was made public by the US Federal Energy Regulatory Commission during its investigation into the collapse of Enron.

2.	Project Chapters
This project is structured around following topics
1.	Data exploration: data exploration, outlier investigation
2.	Feature analysis: create new features, properly scale features, intelligently select feature
3.	Select algorithm
4.	Tune algorithm
5.	Validation of algorithm
6.	Usage of evaluation metrics





2.1	Exploration of Enron dataset: data exploration, outlier investigation
Data exploration revealed 146 entries including 18 flagged as “poi”. There are 21 variables / features. All entries contained a “poi” flag.
The features can be divided into financial features and email features, which came from different sources. Sixty of the people in the dataset had no values for the email features (including 4 Persons of Interest) and 3 people had no values for the finanical features (Ronnie Chan, William Powers, and Eugene E. Lockhart, none of whom are Persons of Interest).
Key information

























Outlier analysis
1.	There is row “Total” in the dataset, looks like Excel sheet total, “Total” row will be removed from dataset.
          
2.	After removing “Total” still see one outlier which is Ken Lay, so we keep this. (* refers “poi”)

 

3.	Large number of email traffic from and to “poi”s
                     
Finally took 20 variables into Feature analysis and kept “email address” out of the features lists.

2.2	Feature analysis
There are 19 features excluding “poi”; each feature may not be as influential as others in determining potential “poi”. It is important to understand the behaviour of features available in the sample sets; selection of right number of features or transformed features which either improve estimators’ accuracy or to boost performance on very high-dimensional datasets. I applied two steps 1) Recursive feature elimination and 2) Univariate feature selection 
Recursive feature elimination
In recursive feature elimination with cross-validation for each feature, a coefficient was calculated assuming that all other features were held constant. Support vector (SVC) classifier (linear kernel) is used. Feature scaling is used as linear classifier used feature scaling.
The feature whose coefficient is closest to zero is discarded and the process is repeated 100 times. At each step, the overall model is evaluated using F1 score as a metric.

The optimal number of features found: 16 and F1 score is 0.292 

   
Features eliminated:
['loan_advances', 'other', 'total_payments']








Engineered new features

As the emails sent or received from “poi” are in absolute figure so it is difficult to compare or justify with absolute numbers. Two new features have been created fraction_to_poi and fraction_from_poi as proportion of email messages send to and received from POIs. 

With two engineered features executed recursive feature elimination again. This time, the best results came from using only 4 features and the F1 score improved from 0.292 to 0.332. 

The final features were: 'expenses', 'exercised stock options', the number of emails where the person was a joint recipient with a POI, and one of the engineered features, 'fraction to POI'.  

          

Optimal number of features is 4
Features selected by RFE with cross validation:
F1 score from optimal features: 0.332
['expenses', 'exercised_stock_options', 'shared_receipt_with_poi', 'fraction_to_poi']


These 4 features appears quite logical and can be used in classification and validation of algorithm.

Univariate feature selection
In Univariate feature selection used Kbest (best 4 features) and Percentile (>10) methods.
The outputs of K best and percentile feature selection are mentioned below.



KBest selection of features:
['salary', 'bonus', 'exercised_stock_options', 'total_stock_value']
K best performance scores: [18.86, 21.33, 25.38, 24.75]
Cross validation score with Decision tree classifier.
Select K best score 0.8409
Cross validation score: 0.29 (+/- 0.35)

Percentile selection of features:
['exercised_stock_options', 'total_stock_value']
Percentile performance scores: [3.29, 3.29]

Cross validation score with Decision tree classifier.
	Select Percentile score 0.75
Cross validation score: 0.24 (+/- 0.28)

Conclusion: Final selection of features are expenses, exercised stock options, shared  email receipt with poi, emails sent to poi as fraction of total emails sent. as it has better score and distributed two financial and two email related features. These are the final output of features as extracted by recursive feature elimination with cross validation methods.  

Dimension reduction (PCA – principal component analysis)
I have also attempted pca based dimensionality reduction and transformation of the features accordingly. Decision tree is used as estimator. However did not consider further in the project as F1 score was too low.
Accuracy: 0.80913       Precision: 0.26485          Recall: 0.24300     F1: 0.25346     F2: 0.24708
Total predictions: 15000        True positives:  486    False positives: 1349           False negatives: 1514   True negatives: 11651

2.3	 Selection of algorithm
After few round of explorations decided to use two ensemble methods algorithms: Random Forest and AdaBoost along with Decision Tree, as these two ensemble algorithms are based or related to Decision Tree classifier.
AdaBoost is a popular boosting technique which helps you combine multiple “weak classifiers” into a single “strong classifier”. A weak classifier is simply a classifier that performs poorly, but performs better than random guessing. A simple example might be classifying a person as male or female based on their height. You could say anyone over 5′ 9″ is a male and anyone under that is a female. You’ll misclassify a lot of people that way, but your accuracy will still be greater than 50%.
In Random Forest, a series of decision trees are built on randomized subsets of the data. At each node, a randomized subset of variables is evaluated to find the best split. This creates a “forest” of independent, randomized trees. The predictions of all the trees are averaged to assign a predicted label. 
Decision Tree classifier results provide a baseline which can be compared with Random Forest and AdaBoost.
During the selection of the algorithm I have tired with support vector classifier with kernel linear and rbf, however the score is not good, it could not predict a single “poi”.
2.4	Tune algorithm

Executed 3 algorithms on given data set with select 4 features, of which 70% is used to train the model and rest to test using StratifiedShuffleSplit function.

2.4.1	Classifier performance before tuning
Classifier	Accuracy 	Precision	Recall	F1	F2	True +ve	False +ve	False -ve	True -ve
RandomForestClassifier
	0.84857       	0.44340      	0.23500	0.30719     	0.25938	47	59	153	1141
AdaBoostClassifier
	0.87      	0.55357      	0.465	0.50543     	0.48037	93	75	107	1125
DecisionTreeClassifier

	0.82929       	0.38983      	0.34500	0.36605     	0.35312	69	108	131	1092
Random Forest and AdaBoost classifier are doing better than Decision Tree in accuracy and precision. However RandomForest’s recall is lowest.
Tuning is important to achieve the best accuracy and performance of model. Tuning the parameters of an algorithm refers to adjustments made when training the algorithm to improve the fit on the test data set. There is high tendency to over fit the training data by including too many features, but such an algorithm may not make good predictions when it encounters complete new set of data. Overfitting can be avoided by holding make a subset of the data to test the algorithm's predictions against. Throughout the project StratifiedShuffleSplit function is used to split the data randomly for training and as well as testing.
Optimum combinations of parameters are derived for each algorithm during tuning process. I used GridSearchCV class to optimise model’s parameters.

2.4.2	Classifier performance after tuning (iteration 100)
Classifier	Accuracy 	Precision	Recall	F1	F2	True +ve	False +ve	False -ve	True -ve
RandomForestClassifier
	0.83714       	0.39706      	0.27000	0.32143     	0.28846	54    	82   	146   	1118
AdaBoostClassifier
	0.85786	0.50279	0.45	0.47493	0.45965	90	89	110	1111
DecisionTreeClassifier

	0.867	0.5318	0.577	0.55348     	0.56735	577    	508   	423   	5492

Optimised DT classifier two main parameters maximum depth and maximum features, results emerged with maximum depth are 2 and maximum features are 3.
The best parameters to tune for random forest are the number of trees built and the number of parameters evaluated at each node.
With 100 trees and 4 features (all of them), the F1 score improved from 0.307 to 0.321, which is still not as good as adaboost. For adaboost, the main parameters for tuning are the number of weak estimators and their complexity. 
Decision tree is used by default as the Adaboost estimator, I tried to optimise only random trees (n_estimator parameter), which improved the scores of AdaBoost, however recall score is still lower than default results, which could be due to sample size and would be interesting topic to analyse further.
Conclusion: Tuning increased the performance of DT and Random Forest; However AdaBoost’s performance is degraded. In AdaBoost’s model instead of optimising base estimator (DT) took default estimator of DT, which turns out better
2.5	Validation
Validation refers to checking the algorithm's predictions against data that was not used for training the algorithm to prevent the algorithm from simply memorizing the training data leads to overfitting. 
The dataset is already very small with only 18 Persons of Interest. A single split into a training and test set would not give a very accurate estimate of error. Instead, throughout this analysis, I use the StratifiedShuffleSplit function to randomly split the data into 30% test set and 70% training while keeping the fraction of “poi” in each split relatively constant which has been iterated over 1000 random combination of training and test data.

2.6	Evaluation metrics
The performance scores of model AdaBoost are; 
Accuracy: 0.87114 Precision: 0.55613 Recall: 0.48550 F1: 0.51842 F2: 0.49815

Accuracy 87% means out of all predictions, one can be sure 86% are correct", but then since the number of POIs are much less than non-POIs, we can just predict all as non-POIs and we will get very good accuracy.

The important metrics to consider in this case are precision and recall

Precision: How accurate is the prediction of positives; with precision score of 0.56, means the algorithm will correctly predict 56 as “poi” out of 100 prediction of “poi”. 
Recall: How complete is the prediction; with recall score of 49%, given total 100 “poi” in a dataset, this model can find 49 of them.

The precision and recall measures reveal that a classifier with impressive accuracy actually fails to detect most of the positives like actual “poi”.

If most persons are not “poi”, even a classifier that never predicts “poi” could have high accuracy. A different classifier with lower accuracy and higher recall might be better suited to the task, since it will detect more of the “poi”s

The performance scores of algorithm Decision Tree are 
	Accuracy: 0.86750 Precision: 0.53324 Recall: 0.58150 F1: 0.55633    F2: 0.57116

Conclusion: The F1 measures suggest Decision Tree classifier is best among all considered algorithm in the project. 
Future scope of study: Incorporate email text analytics in “poi” prediction, Further investigate why AdaBoost classifier could not achieve “recall” score as Decision tree. Understand the limitation in PCA analysis.


2.7	References

a)	The F1 score is a combination of the two metrics, F1 = 2 * (precision * recall) / (precision + recall).
b)	Explanation about Precision and Recall : http://machinelearningmastery.com/classification-accuracy-is-not-enough-more-performance-measures-you-can-use/ 
c)	scikit-learn  http://scikit-learn.org/stable/index.html
d)	Udacity training materials
e)	The best explanation about Precision and Recall: http://rushdishams.blogspot.com/2011/03/precision-and-recall.html 
f)	Understanding AdaBoost algorithm: https://en.wikipedia.org/wiki/AdaBoost 
g)	In depth learning on AdaBoost classifier: https://chrisjmccormick.wordpress.com/2013/12/13/adaboost-tutorial/ 
h)	Combining multiple classifiers?: http://sebastianraschka.com/Articles/2014_ensemble_classifier.html 
i)	How to get importance rank in Decision Tree: http://scikit-learn.org/stable/auto_examples/ensemble/plot_forest_importances.html 
j)	Evaluation metrix in Machine Learning http://machinelearningmastery.com/how-to-evaluate-machine-learning-algorithms/ 
