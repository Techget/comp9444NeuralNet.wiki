# Convolution neural network
http://cs231n.stanford.edu/ is a great lecture to refer to
### why it is called convolution?
use a filter, small square usually, walk through the image step by step. Each computation looks like: ![conv computation](http://cs231n.github.io/assets/cnn/depthcol.jpeg)
![general structure](http://cs231n.github.io/assets/cnn/cnn.jpeg)

Every neuron corresponding to a `receptive field` on the image, which is equal to the area of one filter.
The amount of filters in one layer, is the depth of the consecutive layer
### why need it?
Regular nn does not scale well with full image
### cnn common layers 
1. conv layer
2. pooling layer
3. fully connected layer
4. activation(ReLU)
### Solutions to Vanishing Gradients
1. LSTM
2. layerwise unsupervised pre-training
3. new activation function (ReLU)
### variation on backprop
1. cross entropy. The purpose is to make the system learn a little bit more/faster when it goes drastically wrong. `Formula: C=−1/n∑x[ylna+(1−y)ln(1−a)]` To go deep into it, see ![link](http://neuralnetworksanddeeplearning.com/chap3.html).
2. weight decay. Which indeed is regularization. Cost function add lambda * weight, then minimize the cost function and weight value at the same time. 
3. Momentum, the purpose for this is to reduce oscillation, makes it(GD) tend to move in the same direction. Do it by adding partial of previous value to the weights update: 
δw← αδw+ (1−α)∂E∂w
w←w−ηδw
### 3 problems with sigmoid function
1. saturated neurons 'kill' the gradient
2. sigmoid output are not zero-centered
3. exp() is a bit compute expensive
### 4 way to prevent overfitting for CNN
1. limit the number of hidden nodes and connection
2. limit training time, add validation set
3. weight decay
4. data augmentation (crop on one image produce multiple images from original image)
### 3 error functions
1. squared error: E = (z-t)^2 / 2
2. cross entropy: mentioned before
3. softmax: E = -(Zi - log∑j exp(Zj))
### What's the purpose of padding?
Padding can prevent the info at border from being "washed away" too quickly
### What is drop out, how it works?
Droput, a fixed percentage nodes are chosen to be inactive, for each traning batch. In test phase, all nodes are active but activation of each node is multiplied by the same percentage.
Dropout force the network to achieve redundancy because it must deal with situations where some features  are missing.
### Formula to compute how many neurons will there be.
(assume the width = height)

(1+ (J + 2P - F)/S)^2 * #filters
* 'J' is the width/height of previous layer
* 'P' is padding
* 'F' is width/height of filter
* '#filter' is the number of filters
### Filter has depth?
Sure, the depth is the same as previous layer. For example, in the very beginning, the depth is always 3 which is RGB value, the depth of filter for input layer is 3.
### What is parameter sharing, and why do we need that?
The filter moved through the image, all the connections between filter to neurons share the same parameter for a specific filter. 
Parameter sharing scheme is used in Convolutional Layers to control the number of parameters.
### max pooling
Max pooling said to be the layer can drastically improve the result. The pool layers are in charge of downsampling the spatial dimensions of the input. The most common setting is to use max-pooling with 2x2 receptive fields (i.e. F=2F=2), and with a stride of 2 (i.e. S=2S=2). Note that this discards exactly 75% of the activations in an input volume (due to downsampling by 2 in both width and height).
### Solution can be used to deal with deep CNN
> 10 layers
   * weight initiailization, initialize the weight so that the variance of data is very close to 1. 
   * batch normalization.
> 30 layers
   * skip connection. Residual Network start with this.  
       -------
       |      |------
       -------      |
          |         |
          | RELU    |
       -------      |
       |      |     |
       -------      |
          |         |
          | RELU    |
      -------       |  
       |      |-----|
       --------
      What we try to computer is H(x) = F(x) + x, so that F(x) is an rectification of x, instead of adjust original x every time
> 100 layers or more
   *  Dense network. Identity skip connections, each layer is connected by shortcut connections to all preceding layers.
The structure would be image->conv->[dense block]->conv->pooling

***

### Neural style transfer anatomy
neural style transfer = feature inversion + neural texture synthesis
For neural texture synthesis
First use pretrained CNN model, get the activation map of texture image
Can't write formula on GIST, have a look on lecture note...