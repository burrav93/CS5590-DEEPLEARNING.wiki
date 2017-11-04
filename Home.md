### Task: 
### 1. Implement the Logistic regression with new data set which is not used in class


Ans: I used MNIST database (Mixed National Institute of Standards and Technology database). It is one of the most popular databases used for training various image processing systems. It is a database of handwritten digits. The image looks like this:
![](https://github.com/burrav93/CS5590-DEEPLEARNING/blob/master/Handwritten%20digits.JPG)

Each Image is 28x28 pixels , flatten to be a 1-d tensor of size 784. Each comes with a label. For example, images on the first row is labelled as 0, the second as 1 and so on. TF Learn has a script that lets you load the MNIST dataset from Yann Lecun's website and divide in into train set, validation set, and test set.

![](https://github.com/burrav93/CS5590-DEEPLEARNING/blob/master/1222.JPG)

MNIST is a tensorflow's datasets object. It has 55,000 data points of training data (MNIST.train), 10,000 points of test data(MNIST.test) and 5,000 points of validation data (MNIST.validation)

Here , we used batching of data. Tensor flow has a wonderful support for batching data. I used batch size of 100 and it ran in 1 min . I used 25 epochs and found accuracy of digit '0' as 91.3% as you can see below.

![](https://github.com/burrav93/CS5590-DEEPLEARNING/blob/master/11.JPG)



