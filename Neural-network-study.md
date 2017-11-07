# comp9444NeuralNetwork wiki
[Learn a lot from cs231n](http://cs231n.stanford.edu/)
## Convolution neural network
### why it is called convolution?
use a filter, small square usually, walk through the image step by step. Each computation looks like: ![conv computation](http://cs231n.github.io/assets/cnn/depthcol.jpeg)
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

