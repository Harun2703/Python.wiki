**NAME: Harun Sai Kumar**

**ClassID:15**

ImageClassification with CNN

**Lesson Overview:**

In this lesson, we are discussed about Imageclassification with CNN.

**Use Case Description:**

**ImageClassification with CNN**

1. Training the model

2. Evaluating the model

**Programming elements:**

1. About CNN

2. Hyperparameters of CNN

3. Imageclassification with CNN

**In class programming:**

**1. Follow the instruction below and then report how the performance changed.(apply all at once)**

Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.

Dropout layer at 20%.

Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.

Max Pool layer with size 2×2.

Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.

Dropout layer at 20%.

Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.

Max Pool layer with size 2×2.

Convolutional layer, 128feature maps with a size of 3×3 and a rectifier activation function.

Dropout layer at 20%.Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.

Max Pool layer with size 2×2.

Flatten layer.

Dropout layer at 20%.

Fully connected layer with 1024units and a rectifier activation function.

Dropout layerat 20%.

Fully connected layer with 512units and a rectifier activation function.

Dropoutlayer at 20%.

Fully connected output layer with 10 units and a Softmax activation function

Did the performance change?

**SourceCode and output:**

![](https://github.com/Harun2703/Python/blob/master/ICP-11/OutputScreenshots/1.png)

![](https://github.com/Harun2703/Python/blob/master/ICP-11/OutputScreenshots/2.png)

![](https://github.com/Harun2703/Python/blob/master/ICP-11/OutputScreenshots/3.png)

![](https://github.com/Harun2703/Python/blob/master/ICP-11/OutputScreenshots/4.png)

**2. predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not**

![](https://github.com/Harun2703/Python/blob/master/ICP-11/OutputScreenshots/5.png)

![](https://github.com/Harun2703/Python/blob/master/ICP-11/OutputScreenshots/6.png)

**3.Visualize Loss and Accuracy using the history object**

![](https://github.com/Harun2703/Python/blob/master/ICP-11/OutputScreenshots/7.png)

![](https://github.com/Harun2703/Python/blob/master/ICP-11/OutputScreenshots/8.png)

**Bonus Question:**

**Program the question 2 using the saved model (.h5 model)**

![](https://github.com/Harun2703/Python/blob/master/ICP-11/OutputScreenshots/9.png)

![](https://github.com/Harun2703/Python/blob/master/ICP-11/OutputScreenshots/10.png)