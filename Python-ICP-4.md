**Name: Harun Sai Kumar**

**ClassID : 15**

**Lesson Overview:**

In this lesson we got introduced

a.Classification.

b. Classification algorithm

c. Scikit learn.
 
d. Advanced concept related to machine learning algorithm like overfitting, underfitting, cross validation, evaluation for clustering methods.

**In class programming:**

1. Find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class.Do you think we should keep this feature?

**Source Code:**

![](https://github.com/Harun2703/Python/blob/master/ICP-4/Outputs/Question1/titanic.png)

**Output:**

![](https://github.com/Harun2703/Python/blob/master/ICP-4/Outputs/Question1/titanic_output.png)

**Since the correlation is 0.543 which is positive correlation we need to keep this feature.**

**2. Implement Naïve Bayes method using scikit-learn library.**

* Use dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd.

* Use train_test_splitto create training and testing part.

* Evaluate the model on testing part using score and classification_report(y_true, y_pred)

**Source Code:**

![](https://github.com/Harun2703/Python/blob/master/ICP-4/Outputs/Question2/naive1.png)

![](https://github.com/Harun2703/Python/blob/master/ICP-4/Outputs/Question2/naive2.png)

**Output:**

![](https://github.com/Harun2703/Python/blob/master/ICP-4/Outputs/Question2/naive_output.png)

**3. Implement linear SVM method using scikit library.**

* Use the same dataset above.

* Use train_test_splitto create training and testing part.

* Evaluate the model on testing part using score and classification_report(y_true, y_pred).

**Which algorithm you got better accuracy? Can you justify why?**

**Source Code:**

![](https://github.com/Harun2703/Python/blob/master/ICP-4/Outputs/Question3/svm1.png)

![](https://github.com/Harun2703/Python/blob/master/ICP-4/Outputs/Question3/svm2.png)

**Output:**

![](https://github.com/Harun2703/Python/blob/master/ICP-4/Outputs/Question3/svm_output.png)

**With observations from the output accuracies of Question 2 and Question 3 we can justify that SVM got better accuracy than Naïve Bayes because the support vector machine i.e SVM  looks at the interactions between them to a certain degree whereas Gaussian NB takes all the features as independent.**
