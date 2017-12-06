### Anatomy of Variational AutoEncoder(VAE)
First explain autoencoder, a simple neural network, input and output are the same value, trained to compress and restore the value. Structure like following:

`|\ /|`

`| | |`

`|/ \|`

VAE is a generative model. Use the right half part of VAE, inputs value are sampled from normal distribution. 
Ok, now feel confused why Autoencoder isn't generative. Since for autoencoder, if we extract the right half part, we can't provide plausible input to generate output. But VAE is different, it constrains that the left half part will certainly give value that conform normal distribution.

In other word, VAE let us can create latent vectors , force it to generate latent vectors that roughly follow a unit gaussian distribution.

This markdown shit can't draw pic, prohibit my expression.....

### Purpose of Hopfield network
Its purpose is to restore the saved patterns with partial input. 

### GAN general architecture
![GAN architecture](https://d3ansictanv2wj.cloudfront.net/GAN_Overall-7319eab235d83fe971fb769f62cbb15d.png)
