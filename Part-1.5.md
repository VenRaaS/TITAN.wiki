## Problem of applying pre-train models in image search (why)
* How to optimize the **NN structure and parameters** in terms of **image similarity problem**?
* How to customize the **size of feature vector (bottleneck features)** in order to **balance search speed and accuracy**?

## Objective 
* A framework which is able to **continue optimize image search** (finding similar images) result.
* A method to balance the trade-off regarding speed and accuracy.

## Autoencoder (how)
### Overview
![](https://drive.google.com/uc?id=1wubKIgbB3w4OekG7kM6JMD6k5kWzCA9B)
[source](https://blog.keras.io/building-autoencoders-in-keras.html)
* `Autoencoding` is a data compression algorithm where the compression and decompression functions are 1) data-specific, 2) lossy, and 3) learned automatically from examples rather than engineered by a human. Additionally, in almost all contexts where the term "autoencoder" is used, the compression and decompression functions are implemented with neural networks

# Go deeper
![](https://drive.google.com/uc?id=1b77SqEFCZw2TSJBoSFm9TFiEIgKux2iu)
[source](http://speech.ee.ntu.edu.tw/~tlkagk/courses/ML_2017/Lecture/auto.pdf)