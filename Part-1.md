## TOC
* [Objective](#objective)
* Step Back and Look at the Big Picture
  * [ILSVRC](#imagenet-large-scale-visual-recognition-challenge-ilsvrc)
    * [The milestones you need to know](#the-9-deep-learning-papers-you-need-to-know-about)
    * [ILSVRC results](#ilsvrc-results)
    * [Startups from ILSVRC](#startups-from-ilsvrc)
    * [Where have we been? Where are we going?](#where-have-we-been-where-are-we-going)
* Deep Learning From Scratch
  * [Perceptrons](#perceptrons---the-most-simple-neural-network)
* Standing on the shoulders of giants
  * [CNN](#cnn---convolutional-neural-networks)
    * [Image recognition - tradition vs. deep learning](#image-recognition---tradition-vs-deep-learning)
  * [Search similar images](#search-similar-images)
---
## Objective
<img src="https://drive.google.com/uc?id=1789MWyOdNuVUyDlB5qjt5RJOrYBnh9DU" height="400" />

## [Imagenet Large Scale Visual Recognition Challenge (ILSVRC)](http://www.image-net.org/challenges/LSVRC/)
![](http://karpathy.github.io/assets/cnntsne.jpeg)

[source](http://karpathy.github.io/2014/09/02/what-i-learned-from-competing-against-a-convnet-on-imagenet/)

* [imagenet 1000 classes](https://gist.github.com/yrevar/942d3a0ac09ec9e5eb3a)

![](https://drive.google.com/uc?id=1BVc3RG5WPNX-3iNp7FLdVFTxia2Jx4lV)

[source](https://icml.cc/2016/tutorials/icml2016_tutorial_deep_residual_networks_kaiminghe.pdf)

### [The 9 Deep Learning Papers You Need To Know About](https://adeshpande3.github.io/The-9-Deep-Learning-Papers-You-Need-To-Know-About.html)

* 2012 marked the **first year where a CNN was used to achieve a top 5 test error rate of 15.4%** (Top 5 error is the rate at which, given an image, the model does not output the correct label with its top 5 predictions). **The next best entry achieved an error of 26.2%.** <img src="https://image.slidesharecdn.com/neuralnetworksanddeeplearning-160523043943/95/neural-networks-and-deep-learning-17-638.jpg?cb=1463978461" height="22" />

* 2014 VGG Net which is a 19 layer CNN and created by Karen Simonyan and Andrew Zisserman of the University of Oxford. VGG Net is one of the most influential papers that CNN to have a deep network of layers in order for this hierarchical representation of visual data to work. Keep it deep. Keep it simple.

* 2015 Microsoft Research Asia came up with a **152 layer network architecture** - ResNet. ResNet won ILSVRC 2015 with an incredible **error rate of 3.6%**. (Depending on their skill and expertise, humans generally hover around a 5-10% error rate.)

* 2016, 2017 - China's dominance in the two competitions.

### ILSVRC results
* [2012](http://image-net.org/challenges/LSVRC/2012/results) [2013](http://image-net.org/challenges/LSVRC/2013/results) [2014](http://image-net.org/challenges/LSVRC/2014/results) [2015](http://image-net.org/challenges/LSVRC/2015/results) [2016](http://image-net.org/challenges/LSVRC/2016/results) [2017](http://image-net.org/challenges/LSVRC/2017/results)

### Startups from ILSVRC
* [Malong](https://www.malong.com/en/home)
* [SenseTime](https://www.bloomberg.com/news/articles/2018-04-09/sensetime-snags-alibaba-funding-at-a-record-3-billion-valuation)
* [DNNresearch](https://techcrunch.com/2013/03/12/google-scoops-up-neural-networks-startup-dnnresearch-to-boost-its-voice-and-image-search-tech/)

### [Where have we been? Where are we going?](http://image-net.org/challenges/talks_2017/imagenet_ilsvrc2017_v1.0.pdf)
* [CVPR2017李飛飛總結8年ImageNet歷史，宣布挑戰賽最終歸於Kaggle](https://kknews.cc/news/6pqeavm.html)
* [ImageNet 競賽 2017 是最後一屆，WebVision 競賽或接棒](https://kknews.cc/tech/maep2vz.html)

## Perceptrons - the most simple neural network 
![](https://drive.google.com/uc?id=1bGzvnrjqjnkbRc53wDXaeWFRTjURDD6m)  
[source](https://www.datacamp.com/community/tutorials/deep-learning-python), [deep learning in python
](https://www.datacamp.com/community/tutorials/deep-learning-python)

### [Keras](https://keras.io/)
* [Running Keras with TensorFlow and GPU on GCE](https://github.com/VenRaaS/TITAN/wiki/Running-Keras-with-TensorFlow-and-GPU-on-GCE)

### Demo
* [nn_perceptrons](https://github.com/VenRaaS/TITAN/blob/master/tutorial/nn_perceptrons.ipynb)
* [dnn_mnist](https://github.com/VenRaaS/TITAN/blob/master/tutorial/dnn_mnist.ipynb)

## CNN - Convolutional Neural Networks
![](https://static.wixstatic.com/media/3c6d20_d485f152a74b4df8b3d4b0bf4484196e~mv2.png/v1/fill/w_648,h_381,al_c,lg_1/3c6d20_d485f152a74b4df8b3d4b0bf4484196e~mv2.png)  
[source, Image Classifier using VGG16 Model](https://www.techkingdom.org/single-post/2017/11/07/Machine-Learning-with-Python-Image-Classifier-using-VGG16-Model---Coming-Soon)

* [ML Lecture 10: Convolutional Neural Network, 李宏毅](http://speech.ee.ntu.edu.tw/~tlkagk/courses/ML_2017/Lecture/CNN.pdf)
* [The Convolution Operation](https://ujjwalkarn.me/2016/08/11/intuitive-explanation-convnets/)

### Demo
* [cnn_mnist.ipynb](https://github.com/VenRaaS/TITAN/blob/master/tutorial/cnn_mnist.ipynb)
* [cnn_mnist.ipynb](https://colab.research.google.com/drive/1rPo0kUaOT8ljLvvGWRPmUhvV_IW7aabD)

### Image recognition - tradition vs. deep learning
![](https://drive.google.com/uc?id=1L0QJsXPKXJUQgKIn3gVBicE9QIe6fpSv)
[source](https://icml.cc/2016/tutorials/icml2016_tutorial_deep_residual_networks_kaiminghe.pdf)

## Search similar images
### [Keras Applications](https://keras.io/applications/) - Pre-trained models from ILSVRC's champions

### [Extract features with VGG166](https://keras.io/applications/#extract-features-with-vgg16)
![](https://blog.keras.io/img/imgclf/vgg16_original.png)  
[source](https://blog.keras.io/building-powerful-image-classification-models-using-very-little-data.html)

* [vgg16.py, keras](https://github.com/keras-team/keras/blob/master/keras/applications/vgg16.py)

### Demo
* [cnn_vgg16_sim_image](https://github.com/VenRaaS/TITAN/blob/master/tutorial/cnn_vgg16_sim_image.ipynb)

### [Standing on the shoulders of giants](http://p.migdal.pl/2017/04/30/teaching-deep-learning.html#standing-on-the-shoulders-of-giants)

![](https://drive.google.com/uc?id=1njQoFABUK3QKj7pezSlSF63Ga4ZzNnE8)
* [source](http://p.migdal.pl/2017/04/30/teaching-deep-learning.html#standing-on-the-shoulders-of-giants)
