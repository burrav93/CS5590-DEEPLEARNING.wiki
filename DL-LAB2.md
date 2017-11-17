###  Task: Implement the Text classification with CNN model with new data set (minimum 5 classes) .

ANS: My main Objective is : **To Classify Complaints of a Consumer Dataset into 11 classes.**

Ex:
•	 Input: 
o	Somebody stole identities and bought items like earphone, cell phones etc.
•	Output: 
o	Example: Credit_reporting



I used Kaggle - US Consumer Finance Complaints dataset. It contains 11 classes as shown below:
  "Bank account or service",
    "Consumer Loan",
    "Credit card",
    "Credit reporting",
    "Debt collection",
    "Money transfers",
    "Mortgage",
    "Other financial service",
    "Payday loan",
    "Prepaid card",
    "Student loan

This is the original dataset : I'm showing only first 100 rows as shown below:

![](https://github.com/burrav93/CS5590-DEEPLEARNING/blob/master/DL%20LAB2(ASSIGNMENT)/data_first100_rows.JPG)


The model was built with Convolutional Neural Network (CNN) and Word Embeddings on Tensor Flow.

**The Parameters used are :**
 "num_epochs": 1,
    "batch_size": 37,
    "num_filters": 32,
    "filter_sizes": "3,4,5",
    "embedding_dim": 50,
    "l2_reg_lambda": 0.0,
    "evaluate_every": 200,
    "dropout_keep_prob": 0.5

**Finally, after running the TrainCNN.py file, I got the result as shown below:**

![](https://github.com/burrav93/CS5590-DEEPLEARNING/blob/master/DL%20LAB2(ASSIGNMENT)/Train_accuracies.JPG)

**Also, i visualized this using tensor board using the checkpoints:**

![](https://github.com/burrav93/CS5590-DEEPLEARNING/blob/master/DL%20LAB2(ASSIGNMENT)/image1.JPG)

![](https://github.com/burrav93/CS5590-DEEPLEARNING/blob/master/DL%20LAB2(ASSIGNMENT)/image2.JPG)




