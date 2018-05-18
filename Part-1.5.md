## Problem of applying pre-train models in image search (why)
* How to optimize the **NN structure and parameters** in terms of **image similarity problem**?
* How to customize the **size of feature vector (bottleneck features)** in order to **balance search speed and accuracy**?

## Objective 
* A framework which is able to **continue optimize image search** (finding similar images) result.
* A method to balance the trade-off regarding speed and accuracy.

## Autoencoder - a self-supervised structure learning technique. (how)
### Overview
![](https://drive.google.com/uc?id=1wubKIgbB3w4OekG7kM6JMD6k5kWzCA9B)
[source](https://blog.keras.io/building-autoencoders-in-keras.html)
* `Autoencoding` is a data compression algorithm where the compression and decompression functions learned automatically from examples. The compression and decompression functions are implemented with neural networks.

#### Demo
* [autoencoder_nn_mnist](https://github.com/VenRaaS/TITAN/blob/master/tutorial/autoencoder_nn_mnist.ipynb)
* [autoencoder_nn_mnist](https://colab.research.google.com/drive/1NY_Z9BQObnReH8-5qe4PbZHBz_cMHfUT)

### Go deeper
![](https://drive.google.com/uc?id=1b77SqEFCZw2TSJBoSFm9TFiEIgKux2iu)
[source](http://speech.ee.ntu.edu.tw/~tlkagk/courses/ML_2017/Lecture/auto.pdf)

#### Demo
* [reconstruction of distorted image](https://github.com/VenRaaS/TITAN/blob/master/tutorial/autoencoder_cnn_mnist-augmentation.ipynb)